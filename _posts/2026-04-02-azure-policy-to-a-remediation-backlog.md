---
layout: post
title: Turning an Azure Policy report into a useful backlog
date: 2026-04-02 12:00
author: har-singh
comments: true
categories: [azure]
---

If a resource is non-compliant on Monday and still non-compliant on Tuesday, how many tickets should we have on Wednesday?

That question turned out to be more interesting than the Azure Resource Graph query.

I worked on a pipeline that collected non-compliant resources, checked exemptions, added ownership information and produced an HTML report alongside Jira tasks.

## A finding needs an identity

Imagine a storage account failing two controls. Using only the resource ID would combine two different problems. Using the report date as part of the identity would create both tickets again tomorrow.

A useful starting point is the resource, policy assignment and, for an initiative, the particular policy reference. Store a repeatable key on the task. Keep the observation date, severity and owner as information that can change.

Now the daily run has better questions to ask:

- Is there already an open task for this finding?
- Has an exemption expired?
- Did the problem return after the task was closed?

The report can show every observation. The backlog should tell somebody what still needs doing. Counting the rows in one won't necessarily tell you the size of the other.
