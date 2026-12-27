---
layout: post
title: "Turning Azure Policy findings into a Jira backlog without duplicates"
date: 2026-04-02 12:00
comments: true
categories: [azure]
---

A resource that fails an Azure Policy on Monday and still fails on Tuesday is one problem, not two. Before a scheduled job turns compliance findings into Jira tasks, each finding needs a **stable identity**: a key built from what the problem is, never from when it was seen. Stored as a label on the task, the key lets every run ask "is this already tracked?" before creating anything, and gives closed tasks a defined way to come back.

## From a portal view to a backlog

Azure Policy evaluates resources against rules, such as "storage accounts must disable public network access", and records a compliance state for each pairing of *policy assignment* (a rule or set of rules applied at a scope) and resource. The Azure portal shows those states, but nobody is assigned to them and nothing tracks progress.

I designed a pipeline in GitHub Actions to move that view into the team's Jira project. It runs on a schedule, or by hand with a dry-run option, in five steps:

1. Query Azure Resource Graph for policy states that are `NonCompliant` under a management group.
2. Drop findings covered by an active *policy exemption*, Azure's formal record that a resource is excused from an assignment.
3. Categorise each finding by severity and owning team from a mapping file, and attach the subscription owner from the landing-zone configuration.
4. Create, skip or reopen a Jira task per finding.
5. Publish an HTML report: attached to a standing Jira issue, uploaded as a build artefact and summarised on the run page.

Step 4 is where a naive design fails. Create a task for every row and the second run duplicates the first. Include the run date in the identity and every run duplicates every earlier one.

## A key from the assignment and the resource

A policy state already carries the two identifiers that define the problem: the assignment ID and the resource ID. Lower-cased, joined and hashed, they become a short key that is identical on every run:

```python
import hashlib

def make_compliance_key(assignment_id: str, resource_id: str) -> str:
    raw = f"{assignment_id.lower()}|{resource_id.lower()}"
    return hashlib.sha256(raw.encode()).hexdigest()[:16]

make_compliance_key(
    "/providers/Microsoft.Management/managementGroups/mg-example"
    "/providers/Microsoft.Authorization/policyAssignments/deny-public-storage",
    "/subscriptions/00000000-0000-0000-0000-000000000001/resourceGroups/rg-app"
    "/providers/Microsoft.Storage/storageAccounts/stexample001",
)
```

The task carries the result as a label, such as `compliance-key:3f9c2a7e1b04d8c6`, and a JQL search on that label (`project = "OPS" AND labels = "compliance-key:…"`) finds it. Lower-casing matters because Azure resource IDs are case-insensitive: two spellings of one ID must produce one key.

Everything that may change between runs stays out of the key: the observation timestamp, severity, owner and the task's summary text.

## What a run does with an existing task

With an identity in place, each run has a rule for every combination of finding and task:

| Existing task | Action |
|---|---|
| None | Create a task |
| Open or in progress | Skip: leave the assignee's work alone |
| Closed, labelled `risk-accepted` | Skip permanently |
| Closed, no `risk-accepted` label | Reopen, with a comment that the resource is still non-compliant |

The third and fourth rows separate two kinds of "done". A task closed because someone believed it was fixed, while Azure still reports the resource as non-compliant, comes back on the next run. A task closed because the team accepted the risk carries a label that says so, and stays closed.

That label is the lighter of two escape hatches. The formal one is a policy exemption, which the pipeline honours earlier: the Resource Graph query returns only exemptions with no expiry date or one still in the future, so a finding reappears once its exemption lapses, and step 4 then finds, skips or reopens the task as usual.

## Duplicates before the key

Resource Graph can return the same assignment and resource pair more than once, and the same policy definition can flag a resource through both a direct assignment and an *initiative*, a bundle of policies assigned together. Before keys are computed, the pipeline keeps one finding per assignment and resource, then one per definition and resource, preferring the direct assignment.

## Limits

- **One task per assignment, not per rule.** The key has no field for the individual policy inside an initiative. A resource failing three policies in one initiative gets one task. Adding the policy definition reference ID to the key would split them, at the cost of more tasks.
- **Whole-assignment exemptions only.** An exemption can name specific policies within an initiative. The filter matches only the assignment and scope, so it treats such a partial exemption as covering the whole assignment.
- **No automatic closure.** A finding that disappears because the resource is fixed leaves its task open; closing it stays with the owner.

The report and the backlog also count different things. The report lists every non-compliant resource seen on the day; the backlog holds the work still to do. Their totals will not match, and should not be expected to.

## References

- Microsoft, [Get compliance data of Azure resources](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data)
- Microsoft, [Azure Resource Graph sample queries for Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/samples/resource-graph-samples)
- Microsoft, [Azure Policy exemption structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure)
- Atlassian, [Jira Cloud REST API v3: issue search](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/)
