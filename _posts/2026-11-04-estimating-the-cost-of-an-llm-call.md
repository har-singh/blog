---
layout: post
title: Counting cached tokens twice in an LLM cost estimate
date: 2026-11-04 12:00
author: har-singh
comments: true
categories: [azure]
---

I wanted a Python client to return a cost estimate alongside the model's reply. Multiplying token counts by the published rates sounded like the easy part.

First I had to work out what was included in each count.

Imagine a response reporting **10,000 input tokens, of which 6,000 were cached**, and 500 output tokens. Using made-up prices per million tokens:

| Usage | Tokens | Rate | Cost |
|---|---:|---:|---:|
| Uncached input | 4,000 | $2 | $0.008 |
| Cache reads | 6,000 | $0.50 | $0.003 |
| Output | 500 | $8 | $0.004 |
| Total | | | $0.015 |

Charging all 10,000 at the normal input rate and then adding cache reads would give $0.027.

The phrase *of which* is doing a lot of work. Another API might report uncached input and cache reads separately. Subtracting again would be just as wrong.

I prefer to translate usage into separate categories before applying prices. If I can't find a required rate, the estimate is unavailable, not zero.

Even a correct list-price calculation is an estimate. The amount on an Azure bill is a different source of information.
