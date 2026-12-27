---
layout: post
title: "A shorter first prompt can cost an AI agent more tokens"
date: 2026-12-09 12:00
comments: true
categories: [blog]
---

Cutting an agent's opening prompt by 44% made one planning run use 5.2 times as many input tokens. The agent had less to start with, so it searched, and every search result was sent back to the model on every later turn. The first call's size is the wrong measure: compare the total input across all calls, the information the agent retrieved, and whether the decision improved.

## The change

The agent plans firewall changes. Code gathers facts about the request (matching rules, address objects, services) and passes them to a model, which may call search tools for more and then writes a plan.

The opening prompt carried a lot of those facts. The plan was **progressive disclosure**, a user-interface term for showing the essentials first and the detail on request: give the agent compact facts up front and let it fetch detail through tools. Models are getting better at tool use and cheaper per token, so a few extra calls looked like a fair price for a smaller prompt.

## The numbers

Every run below used the same request and the same model. The figures are input tokens per model call, from the cost ledger the agent writes.

| Run | Calls | Input tokens per call | Total |
|---|---|---|---|
| Before: full opening prompt | 2 | 14,984 · 16,316 | **31,300** |
| After: shorter opening prompt | 4 | 8,453 · 9,344 · 72,060 · 72,836 | **162,693** |

The first call fell from 14,984 to 8,453 tokens, 44% less. The run's total rose from 31,300 to 162,693, 5.2 times as much.

## Why the total grew

A chat model keeps no state between calls. Each turn sends the whole conversation again: the system prompt, the request, every tool call and every tool result so far. A 20,000-token tool result on turn 2 is paid for on turn 3, turn 4 and every turn after.

In the shorter run, the code that should have supplied candidate rules found none: a missing DNS answer had marked every flow as uncheckable. With nothing to go on, the agent made three broad searches, and each returned the same list of 176 rules. The third turn's input jumped to 72,060 tokens, and the fourth carried all of it again.

The decision was no better. The shorter prompt did not only remove repetition; it removed facts the agent needed, and the agent spent tokens rediscovering them.

## Fixing the results, not the prompt

Later runs that day kept the shorter opening and made the tool results smaller:

| Change | Total input |
|---|---|
| Shorter opening, first fix | 51,326 |
| Model asked for full rows and catch-all rules | 93,258 |
| Compact rows enforced by code | 62,162 |
| Compact candidate facts in the opening | 38,706 |

The waste was in the results. Each search row held integer address bounds and echoed the query back. Two search modes, "equal" and "contains", returned identical rows, about 19 KB sent twice. To see one field, the interfaces, the model retrieved 15 full policies, about 11 KB. When the model was allowed to choose, it chose the verbose options, so the compact format had to be enforced in code rather than offered as a parameter.

## Limits

These are consecutive runs during development, not a controlled experiment: the prompt, the tools and the enrichment code all changed between rows. The first table compares two runs that differ mainly in the opening prompt, but one run of each is not a distribution. None of the four later runs in the table came back under the original 31,300.

## What to measure

For each run, record three things side by side:

1. **Total input tokens across every call**, not the first call.
2. **What the agent retrieved**, and how much of it was repeated or unused.
3. **The decision**, and whether it improved.

A shorter prompt is a saving only if the agent does not have to fetch the same facts back, and every tool result is a cost on every turn that follows it.

## References

- Nielsen Norman Group, [Progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/)
- OpenAI, [Conversation state](https://developers.openai.com/api/docs/guides/conversation-state)
- OpenAI, [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic, [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
