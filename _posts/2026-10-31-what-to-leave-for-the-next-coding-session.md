---
layout: post
title: "Session memory for a coding assistant: sorting notes by how long they stay true"
date: 2026-10-31 12:00
comments: true
categories: [git]
---

A coding assistant starts every chat knowing nothing about the previous one, and the project notes I kept for it had become a pile of feature detail that every new feature contradicted. Sorting what a new session needs by how long each fact stays true fixed both: stable goals and constraints in one place, decisions in decision records and commit messages, recent changes in Git history, and the current state in one small file that is overwritten, never appended to.

## Session amnesia and context drift

I direct the work in my personal repositories, and an assistant writes much of the code. Two problems kept recurring. **Session amnesia**: each session started blind, and I re-explained what we were in the middle of. **Context drift**: over a long session, or across sessions, the work slid away from what I had intended.

Each repository already had a short vision, architecture decision records (ADRs), and two lists meant to change rarely: "core needs" and "business rules". The vision and the ADRs worked. The two lists did not. A review step promoted feature detail into them, so each new feature appeared to break a rule, and the lists changed with almost every feature. I could not review them line by line, so the detail accumulated unchecked.

The name was part of the problem. "Business rules" is the term for granular rules that change with policy, so it invited exactly the detail I did not want there.

## Four questions, four homes

| What a new session asks | Lifetime | Home |
|---|---|---|
| What is this for, and what must always hold? | Years | Goals and constraints in the agent instructions file |
| Why was this chosen over that? | Until superseded | An ADR, or the commit message body for smaller choices |
| What changed recently? | Already history | `git log` |
| What was I in the middle of? | Days | A small memory file, rewritten as the work moves on |

The two lists became **Goals** and **Constraints**, after sections 1 and 2 of arc42, a public template for architecture documentation. I chose a published convention over inventing names: its sections already set the expected level of detail. Constraints are widened from arc42's technical and organisational limits to include behaviour that must always hold.

Both lists share one bar: an entry must hold whatever feature comes next. "Works against any endpoint and key: providers change" passes. "Uses the `/responses` route and its key header" does not; that belongs in the code, and the reason for it in the commit body.

## The memory file

The current state lives in `memory.md`, modelled on the `activeContext.md` file of the Cline Memory Bank. It has three sections:

> **Focus:** Offline edits to the attendance register.
>
> **Next steps:**
> - Check what happens when the connection returns after a class change.
>
> **Backlog:**
> - Decide how long to keep old registers on the device.

The last session that changes any of the three rewrites the file in its final commit. Backlog items are deleted when done or dropped. Nothing is appended, so the file stays the length of the current work.

A template suggested to me also had a "Recent decisions" section. I left it out. Decisions already have homes, ADRs and commit bodies, and a copy in a status file goes stale while the original stays correct. Recent changes are what Git records anyway.

## When the memory file is out of date

A session that ends without rewriting the file leaves it behind the code. The fallback is that a new session reads the memory file and then the commits made since it last changed:

```sh
git log --no-merges --format='%h %s%n%b' \
  "$(git log -1 --format=%H -- memory.md)..HEAD"
```

Commit bodies carry the reasons, so the history after the last rewrite fills most of the gap. A stale memory file costs a few extra lines of reading, not a wrong turn.

## Limits

This arrangement is new as I write. The bar for goals and constraints is a judgement, and a review step can still let feature detail through. The test I will apply is a fresh session on a project mid-feature: can it name the unfinished question from the memory file and history, without re-proposing a choice an ADR already rejected? If it cannot, the missing piece is more likely a reason than more history.

## References

- arc42, [Section 1: Introduction and Goals](https://docs.arc42.org/section-1/) and [Section 2: Architecture Constraints](https://docs.arc42.org/section-2/)
- Cline, [Memory Bank](https://docs.cline.bot/best-practices/memory-bank)
- Michael Nygard, [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [AGENTS.md](https://agents.md/), an open format for instructions to coding agents
- Git, [`git log`](https://git-scm.com/docs/git-log)
