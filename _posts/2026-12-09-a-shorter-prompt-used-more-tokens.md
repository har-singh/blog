---
layout: post
title: I shortened the first prompt by 44% and used five times as many tokens
date: 2026-12-09 12:00
author: har-singh
comments: true
categories: [blog]
---

I was trying to reduce the amount of information supplied to an AI agent. It could search for more detail when it needed it. Why send so much up front?

The first call looked encouraging. Then I added up the rest.

| Planning input | Earlier run | Shorter opening |
|---|---:|---:|
| Call 1 | 14,984 | 8,453 |
| Call 2 | 16,316 | 9,344 |
| Call 3 | — | 72,060 |
| Call 4 | — | 72,836 |
| **Total** | **31,300** | **162,693** |

Same request and model, different runs. These are input tokens for planning, not the entire workflow or the amount billed.

## Where did the tokens go?

Some of the evidence I expected at the start was missing. The agent made broad searches. Three searches returned identical lists of 176 results, and later calls carried a much larger conversation.

So this wasn't a controlled experiment in prompt length. The shorter opening also changed what the agent knew.

I now want three things side by side when comparing runs: the decision, the information retrieved to reach it and the total input across all calls. If I only recorded the first number from the API response, I'd have reported a 44% improvement on a run that used 5.2 times the planning input.
