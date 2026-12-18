---
layout: post
title: My classifier scored 66%. One guess would have scored 76%
date: 2026-11-23 16:00
author: har-singh
comments: true
categories: [blog]
---

I tried classifying what I was doing in a chat message. Was I giving an instruction, stating something, making a commitment or expressing a reaction?

I started with 200 examples labelled by a language model. A logistic regression classifier using prompt embeddings scored 66% accuracy in five-fold cross-validation.

Then I looked at the labels.

| Label | Examples |
|---|---:|
| Directive | 152 |
| Assertive | 43 |
| Expressive | 3 |
| Commissive | 2 |
| Declaration | 0 |

Predicting *directive* for every message would get 152 out of 200 right. That's 76%, without reading a word.

Accuracy wasn't even my main concern. The classifier scored zero F1 on the two smallest represented classes. With only two or three examples, there weren't enough to put one in each validation fold. And 46 of the draft labels had been flagged for review.

This was an experiment against provisional labels, not a measurement of how accurately a model understands me.

Before trying another algorithm, I'd review a small, varied set of messages and decide which distinctions I can make reliably myself. Otherwise I may be measuring how well one model imitates another's guesses.
