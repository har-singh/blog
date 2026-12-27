---
layout: post
title: "Why local and remote copies of a Copilot chat differ in length"
date: 2026-11-10 12:00
comments: true
categories: [blog]
---

With VS Code's Remote-SSH, one GitHub Copilot chat is recorded in at least three places: on the laptop running the editor, and in a session store and a transcript on the remote host. Comparing one four-turn session across them, the replies differed in length by up to 551 characters. Most of the difference had a mundane cause: the laptop keeps the progress messages the assistant shows while it works; the remote session store keeps only the final message. Which copy is "right" depends on what an importer means by a reply.

## Why the comparison mattered

I collect Copilot chats into a single SQLite catalogue, and the same session can arrive from both sides of a Remote-SSH connection. When two copies share a session ID, the catalogue keeps one. At the time, the merge preferred the remote store's copy, because only it records the repository the session belonged to. Before trusting that rule, I wanted to know what each copy actually held.

The three records of the session:

- **Local store:** the editor's chat data on the laptop, imported into the catalogue. Each reply is split into parts: text, progress messages, tool calls, references.
- **Remote session store:** a SQLite database on the host with one prompt and one reply per turn, plus the repository and branch.
- **Remote transcript:** a JSON Lines file on the host with one event per line: user messages, each assistant message, tool starts and completions.

## Comparing without reading the conversation

The session was private, so I compared lengths, counts, timestamps and identifiers rather than text. All sources were opened read-only. One assumption had to be checked first: that the local reply is its text parts concatenated with no separator. In every turn, the parts' lengths summed to the stored reply length.

| Turn | Local | Remote | Gap | Explanation |
|---|---:|---:|---:|---|
| 0 | 954 | 1,071 | 117 | Partly inline references; rest unexplained |
| 1 | 1,464 | 913 | 551 | Six progress messages in the local copy; 4 unexplained |
| 2 | 736 | 758 | 22 | Probably two inline references |
| 3 | 152 | 153 | 1 | Unexplained |

**Progress messages.** In turn 1 the local copy held six commentary parts, the short updates shown while the assistant runs tools. Their lengths were the same as six commentary messages in the transcript:

```text
51 + 145 + 83 + 90 + 74 + 104 = 547
```

That accounts for 547 of the 551 characters. For turns 0 to 2, the remote store's reply was exactly as long as the transcript's last non-empty assistant message. The remote store keeps the final message only.

**Inline references.** The gap ran the other way in turns 0 and 2: the remote copy was longer. When a reply mentions a file or symbol, the local store keeps it as a separate reference part rather than as text, so the local text is shorter. Turn 0 had seven such references, but their names total 166 characters, which does not reproduce the 117-character gap. The direction fits; the arithmetic does not, and I left it unexplained.

## Timestamps and a missing tool call

The two stores also disagreed on when each turn happened, by 15 to 94 seconds. Neither was wrong. In turns 1 to 3, the local timestamp falls 72 to 132 milliseconds before the transcript's first event for the turn: it marks the **request start**. The remote timestamp falls 0.1 to 4.7 seconds after the turn's last transcript event: it marks when the store **wrote the reply**. The gap is the turn's duration plus that write lag.

The transcript was the least complete record at the end of the session. The local store counted 17 tool calls; the transcript had start and completion events for 16. The missing terminal call started a second before the transcript's last event and finished 1.7 seconds after it; its ID appears in an assistant message, but its execution events do not. The final turn's reply was also written to the remote store after the transcript's last event, so the transcript does not contain it.

## What this means for the importer

No copy is a superset of the others:

- The remote store has the repository and the final answer, without progress messages.
- The local store has the progress messages and tool output, but keeps references outside the text.
- The transcript has every intermediate step, and may stop before the turn finishes.

So "keep the longer copy" is not a sound merge rule: length mixes up two separate questions. The first question is what the catalogue should hold as a reply: the final answer, everything shown while the assistant worked, or the full event record. Once that is settled, the comparison becomes a check that each source supplies it.

This is one session from one version of Copilot Chat; other versions may store chats differently, and parts of three of the four gaps remain unexplained.

## References

- Visual Studio Code, [Remote Development using SSH](https://code.visualstudio.com/docs/remote/ssh).
- Visual Studio Code, [Manage agent sessions in VS Code](https://code.visualstudio.com/docs/copilot/chat/chat-sessions).
- [JSON Lines](https://jsonlines.org/), the one-record-per-line format used by the transcript.
- SQLite, [URI filenames](https://www.sqlite.org/uri.html), including read-only `mode=ro`.
