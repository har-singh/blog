---
layout: post
title: Before writing another firewall rule, which existing rule would I read?
date: 2026-12-14 12:00
author: har-singh
comments: true
categories: [networking]
---

I wanted a tool to help me review a request against an existing policy. Returning every rule that mentioned the source gave me plenty to read, but rarely in the order I'd have chosen.

Take a made-up request: a reporting application needs HTTPS access to a catalogue.

| Candidate | Source | Destination | Service |
|---|---|---|---|
| A | Reporting app | Unrelated service | HTTPS |
| B | Another reporting app | Catalogue | HTTPS |
| C | Reporting app | Catalogue | A different port |

I'd read B early. It tells me how access to this particular service is already expressed. It doesn't mean B permits the new request or that changing B is appropriate.

## Separate relevance from coverage

I moved towards filtering and ranking candidates, giving priority to the destination and service, then comparing the source. For each field I still want to see whether it matches exactly, covers a wider range or differs.

In one run the five candidates missed the useful existing rule. After changing the ranking, that rule came first and the proposed plan recognised it. One example is enough to explain why I changed the order, not enough to declare the search finished.

Search order is for the reviewer. It mustn't be confused with the order in which a firewall evaluates policy.
