---
layout: post
title: Why removing temperature fixed my Azure Foundry request
date: 2026-07-13 12:00
author: har-singh
comments: true
categories: [azure]
---

An application calling a model through Azure Foundry started returning HTTP 400. The interesting part of the error was the parameter name: `temperature`.

The application was explicitly sending `0.3`. The deployment it was calling only accepted its default.

The fix in this case was to leave the parameter out of both analysis calls.

```python
# Example of building the options for a request
options = {"model": deployment, "messages": messages}
if temperature is not None:
    options["temperature"] = temperature
```

With `temperature = None` the key is absent. That's different from sending a JSON field with a null value. I also wouldn't use `if temperature:` here because it discards an explicitly requested zero.

## A small migration check

When trying a different deployment, I now like to start with the smallest useful request. Then I add the options the application actually needs and compare the results.

If a setting is essential to the experiment, removing it changes the experiment. In this case it was simply a default I'd carried over. The application didn't need to choose one on the model's behalf.
