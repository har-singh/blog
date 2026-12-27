---
layout: post
title: "Tool calling through one Python interface for the OpenAI and Anthropic APIs"
date: 2026-12-03 12:00
comments: true
categories: [azure]
---

A single question and a text reply make two model APIs look interchangeable. Tool calling shows where they differ: how tools are declared, how the model asks for one, how the result goes back, and what hidden reasoning state must be returned on the next turn. My small Python package now accepts one message shape, the Chat Completions shape, and translates it for each API, carrying the provider's raw reply along so the next call can replay it untouched.

## Two APIs behind one function

The package calls models deployed on Azure AI Foundry, now branded Microsoft Foundry. OpenAI models answer through the OpenAI Responses API and Claude models through the Anthropic Messages API. Applications call one function, `call_llm(model, messages)`, and a deployment list tells the package which API the named model speaks; an adapter per API does the rest.

That was enough for one-shot questions. Then an application needed a **tool loop**, also called function calling: the application declares tools, the model may ask for one to be run, the application runs it and sends the result back, and the model continues. The application should not need to know which API is underneath.

## Follow one tool call

Suppose a user asks when the next train to Leeds leaves, and the application offers a `timetable` tool.

1. The application sends the question and the tool definition.
2. The model replies with no text, only a request: call `timetable` with `{"to": "Leeds"}`, under a call ID.
3. The application runs the lookup.
4. The application sends the conversation back, with the result attached to that call ID.
5. The model answers the user.

A wrapper that returns only the reply text gives the application an empty string at step 2; the content that mattered was the tool request. The two APIs also spell every step differently:

| Step | Chat Completions shape | Responses API | Messages API |
|---|---|---|---|
| Declare a tool | `{"type": "function", "function": {name, description, parameters}}` | `{"type": "function", name, description, parameters}` | `{name, description, input_schema}` |
| Model requests a call | `tool_calls` on the assistant message, arguments as a JSON string | a `function_call` output item with `call_id`, arguments as a JSON string | a `tool_use` content block with `id`, `input` as an object |
| Return the result | a message with role `tool` and `tool_call_id` | a `function_call_output` item with `call_id` | a `tool_result` block in the next **user** message; all results for one turn in one message |

## One neutral shape

Three options were on the table: a shape of our own, passing each API's native shape through to the application, or adopting the Chat Completions shape that many developers and libraries already know. Pass-through would put the branching back into every application, and a known standard beat one of our own, so the package uses the Chat Completions shape, and each adapter translates to and from its API.

The application's loop then looks the same for every model:

```python
messages = [{"role": "user", "content": "When is the next train to Leeds?"}]
while True:
    reply = call_llm(model, messages, tools=[timetable_tool])
    messages.append(reply["message"])  # append the assistant turn untouched
    if not reply["tool_calls"]:
        break
    for call in reply["tool_calls"]:
        args = json.loads(call["function"]["arguments"])
        messages.append({
            "role": "tool",
            "tool_call_id": call["id"],
            "content": json.dumps(lookup_timetable(**args)),
        })
print(reply["text"])
```

The model may request several calls in one reply; they come back as a list and the loop answers each. The package offers no `tool_choice`: the model alone decides when to call a tool and when to answer.

## Keep the original assistant turn

Rebuilding the assistant turn from its text and tool calls is not enough when reasoning is on. With extended thinking, Anthropic requires the thinking blocks of the last assistant turn to be sent back unchanged with the tool results. OpenAI's Responses API expects its reasoning items back too; because the package calls it with `store=False`, so that no conversation state is kept on the service, it asks for those items in encrypted form.

So each assistant message the package returns carries an opaque field holding the raw reply and which API produced it. When the next call goes to the same API, the adapter replays that raw reply verbatim; a different API rebuilds the turn from the neutral text and tool calls. The application only has to append the message without editing it.

## Limits

- Content specific to one API, such as images, does not pass through the neutral shape.
- An application that edits the opaque field breaks its next call.
- As of today, one live check has passed: an OpenAI model ran a two-turn loop with parallel tool calls. That run returned no reasoning items, so encrypted replay is still unexercised, and the Claude loop with thinking on has not yet run live.

The check I want for each adapter is the round trip: with reasoning on, a reply with two parallel tool calls, appended with its assistant turn and both results, must be accepted by the next call. A one-shot question cannot test any of the translation above.

## References

- OpenAI, [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- OpenAI, [Reasoning models: encrypted reasoning items](https://developers.openai.com/api/docs/guides/reasoning)
- OpenAI, [Chat Completions API reference](https://developers.openai.com/api/reference/resources/chat)
- Anthropic, [Tool use with Claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)
- Anthropic, [Extended thinking with tool use](https://platform.claude.com/docs/en/build-with-claude/extended-thinking#extended-thinking-with-tool-use)
- Microsoft, [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/foundry/)
