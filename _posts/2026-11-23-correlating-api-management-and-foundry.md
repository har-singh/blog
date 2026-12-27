---
layout: post
title: "Attributing Microsoft Foundry token usage to API Management subscriptions"
date: 2026-11-23 10:00
comments: true
categories: [azure]
---

Model calls reached a Microsoft Foundry account through Azure API Management (APIM), and token usage needed reporting per APIM subscription. Foundry's logs could not say who made a call: every APIM-routed request showed the gateway's own identity. The join key turned out to be a request ID that Foundry already logged and APIM did not: Foundry's `CorrelationId` equals the `apim-request-id` header on the response. An outbound `trace` in the APIM policy, writing the subscription and that header to the gateway log, made the two log sets join exactly on one test call.

## Two logs, no shared column

APIM sits in front of Foundry as a gateway. Clients authenticate to APIM with a **subscription key**, and APIM calls Foundry with its own managed identity. Both services sent diagnostic logs to the same Log Analytics workspace:

- **APIM gateway logs** recorded the subscription and the user behind each call, but no token counts.
- **Foundry logs** recorded each request (`RequestResponse`) and its token usage (`AzureOpenAIRequestUsage`). The request and usage rows share a `CorrelationId`, but the caller on every APIM-routed row is APIM's identity.

That caller is correct, since the gateway made the call, but it answers a different question. Nothing in the Foundry rows named a subscription, user or product, and APIM's own `CorrelationId` matched nothing in Foundry.

## Routes that did not work

| Route | Result |
|---|---|
| Match rows on time, request size and response size | Plausible pairs, but only candidates: two similar calls close together are indistinguishable. |
| Send `x-ms-client-request-id` through APIM | The header came back to the client; Foundry's logs stored nothing from it. |
| APIM's language model logs (`ApiManagementGatewayLlmLog`) | No rows. They require an API imported as a Foundry language model API, and this one was defined by hand. |
| Log response headers through an APIM diagnostic setting | Rejected: the API sat in an APIM *workspace* (a partition of the APIM instance), which did not support that diagnostic. |

The first route is tempting because it seems to work on a quiet test system. It stops working under load, which is when a usage report matters.

## The common value

The raw HTTP response to a test call carried several identifiers. One of them, `apim-request-id`, was set by APIM, and the same value appeared as `CorrelationId` on both Foundry rows for that call. A second call confirmed it. APIM's gateway log, however, did not store that header.

APIM's `trace` policy writes a custom message into the gateway's diagnostic log. Placed in the API's outbound section, where the backend response is available, it can record both halves of the join:

```xml
<outbound>
  <base />
  <trace source="foundry-correlation" severity="information">
    <message>@("FoundryCorrelation|" + context.Subscription.Id.Split('/').Last()
      + "|" + context.Response.Headers.GetValueOrDefault("apim-request-id", ""))</message>
  </trace>
</outbound>
```

The trace records the subscription's identifier, never its key. A `trace` with severity `information` reaches the log only when the diagnostic setting's verbosity includes that level; it did here.

## Finding the trace rows

The trace text is not a named column in `AzureDiagnostics`, so the query that found it searched the whole packed row:

```kusto
AzureDiagnostics
| where TimeGenerated > ago(60m)
| where ResourceProvider == "MICROSOFT.APIMANAGEMENT" and Category == "GatewayLogs"
| extend packed = tostring(pack_all())
| where packed contains "FoundryCorrelation"
| extend trace = substring(packed, indexof(packed, "FoundryCorrelation"), 100)
| project TimeGenerated, CorrelationId, url_s, responseCode_d, trace
```

For the test call, the request ID in the trace matched the `CorrelationId` of one `RequestResponse` row and one `AzureOpenAIRequestUsage` row: a subscription on one side, a token count on the other, joined exactly rather than by inference.

A report would pull the request ID out of the trace and join from the usage side. As a sketch, not yet run beyond that test:

```kusto
let traces = AzureDiagnostics
| where Category == "GatewayLogs"
| extend packed = tostring(pack_all())
| extend Subscription = extract(@"FoundryCorrelation\|([^|]+)\|", 1, packed),
         RequestId    = extract(@"FoundryCorrelation\|[^|]+\|([0-9a-f-]+)", 1, packed)
| where isnotempty(RequestId);
AzureDiagnostics
| where Category == "AzureOpenAIRequestUsage"
| join kind=leftouter traces on $left.CorrelationId == $right.RequestId
| summarize calls = count() by Subscription
```

`kind=leftouter` keeps usage with no matching trace, which shows up under an empty subscription. An inner join would discard it and make the report look complete.

## Timing

The rows do not arrive together. Foundry's request row reached the workspace one to two minutes after the call, and its usage row about a minute and a half after that. Searching too soon finds the APIM side and nothing to join it to; make a call, wait two or three minutes, then query both sides.

## What one call proves

The test shows the join works for one non-streaming call that succeeded, with one subscription key. Not yet tested: other subscriptions, streaming responses and failed calls. The trace sits in the outbound section, so a call that fails before the backend responds leaves no trace row.

A subscription is not a person. If several applications or people share one subscription key, the report attributes usage to the subscription and no further.

For the test, the policy was edited in the portal. The API's policy is otherwise managed by Terraform, so the next apply would remove the trace until it is written into the code.

## References

- Microsoft Learn, [API Management `trace` policy](https://learn.microsoft.com/azure/api-management/trace-policy)
- Microsoft Learn, [API Management policy expressions](https://learn.microsoft.com/azure/api-management/api-management-policy-expressions), including `context.Subscription` and `context.Response`
- Microsoft Learn, [Monitoring data reference for Azure OpenAI](https://learn.microsoft.com/azure/ai-services/openai/monitor-openai-reference), listing the `AzureOpenAIRequestUsage` category
- Microsoft Learn, [Set up logging for language model APIs in API Management](https://learn.microsoft.com/azure/api-management/api-management-howto-llm-logs)
- Microsoft Learn, [`AzureDiagnostics` table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/azurediagnostics)
- Microsoft Learn, [Kusto `join` operator](https://learn.microsoft.com/kusto/query/join-operator)
