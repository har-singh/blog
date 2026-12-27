---
layout: post
title: "Estimating LLM call cost when APIs count cached tokens differently"
date: 2026-11-04 12:00
comments: true
categories: [azure]
---

Pricing a model call looks like token counts times published rates. With prompt caching it is not: cached input is billed at its own rate, and the OpenAI and Anthropic APIs disagree on whether their `input_tokens` figure includes the cached part. Normalising usage into separate categories first, then pricing each category, gives one correct formula for both; a missing rate makes the estimate unavailable, never zero.

## A cost beside every reply

I have been building a small Python package that calls models deployed on Azure AI Foundry, now branded Microsoft Foundry. Foundry serves OpenAI models through the OpenAI Responses API and Claude models through the Anthropic Messages API, and the package hides that difference behind one function. From the start it returned token counts with each reply. The next step was an estimated cost in US dollars, so that a caller can see what each reply cost without waiting for a bill.

The first version priced every input token at the input rate and every output token at the output rate. That was wrong in opposite directions for the two APIs.

## Prompt caching and what `input_tokens` means

**Prompt caching** lets a provider reuse the processed form of a prompt's repeated prefix, such as a long system prompt, across calls. Tokens read from the cache cost a fraction of the normal input rate. Anthropic also charges for writing to the cache: 1.25 times the input rate for the default five-minute lifetime, twice the rate for a one-hour lifetime. OpenAI does not charge for writes.

The usage figures report this differently:

- **OpenAI Responses API**: `input_tokens` is the whole prompt. `input_tokens_details.cached_tokens` says how many *of those* came from the cache.
- **Anthropic Messages API**: `input_tokens` is only the part after the last cache breakpoint. `cache_read_input_tokens` and `cache_creation_input_tokens` are reported *beside* it; the total input is the sum of all three.

So charging `input_tokens` at the full rate overstated cached OpenAI calls, which paid full price for tokens billed at the cache rate, and understated cached Anthropic calls, which left cache reads and writes out entirely.

## The same call, priced three ways

Take one call with 10,000 prompt tokens, 6,000 of them read from the cache, and 500 output tokens. The rates below are made up, in dollars per million tokens.

| Usage | Tokens | Rate | Cost |
|---|---:|---:|---:|
| Uncached input | 4,000 | $2.00 | $0.008 |
| Cache reads | 6,000 | $0.50 | $0.003 |
| Output | 500 | $8.00 | $0.004 |
| **Total** | | | **$0.015** |

OpenAI reports this as `input_tokens: 10000` with `cached_tokens: 6000`; Anthropic as `input_tokens: 4000` with `cache_read_input_tokens: 6000`. The naive formula gives $0.024 for the first and $0.012 for the second. Adding cache reads on top of OpenAI's full `input_tokens` without subtracting them counts those 6,000 tokens twice and gives $0.027.

## Normalise, then price

Each API adapter converts its usage to one shape before anything is priced, following OpenAI's convention: `input_tokens` is the whole prompt, with cache reads and writes as parts of it. The Anthropic adapter adds its cache figures to `input_tokens`; the OpenAI adapter copies `cached_tokens` and reports no writes.

The pricing step then subtracts the cache parts once and prices each category at its own rate:

```python
def cost_usd(rate, usage):
    read = usage["cache_read_tokens"]
    write = usage["cache_write_tokens"]
    parts = [
        (usage["input_tokens"] - read - write, rate["prompt"]),
        (usage["output_tokens"], rate["completion"]),
        (read, rate.get("input_cache_read")),
        (write, rate.get("input_cache_write")),
    ]
    if any(tokens and price is None for tokens, price in parts):
        return None
    return sum(tokens * float(price) for tokens, price in parts if tokens)
```

The real function also splits one-hour cache writes from five-minute ones, and picks a higher rate tier when the prompt passes a size threshold, as some models charge more for long prompts.

The `None` matters. If a category has tokens but the price list has no rate for it, the cost is unknown, and `0` would read as "free". The reply has already been paid for, so the call still returns it, with `cost_usd` set to `None`.

## Where the rates come from

Saving and parsing each vendor's pricing page needed a different parser per page layout, so I reverted that attempt. The package now ships a trimmed copy of OpenRouter's public model list, which gives input, output, cache-read and cache-write rates for many vendors' models in one JSON format, and is refreshed by hand. A deployment is matched to an entry by model name; at the time of writing 14 of 18 deployments matched, and the other four return `None`.

These are list prices, not what Foundry bills. The estimate shows the relative cost of calls and can flag an unexpectedly expensive one; the invoice remains the record of what was spent.

## References

- OpenAI, [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- OpenAI, [Responses API reference: the `usage` object](https://developers.openai.com/api/reference/resources/responses)
- Anthropic, [Prompt caching: tracking cache performance and pricing](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- OpenRouter, [List available models](https://openrouter.ai/docs/api/api-reference/models/list-all-models-and-their-properties)
- Microsoft, [Microsoft Foundry pricing](https://azure.microsoft.com/en-us/pricing/details/microsoft-foundry/)
