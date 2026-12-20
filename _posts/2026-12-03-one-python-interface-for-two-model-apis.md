---
layout: post
title: One Python interface for two model APIs
date: 2026-12-03 12:00
author: har-singh
comments: true
categories: [azure]
---

I wanted to switch between OpenAI and Anthropic models in Azure Foundry without making each application understand two ways of calling a model.

A single question and a text reply make this look easy. The interesting test is a conversation in which the model asks the application to do something.

## Follow one tool call

Suppose the user asks when the next train leaves.

1. The model requests a timetable lookup and supplies a call ID.
2. The application looks up the timetable.
3. The application sends the result back against that call ID.
4. The model answers the user.

Returning just the model's text at step one could give the application an empty string. The important content was the request for a lookup.

I settled on a common representation for messages, tool definitions, calls and results. An adapter translates between that representation and each provider's API. The application decides which tools it will execute.

One detail I wouldn't throw away is the original assistant turn. When continuing with the same API, the adapter can send back the provider-specific information it needs without asking the application to reconstruct it.

My favourite check for a new adapter is now a question that can't be answered until the second call.
