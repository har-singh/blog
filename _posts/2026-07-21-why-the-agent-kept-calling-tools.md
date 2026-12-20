---
layout: post
title: I gave the agent the answer. Why did it look it up again?
date: 2026-07-21 12:00
author: har-singh
comments: true
categories: [blog]
---

I was looking at an AI workflow that did some research before asking a model to prepare a plan. The idea was to save the model a few trips to the search tools.

It kept making the calls anyway.

The explanation was in the instructions. They specified a required sequence of three calls. They didn't even tell the model to read the information we'd prepared for it.

## An example

Imagine supplying an inventory row with the product name, current stock and location, then giving the assistant these instructions:

> Look up the product. Check its stock. Find its location.

It can follow every instruction perfectly and waste three calls.

What I'd write instead:

> Read the supplied inventory first. Look up any missing, conflicting or out-of-date information. Say which question the lookup resolves.

That last sentence gives me something useful to look for in the run history.

There are still checks I'd insist on every time, such as checking availability immediately before taking an order. I'd name those separately. Otherwise the assistant can't tell a compulsory check from a suggested way of finding an answer.
