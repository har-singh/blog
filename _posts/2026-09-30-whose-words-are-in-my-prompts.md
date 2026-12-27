---
layout: post
title: "Separating typed prompts from pasted text before analysing them"
date: 2026-09-30 12:00
comments: true
categories: [blog]
---

A chat log records who **sent** each message, not who **wrote** it. Before analysing 2,907 of my own prompts to a coding assistant, I had to set aside the plans and handovers I had pasted in from other sessions, because they were written by a model and would have passed for my habits. Two independent analyses of the same export then disagreed on the count of "my" prompts, 2,644 against 2,580, because they drew that line differently.

## The export

I wanted to see how I work with GitHub Copilot: how long my prompts are, what I ask for repeatedly and where the collaboration goes wrong. A script extracted every user message from the chat history on one development host, 17 April to 30 September 2026, into a single chronological Markdown file. Each record had a timestamp, a workspace and a session title. The file held 2,907 records.

Reading a sample made the problem plain. Many prompts were a few words, lower case, with typos. Others were pages long, with headings, acceptance criteria and bold bullet points. Those were mostly **handovers**: a summary or plan that one assistant session wrote and I pasted into a fresh session to carry the work on. The receiving session saw them as user messages, and so did the export.

Counting a handover as my prompt distorts exactly what I wanted to measure. If a generated plan contains three stopping conditions, a count of "how often I state when to stop" rises by three, and that measures the handover template, not me.

## Two analyses, two definitions

I asked two models, in separate sessions and without access to each other's output, to analyse the file with the same rule: only prompts I typed are my words; anything marked as possibly pasted, or that reads like a model-written plan or handover, is excluded or reported separately. Each documented how it applied the rule.

| | First analysis | Second analysis |
|---|---:|---:|
| Records | 2,909 | 2,907 |
| Over 1,500 characters, marked "may be pasted" | 205 | 205 |
| Other pasted or model-written | 60, by a format heuristic | 30, by manual review |
| Empty, attachment-only or diagnostic | not separated | 92 |
| **Candidate prompts** | **2,644** | **2,580** |
| Median words per candidate | 15 | 13 |

The first analysis treated a prompt as pasted if it was over 1,500 characters, or over 400 characters with Markdown headings, tables, bold bullets or transcript markers. The second kept the 1,500-character marker, then excluded passages by reading them: a structured implementation handover, a quoted assistant report ("I've added it to …"), a writing-style template, and a reply from someone else pasted for context. It also kept the first paragraph of 22 mixed prompts, where I had typed a line and then pasted material beneath it. Both called the remainder **candidate** prompts, meaning plausibly mine, not verified as mine: unfenced pasted text can still hide inside a short prompt.

Neither rule is wrong. A length threshold is cheap and reproducible; manual review catches short handovers and keeps long prompts I really did type, at the cost of judgement calls that are hard to repeat.

## Words that are clicks

Some short prompts were not typed either. "Start implementation" appeared 102 times across 16 workspaces. It is almost certainly the button that hands a plan from Copilot's planning agent to the implementing one, so it records a click, not a choice of words. Repeated UI prompts such as "continue to iterate?" belong in the same category. They are evidence of *what I did*; they say nothing about *how I write*.

## Freezing the input

The two analyses also differed for a duller reason: the input changed under them. The first analysis found that multi-line session summaries had leaked into prompt bodies (about 158 KB of text I never wrote, including one July preamble repeated 56 times); the file was regenerated that evening. The second analysis, running at the same time, saw two new records appear at the end of the file and pinned its result to the first 2,907 records with a SHA-256 hash:

```python
import hashlib
import re
from pathlib import Path

records = re.split(r"^## (?=\d{4}-\d\d-\d\d \d\d:\d\d · )",
                   Path("prompts.md").read_text(), flags=re.M)[1:]
prefix = records[:2907]
print(hashlib.sha256("".join(prefix).encode()).hexdigest())
```

With the hash recorded, anyone rerunning the counts can tell whether they are reading the same input. Without it, two reports with different denominators can both be accurate and still not be comparable.

## What I would keep for the next analysis

- **Two views of the corpus.** What the assistant received, including pasted material and clicks, answers questions about the conversation. What I can reasonably attribute to myself answers questions about my habits. They are different populations; neither should be added to or averaged with the other.
- **Attribution as labelled classes**, not a yes/no flag: typed, pasted handover, quoted assistant text, someone else's words, UI action. A doubtful prompt goes to its own class instead of being forced into one.
- **One frozen, fingerprinted input** for every analysis that will be compared.

## References

- Timnit Gebru et al., [“Datasheets for Datasets”](https://arxiv.org/abs/1803.09010), on recording how a dataset was collected and what it contains.
- W3C, [PROV Overview](https://www.w3.org/TR/prov-overview/), a standard model for recording the provenance of data.
- Python documentation, [`hashlib`](https://docs.python.org/3/library/hashlib.html).
