---
layout: post
title: Writing the first prompt at the end of the conversation
date: 2026-11-30 12:00
author: har-singh
comments: true
categories: [blog]
---

I rarely know my best opening question at the start of a coding session. Sometimes I don't even know the name of the thing I'm asking about.

I direct the work and a coding assistant does much of the implementation. A fair amount of the conversation is me learning what the alternatives are, rejecting some and changing my mind.

I've started asking for the opening prompt **in hindsight**.

Here's an example of the difference:

> Can we simplify the deployment?

After exploring the problem, that might become:

> Keep the application workflows unchanged. Replace the separate create and update paths in the shared deployment with one declarative template. Show me how an existing app and a new app would use it. Don't deploy either.

The useful part isn't the extra words. It's knowing what must stay the same and which decision has already been made.

I ask the assistant to use my messages as the source, distinguish its suggestions from decisions I accepted and point out which turns supplied the missing information.

I wouldn't have been able to write the second prompt first. I might be able to use it next time.
