---
layout: post
title: "Azure OpenAI reasoning models reject a non-default temperature"
date: 2026-07-13 12:00
comments: true
categories: [azure]
---

A small internal web app started failing its AI analysis with HTTP 400. The application sent `temperature=0.3` on every chat completion, and the model deployment behind it, in Azure AI Foundry, accepted only its default. Removing the parameter from the request fixed it. The general point: reasoning models, such as the GPT-5 family and the o-series, do not take the sampling parameters that older chat models accepted, so a parameter carried over from an earlier model can turn a working request into an error.

## The error

The app returned the error to the user as it arrived:

```text
Error code: 400 - {'error': {'message': "Unsupported value: 'temperature'
does not support 0.3 with this model. Only the default (1) value is
supported.", 'type': 'invalid_request_error', 'param': 'temperature',
'code': 'unsupported_value'}}
```

The message names the parameter, the rejected value and the only accepted value. It is not a quota, authentication or content filter problem, and retrying will not help.

This was the third time in two weeks that the same class of error had appeared in different code. A model comparison page had already been adjusted for a `gpt-5-mini` deployment, and a request normaliser that asked `gpt-5-mini` for `temperature=0` had failed with the same message, naming 0 instead of 0.3.

## Why the model rejects it

**Temperature** scales the probabilities from which a model samples each token: low values make output more deterministic, high values more varied. Non-reasoning chat models accept a range of values; 0.2 or 0.3 is a common choice for extraction and summarising, and it tends to be copied from example to example.

Reasoning models generate internal reasoning tokens before their answer and do not expose the usual sampling controls. Microsoft's documentation lists the parameters that reasoning models, apart from one named exception, do not support: `temperature`, `top_p`, `presence_penalty`, `frequency_penalty`, `logprobs`, `top_logprobs`, `logit_bias` and `max_tokens`. On the Chat Completions API they need `max_completion_tokens` in place of `max_tokens`. The earlier model comparison work had run into that change too.

Because the deployment name, not the code, chooses the model, a request that worked against one deployment can fail when an environment variable points the same code at another.

## The fix

The app made two analysis calls, one per record and one across a set of incidents. Both had the same shape:

```python
response = client.chat.completions.create(
    model=deployment,
    messages=[{"role": "user", "content": prompt}],
    temperature=0.3,
    response_format={"type": "json_object"},
)
```

Deleting the `temperature` line from both calls was the whole fix. The application did not depend on 0.3; it was a default carried over from an earlier version. With the parameter absent, the service uses the model's own default.

Where a setting does need to vary between models, build the request so that "not set" stays distinct from every value:

```python
options = {"model": deployment, "messages": messages}
if temperature is not None:
    options["temperature"] = temperature
response = client.chat.completions.create(**options)
```

With `temperature = None`, the key never reaches the request. Note `is not None` rather than `if temperature:`: zero is falsy in Python, so the shorter test would silently drop an explicit request for `temperature=0` on a model that supports it.

## Limits of the fix

Removing the parameter changes behaviour on any model that *does* accept it. A non-reasoning deployment will now sample at its default, usually 1, rather than 0.3, so its output may vary more from run to run. That was acceptable here because the output was an analysis shown in the app, not a value compared between runs.

The fix also says nothing about any other code calling the same deployment. The three failures came from three separate pieces of code, each with its own hard-coded value; searching a codebase for `temperature=` and `max_tokens=` before switching deployments finds the others before users do.

When moving an application to a different model, start from the smallest request the new model accepts, then add only the options the application needs. If a setting is essential to the result, as a fixed temperature might be for a repeatability test, removing it changes the experiment, and a model that rejects it may be the wrong choice.

## References

- Microsoft Learn, [Azure OpenAI reasoning models](https://learn.microsoft.com/azure/ai-foundry/openai/how-to/reasoning), including the unsupported parameters and `max_completion_tokens`
- Microsoft Learn, [Azure OpenAI REST API reference](https://learn.microsoft.com/azure/ai-foundry/openai/reference)
- OpenAI, [Reasoning models guide](https://platform.openai.com/docs/guides/reasoning)
- OpenAI, [`openai-python` client library](https://github.com/openai/openai-python)
- Python documentation, [Truth value testing](https://docs.python.org/3/library/stdtypes.html#truth-value-testing)
