---
layout: post
title: An application can run out of capacity below its request-rate limit
date: 2026-10-14 12:00
author: har-singh
comments: true
categories: [f5]
---

While investigating a busy application, I noticed something that initially looked odd. The global request-rate limit hadn't been reached, but the concurrency limit had.

Here's a simplified example. Imagine a steady stream of 50 requests a second. How many will be in progress at any one time, on average?

| Requests per second | Average time in progress | Average requests in progress |
|---:|---:|---:|
| 50 | 100 ms | 5 |
| 50 | 1 second | 50 |
| 50 | 4 seconds | 200 |

For a stable system, average concurrency is throughput multiplied by average time in the system. This is Little's law. The important bit is to measure all three at the same boundary.

## What I looked for on the load balancer

Rather than compare two 15-minute totals, I lined up short windows of incoming requests, responses released, time to release and the reasons for rejected requests.

Two cautions helped:

- Timing a response at the load balancer doesn't isolate the application's execution time.
- A client that disconnects before a response arrives won't contribute a completed response time. The average can look quite respectable while requests are failing.

The counters explained which limit was reached. They didn't, by themselves, explain why the application slowed down.
