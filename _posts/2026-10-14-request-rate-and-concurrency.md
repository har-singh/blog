---
layout: post
title: "Hitting a concurrency limit below the request-rate limit"
date: 2026-10-14 12:00
comments: true
categories: [f5]
---

A web application behind an F5 BIG-IP load balancer became unavailable for a few minutes, and the iRule protecting it was rejecting requests even though the request rate never reached its limit. The rejections came from the second limit, on requests *in flight*: responses had slowed, each request stayed open longer, and the number open at once rose without any rise in arrivals. Little's law states the relationship, and ten-second counters at the load balancer showed it happening.

## Two limits, two questions

The application, a public web service, sits behind an iRule, a Tcl script that BIG-IP runs on each request. Among other checks it enforces two global limits and answers `429 Too Many Requests` when either is exceeded:

- a **request-rate limit**: arrivals per second across all clients;
- a **concurrency limit**: requests admitted and not yet answered.

The rate limit asks "how fast are requests arriving?"; the concurrency limit asks "how many are waiting?". They are linked by response time.

For every ten-second window the iRule logs exact counters (requests in, requests blocked and why, responses released, client connections closed before a response) and a histogram of **release latency**, the time from the rule admitting a request to the response leaving the load balancer. Individual block lines are sampled, so the counters, not the block lines, give the totals.

## Little's law

For a stable system, the average number of items inside equals the arrival rate multiplied by the average time each spends inside:

*L = λW*

With a steady 50 requests per second:

| Arrival rate (λ) | Average time in flight (W) | Average in flight (L) |
|---:|---:|---:|
| 50/s | 0.1 s | 5 |
| 50/s | 1 s | 50 |
| 50/s | 4 s | 200 |

The arrival rate is the same on every row. A forty-fold rise in response time gives a forty-fold rise in concurrency, and a concurrency limit of, say, 60 is crossed on the third row while a rate limit of 100 per second is nowhere near.

The law needs all three quantities measured at the same boundary. Here that boundary is the load balancer: arrivals admitted by the rule, time to response release, and requests the rule counts as in flight.

## What the windows showed

The morning's pattern, in illustrative figures with the same shape as the counters:

| Window | Requests in | Released | Avg release latency | Concurrency blocks |
|---|---:|---:|---:|---:|
| 09:04:30 | 440 | 438 | 0.4 s | 0 |
| 09:05:10 | 400 | 0 | n/a | 9 |
| 09:07:20 | 380 | 320 | 1.2 s | 50 |
| 09:07:40 | 700 | 180 | 3.3 s | 520 |
| 09:07:50 | 760 | 650 | 0.5 s | 100 |

The arrival rate stayed well below the rate limit throughout. What changed first was latency: releases stopped entirely in one window, while the clients gave up and closed their connections, then returned slowly. As latency rose, requests piled up, the in-flight count crossed its limit, and the rule began rejecting. In the last row more requests arrived than in any earlier one, yet latency and rejections fell sharply. Volume alone did not explain the rejections; latency did.

At the same time the load balancer's health monitor marked the application's server down: its probes, too, got no successful response before their timeout. The member came back within two minutes and failed again later in the morning, after another stall. Slow responses keep more requests open, which adds load to an already slow backend; the monitor failing alongside real users was consistent with the backend struggling, not with the iRule misbehaving.

## Reading the counters carefully

- **Fifteen-minute totals hide this.** One quarter-hour had about 15% more requests than the next and roughly a hundred times as many concurrency rejections. Only the ten-second windows lined the rejections up with the latency.
- **Release latency is measured at the load balancer.** It includes the backend's work, queueing and the network between them; it does not isolate the application's execution time.
- **Abandoned requests have no latency.** A client that closes before the response leaves contributes no release time, so the average covers only requests that completed. A window can show a respectable average while most requests in it are failing.
- **In flight means client connections tracked by the rule.** A request is counted on arrival, before admission, and removed on rejection, release or client close; tracking expires after 30 seconds without cancelling the backend's work. A peak above the limit does not prove that many simultaneous requests reached the backend.
- **A monitor's down time is detection, not onset.** It is logged after the probe's timeout expires, so it trails the moment the server stopped answering.
- **Little's law describes averages over a stable period.** Across ten-second windows that include stalls, it is a guide to direction, not an exact prediction.

The counters showed which limit was reached and when. They did not show why the backend slowed: that needs its own access logs with durations, runtime and database metrics, and the health monitor's probe results. The traffic in the worst minutes was bursty and spread across many addresses in cloud-provider ranges, which suggests automated fetching, but the logs could not establish whether that traffic caused the slowdown, amplified it or simply arrived during it.

## References

- John D. C. Little and Stephen C. Graves, ["Little's Law"](http://web.mit.edu/sgraves/www/papers/Little's%20Law-Published.pdf), in *Building Intuition: Insights from Basic Operations Management Models and Principles* (2008)
- IETF, [RFC 6585: Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html), section 4, `429 Too Many Requests`
- F5, [iRules reference](https://clouddocs.f5.com/api/irules/), including [`HTTP::respond`](https://clouddocs.f5.com/api/irules/HTTP__respond.html)
