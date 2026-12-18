---
layout: post
title: What did the chatbot actually search for?
date: 2025-05-13 12:00
author: har-singh
comments: true
categories: [azure]
---

One detail I liked in an Azure AI Search tutorial was what happened **before** the application searched its documents.

Imagine this exchange:

> Does the small rucksack fit in an overhead locker?
>
> What about the larger one?

The second question makes sense in the conversation. On its own, it's a fairly poor search query.

The example used the chat history to work out the intent of a follow-up question. It then turned the search text into an embedding, a list of numbers representing its meaning, and asked the search index for nearby documents.

For this example a useful intermediate query might be *large rucksack dimensions for cabin baggage*. That's something I can inspect before looking at the final answer.

## Where I'd look when the answer is wrong

1. Did the rewritten query keep the right product and question?
2. Did the search return the relevant product information?
3. Did the answer use the dimensions from that information?

These are three different problems. Changing the wording of the final answer prompt is unlikely to help if the search has already selected the wrong rucksack.
