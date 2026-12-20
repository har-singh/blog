---
layout: post
title: What 130 topics told me about 7,281 prompts
date: 2026-11-23 14:00
author: har-singh
comments: true
categories: [blog]
---

I wanted to find related ideas across my chats without remembering which project I was working on at the time.

For one experiment I kept 7,281 user prompts. I represented each prompt as a vector, reduced the number of dimensions with UMAP and used HDBSCAN through BERTopic to group similar prompts.

| Result | Count |
|---|---:|
| Topics, excluding outliers | 130 |
| Prompts assigned to a topic | 4,143 |
| Prompts left as outliers | 3,138 |

My first reaction was to wonder how to bring that 43.1% outlier figure down.

Then I thought about the sort of messages I send. *What about the other one?* might be a perfectly good question in a conversation about Azure. On its own there's very little to tell a clustering algorithm whether I'm discussing Azure, a book or a car.

That's a possible explanation, not something the experiment established.

I checked that every selected prompt had a result. I hadn't established whether the topics were useful. My next check would be to pick a subject I actually want to revisit and see which useful messages the grouping finds and which it leaves behind.
