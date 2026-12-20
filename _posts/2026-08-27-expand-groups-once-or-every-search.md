---
layout: post
title: Expanding nested groups once or on every search
date: 2026-08-27 12:00
author: har-singh
comments: true
categories: [networking]
---

I wanted to search a configuration for an address. The awkward part was that the address might never appear in the rule itself.

```text
reporting-apps
  ├── europe
  │     └── reports-01
  └── reports-02
```

If the rule refers to `reporting-apps`, finding `reports-01` means following two references. I can do that whenever somebody searches, or when I build the index.

For a snapshot I expect to search repeatedly, I prefer to do the work at import time. The search then has a collection of resolved members to compare rather than a tree to walk for every question.

## What I'd keep alongside the result

- The original name on the rule.
- The path through the groups to the member.
- Any unresolved names or circular references.

Without the first two, I can find a match but struggle to explain it. Without the third, a failed expansion looks exactly like a group with no matching members.

The price of doing this up front is freshness. I need to know which configuration the index represents. A very quick answer from last week's snapshot may be the wrong answer today.
