---
layout: post
title: Who made that Azure Foundry call through API Management?
date: 2026-11-23 10:00
author: har-singh
comments: true
categories: [azure]
---

I had token usage in Azure Foundry and subscription information in Azure API Management (APIM). I wanted to put them on the same row.

The caller in the Foundry logs was always the same managed identity. That was correct: the gateway was calling Foundry. It just didn't answer my question.

## Finding a common value

Matching by timestamp and response size gave me plausible pairs. Two calls close together could easily look alike. A client request header I tried was echoed back but didn't appear in the backend logs I queried.

What worked for one test call was the request ID returned by the backend:

```text
APIM outbound trace
    subscription ID + response's apim-request-id
                               │
Foundry usage row              │
    CorrelationId ─────────────┘
```

I recorded the subscription identifier, not its key. The request ID matched both a request record and a usage record. They didn't arrive in the log workspace at the same time.

## What that proves

I could attribute that call to an APIM subscription. It doesn't identify a person if several applications share the subscription.

Before relying on it for reporting, I'd repeat the test with another subscription, a streaming response and a failed request. I'd also keep unmatched usage visible. An inner join can make a dashboard look complete simply by discarding everything it couldn't explain.
