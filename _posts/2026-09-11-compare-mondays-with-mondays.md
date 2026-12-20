---
layout: post
title: "Azure costs: compare Mondays with Mondays"
date: 2026-09-11 12:00
author: har-singh
comments: true
categories: [azure]
---

If a development environment shuts down over the weekend, Monday morning is a terrible time to discover that Monday costs more than Sunday.

I was working on a daily Azure cost report. Two comparisons turned out to be more useful together than either was on its own.

| Example | Sunday | Monday | Typical Monday |
|---|---:|---:|---:|
| Scheduled workload | £10 | £80 | £79 |
| Sustained increase | £120 | £121 | £60 |

The first workload is up 700% in a day. The second has barely moved since yesterday. Given those figures, I'd look at the second one first.

## What's typical?

The report uses the median of the preceding eight occurrences of the same weekday. A single unusually expensive Monday has less influence on that figure than on the mean.

It also keeps the previous-day comparison. A sudden jump and a persistent increase answer different questions. I want the actual amount alongside the percentage, particularly when the starting value is small.

One final wrinkle: billing data arrives after the usage. I prefer to start with the previous UTC day rather than compare a partly populated day with eight complete ones. Even yesterday's numbers can still change.
