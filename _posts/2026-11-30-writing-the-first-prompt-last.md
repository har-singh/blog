---
layout: post
title: "Writing the opening prompt in hindsight"
date: 2026-11-30 12:00
comments: true
categories: [blog]
---

The prompt I should have opened a coding session with is one I can only write at the end. I explore a topic I don't know well, and my goal, constraints and decisions arrive one message at a time. So I now ask the assistant, after the session, to rewrite my messages into the single prompt that would have done the job in one turn, and to say what my actual opener lacked.

## Why my first prompt is underspecified

I direct the work and a coding assistant does much of the implementation. Most of my sessions start in **exploratory search**: searching to learn, used when the domain is unfamiliar or the goal is not yet clear, as opposed to looking up something I already know I want. The chat is where I find out what the alternatives are, reject some and put my needs into words. A constraint often appears many turns in, as a correction.

That has a cost. Laban and colleagues compared models given a task in one fully specified prompt with the same task revealed piece by piece over several turns. Every model they tested did worse in the multi-turn version, by 39% on average across six tasks, mostly because the models made assumptions early and then relied on them.

Asking myself to state every constraint up front would fight how I think. The alternative is to capture the fully specified prompt once the exploring is done, so the next similar session can start from it.

## What the hindsight prompt contains

The instruction to the assistant is a short reusable prompt, saved as a skill so one command runs it. It asks for one message with these sections, each only where it has content:

1. **Goal**: what and why, in established terms.
2. **Context**: systems, files and facts I supplied.
3. **Task**: what to do, in order where order matters.
4. **Constraints**: every limit and negation, including those that arrived as corrections.
5. **Decided**: choices made and options rejected, so they are not proposed again.
6. **Output**: form, length, destination.
7. **Done when**: one observable check.
8. **Examples**: only ones I supplied.

Four rules keep it honest:

- **My messages are the source.** The assistant's replies only show what I accepted or rejected. Pasted material is not mine.
- **The latest position wins** when I changed my mind.
- **Nothing is added.** A point I never settled that would change the result is marked `[OPEN: question]` instead of guessed.
- **It is written as if nothing had been done yet**, so it reads as an opener, not a summary.

After the prompt, at most three lines name what my opener lacked and which turn supplied each piece.

## An example

The first session I ran it on was a review of my own prompting habits. I opened roughly with:

> Look at my saved chat sessions and report on my prompting style: what I do well and the gaps. I believe I use a Socratic approach.

The hindsight prompt began:

> **Goal:** improve my standing instructions so assistants fit how I work and stop spending reasoning on what one sentence could tell them; give me feedback on my prompting; record the analysis so the next run carries on from it.
>
> **Context:** I explore, then decide; I don't use Socratic questioning. My needs emerge late in the chat. I often end a claim with "Correct?" and expect it checked, not agreed with.
>
> **Constraints:** the assistant adapts to my habits; don't ask me to state constraints up front. The session stays read-only until I explicitly approve changes.
>
> **Decided:** a new need is read back as soon as I state it, and earlier proposals are re-checked against it.
>
> **Done when:** a dated report exists and the working notes point to it.

The three lines underneath said the opener lacked how I work, that the assistant should adapt to my habits, and that the analysis repeats and must leave a record, each tied to a turn number.

The difference is not length. The opener named a topic. The hindsight prompt names what must stay unchanged, which framing I had rejected and what "finished" means, none of which I knew at the start.

## Limits

I have run it on one session so far, so I cannot yet say how often I reuse the result. It is only as good as my messages: a decision I made silently, by accepting a proposal without comment, shows up only if the assistant reads my acceptance correctly, so the Decided section is the part to check.

## References

- Philippe Laban, Hiroaki Hayashi, Yingbo Zhou and Jennifer Neville, [“LLMs Get Lost In Multi-Turn Conversation”](https://arxiv.org/abs/2505.06120), arXiv:2505.06120 (2025)
- Gary Marchionini, [“Exploratory search: from finding to understanding”](https://doi.org/10.1145/1121949.1121979), *Communications of the ACM* 49(4), 2006, 41–46
- Anthropic, [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- OpenAI, [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)
