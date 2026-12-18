---
layout: post
title: What do I leave for the next coding session?
date: 2026-10-31 12:00
author: har-singh
comments: true
categories: [git]
---

I kept asking coding assistants to write handovers. The longer a project ran, the more of its previous life I seemed to be carrying into every new chat.

Much of that information was already in Git.

I started separating the things I wanted a new session to know by how long they were likely to remain true.

| Question | Where I'd look |
|---|---|
| Why does the project exist? | A short description of its purpose |
| Why did we choose this design? | A decision record or the commit message |
| What changed recently? | Git history |
| What was I in the middle of? | A small working note |

## An example of the working note

> **Focus:** Offline edits to an attendance register.
>
> **Next:** Check what happens when the connection returns after a class change.
>
> **Later:** Decide how long to keep old registers on the device.

I'd replace this note as the work moves on. I don't want a running diary of every change.

The useful test is to open a fresh session. Can it identify the unfinished question without proposing a decision I've already rejected? If not, I look for the missing reason before adding more history.
