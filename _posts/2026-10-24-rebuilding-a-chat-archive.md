---
layout: post
title: How can I rebuild a chat archive without losing old conversations?
date: 2026-10-24 12:00
author: har-singh
comments: true
categories: [blog]
---

I had conversations on several machines and exports from different services. I wanted one searchable SQLite database, so I could rebuild it whenever I collected another export.

Then a question occurred to me. What happens if a conversation disappears from the source?

```text
First export:   A B C
Second export:    B C D
```

Rebuilding from the second export gives me B, C and D. That's a good mirror and a bad archive.

## Use yesterday's catalogue as another input

I build a new database from the available sources and include the previous catalogue last. If a session is missing everywhere else, the previous copy is still available.

When two sources contain the same session, I prefer a copy with repository information. Otherwise source order decides. I take the conversation from one copy rather than interleave messages from both.

This preserves a session that vanishes from a source. It doesn't preserve every revision of a session that changes, or guarantee that the winning copy is the longest.

There's an important consequence. Yesterday's catalogue may now contain the only remaining copy of a conversation. It's no longer just a disposable build product. I need to back it up and treat it as private data.
