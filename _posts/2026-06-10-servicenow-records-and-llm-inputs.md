---
layout: post
title: What should an AI assistant see from a ServiceNow record?
date: 2026-06-10 12:00
author: har-singh
comments: true
categories: [blog]
---

I started with a simple requirement: give a workflow a record number and get a draft for review. Then I wanted it to accept change requests as well as incidents.

Two records can look remarkably similar in the browser and quite different in the API.

| Question | Incident | Change request |
|---|---|---|
| Which table did my workflow read? | `incident` | `change_request` |
| Which time did it use? | `opened_at` | `sys_created_on` |

Those were choices in this workflow. Creation time and opening time aren't necessarily interchangeable, so I'd keep the original field name when the difference matters.

## Before asking the model

Code can validate a record number, select a table and obtain readable display values. The model can then concentrate on what the requester means, including qualifications hidden in the notes.

I split that interpretation from writing the proposed change. With the intermediate result visible, I can tell whether a missing destination was absent from the ticket, lost when selecting fields or missed during interpretation.

That's a much better starting point for troubleshooting than a very convincing final paragraph.
