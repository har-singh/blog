---
layout: post
title: "Preparing ServiceNow incidents and change requests as LLM input"
date: 2026-06-10 12:00
comments: true
categories: [blog]
---

A ServiceNow record fetched through the Table API carries hundreds of fields, and the ones a person reads first are not always where the request is. Before a record goes to a language model, choose the table from the record number, ask for display values, keep only the fields that carry the request (work notes included), and treat the record as a snapshot taken at fetch time. A missing detail is then a fact about the record, not a mystery about the model.

## The workflow

The workflow takes a record number and returns a draft firewall rule for a person to review. It runs in two model stages with ordinary code between them:

1. **Fetch** the record from the ServiceNow Table API.
2. **Extract** (model, stage 1): read the record and return JSON with source and destination addresses, ports, protocol and notes.
3. **Route and check** (Python): pick the policy file by address range and look for existing rules that overlap.
4. **Draft** (model, stage 2): write the YAML rule and the body of a GitHub issue for review.

It began with incidents only. Accepting change requests as well exposed three assumptions about where a record keeps its information.

## Three places a record hides the request

**The table depends on the prefix.** Incidents live in the `incident` table and change requests in `change_request`. The workflow validates the number with `^(INC|CHG)[0-9]{5,10}$` and maps `INC` to `incident` and `CHG` to `change_request`. The run summary shows which table was queried, so a wrong lookup is visible without reading the log.

**The free text has different names.** An incident describes the request in `description`; a change request's useful text was in `change_plan`. The workflow maps either one to `description`, so stage 1 always reads the same key. Dates differ too: the workflow reads `opened_at` and falls back to `sys_created_on` when it is empty.

**Requesters write in the work notes.** One incident had an empty description; the requester had put every address in the work notes, which on that instance sit in a custom `u_` field. Sending only the description gave the model nothing to extract.

## A slim record, with display values

The Table API returns reference fields, such as the caller, as an object holding a link and a `sys_id`, with no name. Adding `sysparm_display_value=true` returns the display string for every field instead: the caller's name, and a state such as `"Active"` rather than a numeric code. (`sysparm_display_value=all` returns both forms.)

The workflow then keeps a short list of keys. A trimmed version of the fetch and slim step, with an invented instance and work-notes field name:

```python
import requests

TABLES = {"INC": "incident", "CHG": "change_request"}

def fetch(number, session):
    table = TABLES[number[:3]]
    r = session.get(
        f"https://example.service-now.com/api/now/table/{table}",
        params={"number": number, "sysparm_display_value": "true", "sysparm_limit": 1},
    )
    rec = r.json()["result"][0]
    slim = {
        "number": rec["number"],
        "state": rec["state"],
        "raised_by": rec.get("caller_id") or rec["sys_created_by"],
        "short_description": rec["short_description"],
        "description": rec["change_plan"] if table == "change_request" else rec["description"],
        "work_notes": rec["u_request_notes"],
        "opened_at": rec["opened_at"] or rec["sys_created_on"],
        "category": rec["category"],
    }
    if table == "change_request":
        slim["type"] = rec["type"]
    return slim
```

For an invented change request the model now sees a few hundred bytes:

```json
{
  "number": "CHG0001234",
  "state": "Assess",
  "raised_by": "Example Requester",
  "short_description": "Allow app servers to reach the reporting database",
  "description": "Allow 10.20.30.0/28 to db01.example.com on TCP 5432.",
  "work_notes": "Second source added: 10.20.31.16/28",
  "opened_at": "2026-06-10 09:15:00",
  "category": "Network",
  "type": "Normal"
}
```

Two further steps happen before the model sees the record. Python scans every text field for host names and resolves them with `dig`, so stage 1 receives addresses rather than guessing them. And stage 1's `notes`, which once surfaced only in the run summary, now go into the issue body: a warning about a possible duplicate rule is no use where the reviewer never looks.

## When the input is right and the answer is still empty

After the change, a run on one incident still reported "No source IPs provided". The log of the stage 1 input showed `"work_notes": ""`. The record's history explained it: the workflow had fetched the record at 13:23, and the requester added the note with the addresses at 13:30.

The model had read what it was given. The record is a snapshot taken at fetch time, and a later edit needs a new run. Running the two stages as separate workflow steps, with stage 1's input and output in the log, made this a two-minute check: the slimmed input showed that the field was selected and empty, which ruled out a selection bug before anyone rewrote the prompt.

## Where this stops

The mapping holds for one ServiceNow instance. Custom `u_` fields, the use of `change_plan` and which date field is filled are configuration choices, so check them against your own instance's records before copying the field list. Display values make the record readable, but they are labels: code that compares states should use the stored value or `sysparm_display_value=all`.

The check worth keeping is to log the exact input the model received. When an answer is wrong, that log tells you whether to fix the fetch, the selection or the prompt.

## References

- ServiceNow, [Table API](https://www.servicenow.com/docs/r/zurich/api-reference/rest-apis/c_TableAPI.html), including `sysparm_display_value`
- Anthropic, [Prompting best practices: chaining prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
