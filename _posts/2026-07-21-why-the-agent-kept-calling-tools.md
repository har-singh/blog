---
layout: post
title: "Why an agent ignored pre-computed context and called its tools anyway"
date: 2026-07-21 12:00
comments: true
categories: [blog]
---

Adding pre-computed answers to an agent's prompt does not stop it calling tools if the system prompt still orders those calls. In a firewall change planner, the model received the matching policies and address objects up front and still called its tools in every one of about eight runs. The system prompt never mentioned the new section and still prescribed a compulsory call sequence. The fix was to name the context in the system prompt, tell the model to read it first, and replace the compulsory sequence with a table that maps what the context shows to the next action.

## The planner

The planner reads a firewall request and proposes a change to a FortiGate policy: reuse an existing rule, extend one, or add a new one. It has three tools, each a query against a SQLite index built from the firewall configuration:

- **policy lookup**: policies matching a source, destination and port;
- **address lookup**: address objects and groups containing an address;
- **service lookup**: service objects for a port and protocol.

To make the model's work repeatable, the system prompt had been rewritten with a section headed `REQUIRED CALL ORDER — do not deviate`. For each destination it required three policy lookups (source and destination, destination only, source only), each limited to two results, and a budget table whose minimum was three calls.

## Doing the lookups in advance

Most of those lookups are deterministic: the same request always produces the same answer. So the code began to run them before the model started and put the results in the user prompt under a heading, **Pre-computed Firewall Context**. For each address it listed the matching address objects and zones; for each source and destination pair, the closest policies with their match prefix lengths (catch-all rules removed); and for each port, the service objects. With synthetic values, a fragment looked like this:

```text
## Pre-computed Firewall Context
Addresses:
  192.0.2.10   -> object H-APP-01 (zone DMZ)
  10.20.30.5   -> object H-DB-05  (zone INTERNAL)
Policies for 192.0.2.10 -> 10.20.30.5:
  policy 412  match_src=32 match_dst=32  tcp/5432  enabled
Services:
  tcp/5432 -> PostgreSQL
```

The model should have had nothing left to look up. After about eight runs, every one still called the tools.

## Two instructions the context could not override

The system prompt began with a list of what the user prompt would contain: the request, the firewall facts and the output format. The new section was not on the list. Further down, the compulsory call order still said "do not deviate" and still required three calls. An instruction written as an obligation, inside the system prompt, beat a block of data the model had not been told to expect.

## Naming the context and making calls conditional

The rewrite changed four things:

1. The preamble lists a fourth item: `Pre-computed Firewall Context — read this before calling any tool`.
2. The reuse principle says to check that section before any lookup.
3. `CALL STRATEGY` replaces `REQUIRED CALL ORDER`, with a decision table:

   | The context shows | Action |
   |---|---|
   | A policy with `match_src` ≥ 24 and `match_dst` ≥ 24 | Exact match: go to planning |
   | `(none — new policy needed)` | Plan a new policy |
   | An address object exists | Reuse it |
   | A gap, such as a sibling host or group membership | Call the tool for that gap only, in one batched turn |

4. The budget table's minimum drops to zero calls when the context answers the question.

The prompt now separates checks the model must always make (read the context, check for an exact match) from lookups it may make when the context is silent. The old version gave both the same force.

## What this did and did not show

The change merged on 21 July. As of that date, I had no measured count of tool calls after the change, so this post records the diagnosis, not a result. The general point is an inference from one prompt, not a tested rule: a model weighs a standing instruction more than data it was not told about, and an instruction that says "always" will be followed even when it has become unnecessary.

When pre-computed context does not reduce tool calls, read the system prompt for two things: whether it names the context, and whether any call is still compulsory.

## References

- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Anthropic, [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
- Anthropic, [Tool use with Claude](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/overview)
- OpenAI, [Function calling](https://developers.openai.com/api/docs/guides/function-calling)
- Fortinet, [FortiGate administration guide: policies](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/656084/policies)
