---
layout: post
title: "Rebuilding a chat archive without losing sessions that vanish from the source"
date: 2026-10-24 12:00
comments: true
categories: [blog]
---

A database rebuilt from its sources is a **mirror**: when a conversation disappears from every source, the next rebuild drops it too. To make my chat catalogue an **archive** instead, I add the previous build as the last, lowest-priority input to each rebuild. A session missing from every live source then survives, because the old catalogue still holds it. The price is that the catalogue stops being a disposable build product: it may hold the only remaining copy of a conversation.

## Why the sources lose conversations

I keep my AI chat history in one searchable SQLite database, so I can find an earlier discussion without remembering which machine or service it happened on. On 24 October 2026 it held about 800 sessions, drawn from:

- the GitHub Copilot session store on a remote development host;
- copies of Copilot chats imported from two laptops;
- exports downloaded from other chat services.

Each source can lose conversations without warning. A laptop is rebuilt, the editor prunes old local chats, a new export replaces the previous one. A rebuild that reads only the current sources reflects those losses faithfully:

```text
First build:    A B C
Sources later:    B C D
Rebuild:          B C D      (A is gone)
```

## Three ways to build it

I weighed three designs:

1. **Query the sources directly**, attaching each at search time. Nothing persists once a source loses a session.
2. **Rebuild a merged database from the current sources.** One code path, but the same loss as above.
3. **Rebuild from the current sources plus the previous merged database.**

The third keeps the simplicity of a full rebuild, with no incremental update logic to get wrong, while accumulating every session ever seen.

## Merge rules

The rebuild reads the inputs in a fixed order: the upstream Copilot store first, then the other databases alphabetically, then the previous catalogue. A session ID can appear in several inputs, so the merge needs a rule for which copy wins:

- **First copy wins**, so a fresh upstream row outranks a stale one in the old catalogue.
- **Except** that a copy with a repository name replaces one without. The same remote session imported on a laptop lacks the repository, and without it the session cannot be found by project.
- **Turns come from the winning copy only.** Interleaving messages from two copies of one conversation would produce a transcript neither source contains.

SQLite's `ATTACH` makes this a few statements per input. A simplified version of the step for one source, leaving out the repository exception:

```sql
ATTACH DATABASE 'file:laptop-a.db?mode=ro' AS src;

CREATE TEMP TABLE new_ids AS
SELECT id FROM src.sessions
WHERE id NOT IN (SELECT id FROM main.sessions);

INSERT INTO main.sessions (id, title, repository, created_at)
SELECT id, title, repository, created_at
FROM src.sessions WHERE id IN (SELECT id FROM new_ids);

INSERT INTO main.turns (session_id, turn_index, user_message, assistant_response)
SELECT session_id, turn_index, user_message, assistant_response
FROM src.turns WHERE session_id IN (SELECT id FROM new_ids);

DROP TABLE new_ids;

DETACH DATABASE src;
```

Opening each source with `mode=ro` guarantees the build never writes to a source. The new catalogue is written to a temporary file beside the old one and renamed over it with `os.replace`, which is atomic on the same file system. If the build fails, the previous catalogue is untouched, and it is still there as an input for the next attempt.

## What it does not protect

The same day, I asked whether a session that disappears from a source would vanish at the next rebuild. Reading the merge code gave a more precise answer than "no":

- **A whole session that disappears** stays: the old catalogue supplies it.
- **A session that is truncated** in a higher-priority source does not stay intact. That source's copy wins, and its turns replace the fuller copy held in the old catalogue.
- **An empty source** adds nothing and removes nothing. **A corrupt one** stops the build, leaving the old catalogue in place.

So the design preserves sessions, not every revision of a session, and it does not choose the longest copy. Letting the copy with more turns win is possible, but longer is not always more correct; it would trade one assumption for another.

## The catalogue now needs a backup

Before this change, losing the database cost a rebuild. Now it can cost conversations that exist nowhere else, and they cannot be recovered from the sources. The catalogue needs the treatment of primary data: a backup, and the same care as the private material it contains. SQLite's online backup API, or `.backup` in the `sqlite3` shell, copies a consistent snapshot even while the file is in use.

## References

- SQLite, [`ATTACH DATABASE`](https://www.sqlite.org/lang_attach.html).
- SQLite, [URI filenames](https://www.sqlite.org/uri.html), including `mode=ro`.
- SQLite, [Online Backup API](https://www.sqlite.org/backup.html).
- Python documentation, [`os.replace`](https://docs.python.org/3/library/os.html#os.replace).
