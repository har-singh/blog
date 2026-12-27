---
layout: post
title: "Why an F5 APM session ID cannot be a database primary key"
date: 2026-12-17 12:00
comments: true
categories: [f5]
---

F5 BIG-IP Access Policy Manager (APM) reuses its eight-hex-digit session IDs. A SQLite database of VPN sessions that used the ID as its primary key had silently merged unrelated sessions into single rows, some of them on the same day. The fix separates two jobs: a generated integer key identifies a row, and the log's lifecycle events decide which lines belong to one session. Keeping per-file fragments of evidence, rather than only merged rows, lets the sessions be derived again if that rule changes.

## The database and its assumption

APM logs every VPN session as a series of lines tagged with the access profile and a session ID: a `New session from client IP` line when it starts, then the username, the assigned address, the client type and so on, and finally a `Session deleted` line. In November I built a SQLite database from these logs so that session details would outlive the rotated log files.

A session can last days and span several rotated files, so the ingest **upserted** by session ID: insert a row the first time an ID appears, and on later files update it, keeping the earliest start and the latest end. That design rested on one assumption, which I stated with confidence at the time: a session ID is unique.

## Counting deletions

In December, preparing to load years of archived logs into a second database, I asked whether anything would detect a duplicate ID. Nothing would. But most sessions end with a deletion, so an ID with two deletion events has probably been used twice.

The database stored deletion as a yes/no flag, which hides the count; the source logs do not. Across the eight rotated logs still available:

- **9** session IDs had two deletion events;
- **7** of those also had two distinct `New session` events;
- **3** had both deletions on the same day;
- all **9** had been merged into single rows.

Whatever the appliance's reason, its IDs are not unique over time, and the same-day cases ruled out the quick fix of keying on ID plus date.

## What a merge does

With synthetic times:

```text
08:00  3c9c3026  New session from client IP 203.0.113.7
08:20  3c9c3026  Session deleted
13:00  3c9c3026  New session from client IP 198.51.100.24
13:05  3c9c3026  Session deleted
```

Keyed by ID, this becomes one row: start 08:00, end 13:05, a session of five hours and five minutes from one client address, whichever was written last. The two real sessions lasted 25 minutes in total, from different addresses. Any report of session duration, concurrent users or addresses per user inherits the error.

## Identity and grouping as separate jobs

Two established conventions fit.

**Surrogate key.** A database-generated integer identifies each row. The F5 session ID stays as an indexed, searchable column, but it is an attribute that can repeat, not an identity.

**Start/stop pairing.** RADIUS accounting pairs a session's Start and Stop records under one accounting session ID. APM's IDs are not unique across lifecycles, so the pairing idea transfers but the uniqueness does not. A `New session` line for an ID that has already started or been deleted opens a new **session instance**; a second deletion on its own does not, because messages for an ID can still follow a deletion, and two deletions without a visible start do not say where to split.

The first replay of the logs with this rule exposed an edge case: ordinary setup messages can precede the `New session` line for the same ID. Treating every `New session` line as a boundary split many genuine sessions in two. The rule that held:

```python
is_start = message.lstrip().startswith("New session from client IP")
current = open_instances.get(session_id)
if current is None or (is_start and (current["started"] or current["deleted"])):
    current = new_instance(session_id)      # new row, new surrogate key
    open_instances[session_id] = current
if is_start:
    current["started"] = True
```

Lines arriving before the start marker join an unstarted instance; the marker then completes it rather than opening another. Replaying the eight logs with this rule kept all nine reused IDs in separate rows, including the three same-day cases. Rotated files must also be ingested oldest first, so a continuation line is applied to the right instance.

## Keeping the evidence: fragments

Merging each file straight into session rows has a deeper weakness: the result depends on file order, and a wrong merge is permanent once the raw logs are gone. The redesign stores **fragments**: one fragment is one session instance's lines within one log file, with its first and last timestamps, message count, start and deletion markers, extracted details, and the file and position it came from. A start within a file opens a new fragment.

Sessions are then derived: for each F5 ID, fragments are ordered by start time, file order and position, and consecutive fragments join the same instance until one shows a new start after a start or deletion. A view combines each instance's fragments, with the earliest start, latest end, summed message count and latest non-empty details, so reports still see one row per session.

| Fragment | File | F5 ID | Shows | Instance |
|---|---|---|---|---|
| 1 | `apm.3` | `3c9c3026` | start | 1 |
| 2 | `apm.2` | `3c9c3026` | deletion | 1 |
| 3 | `apm.2` | `3c9c3026` | start | 2 |

If the grouping rule changes, every session can be rebuilt from the fragments alone. Deleting a session deletes its fragments too; otherwise the next derivation would bring it back.

## Limits

Rows merged before the change stay merged: their database records hold only an earliest start, a latest end and a deletion flag, and nothing about what happened in between. Where the source logs survive, re-ingesting them separates the sessions; where they do not, the merge cannot be undone. A migrated legacy row is treated as already started, so a later start with the same ID becomes a separate instance rather than extending it.

## References

- F5, iRules events [`ACCESS_SESSION_STARTED`](https://clouddocs.f5.com/api/irules/ACCESS_SESSION_STARTED.html) and [`ACCESS_SESSION_CLOSED`](https://clouddocs.f5.com/api/irules/ACCESS_SESSION_CLOSED.html), the APM session lifecycle
- IETF, [RFC 2866: RADIUS Accounting](https://www.rfc-editor.org/rfc/rfc2866.html), section 5.5, `Acct-Session-Id`
- SQLite, [Rowid tables](https://www.sqlite.org/rowidtable.html) and [`CREATE VIEW`](https://www.sqlite.org/lang_createview.html)
- Wikipedia, [Surrogate key](https://en.wikipedia.org/wiki/Surrogate_key)
