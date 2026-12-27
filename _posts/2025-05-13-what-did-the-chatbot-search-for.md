---
layout: post
title: "Tracing a RAG chatbot: what it searched for and what it answered"
date: 2025-05-13 12:00
comments: true
categories: [azure]
---

A retrieval-augmented generation (RAG) chatbot answers in three steps: it decides what to search for, searches a document index, then writes an answer from what came back. When the answer is wrong, the trace of those three steps shows which one failed. In one run of Microsoft's Azure AI Search tutorial app, the search returned exactly the right documents and the answer still named six brands that appeared nowhere in them.

## The tutorial app

I built the app from Microsoft's tutorial for a custom RAG chat app on Azure, using its sample catalogue: twenty Markdown files describing products sold by a fictional outdoor-gear shop. A script split the files into chunks of up to 800 tokens, turned each chunk into an **embedding** (a vector of numbers representing its meaning; here from `text-embedding-ada-002`) and loaded them into an Azure AI Search index.

For each question, the app:

1. **Rewrites the query.** If there is chat history, a prompt asks the model to turn the latest message into a standalone search query.
2. **Retrieves.** It embeds the query and asks the index for the three nearest chunks (a *k*-nearest-neighbour vector search).
3. **Generates.** It sends the question, the history and the three chunks to a chat model (`gpt-35-turbo`) with a system prompt that says, among other things, "Don't try to make up any answers."

The tutorial used prompt flow, whose **tracing** records each function call with its inputs and outputs. That record is what makes the steps inspectable.

## Why the rewrite step exists

A follow-up question is often a poor search query. The tutorial's own few-shot example in the rewrite prompt shows it:

```text
user:       are the trailwalker shoes waterproof?
assistant:  Yes, the TrailWalker Hiking Shoes are waterproof. ...
user:       how much do they cost?

search query: price of Trailwalker Hiking Shoes
```

Embedding "how much do they cost?" on its own would find chunks about prices in general. The rewritten query carries the product name from the history, so the nearest chunks are about the right shoe. The app skips this step when there is no history and searches with the question as typed.

## What the trace showed

I asked a first question with no history: *what brands make Footwear?* The trace, abridged:

| Step | Input | Output |
|---|---|---|
| Rewrite | skipped: no history | `what brands make Footwear?` |
| Embed | the query | one 1,536-dimension vector |
| Search | vector, *k* = 3 | two chunks for the TrailWalker Hiking Shoes and one for the TrekReady Hiking Boots, all brand **TrekReady** |
| Generate | question and the three chunks | "Some popular brands that make outdoor and hiking footwear include Merrell, Salomon, Columbia, The North Face, Keen, Vasque, and TrekReady." |

Retrieval did its job. The catalogue's three footwear products are all TrekReady, and all three retrieved chunks name that brand. The generation step then answered a broader question than the one the documents could support: it listed six real-world brands from the model's own training, despite the instruction not to make up answers. Only the last brand on the list came from the retrieved text.

The answer alone looks plausible, even helpful. Without the trace I would have had no way to tell whether the index lacked those brands, the search missed them, or the model added them.

## Where to look when an answer is wrong

Each step has its own failure, and each needs a different fix:

1. **Rewrite.** Did the search query keep the product and the question? A wrong rewrite needs a better rewrite prompt or more history, not changes to the index.
2. **Retrieve.** Did the returned chunks contain the facts? If not, the problem is chunking, the embedding model or *k*; the answer prompt cannot recover facts it never received.
3. **Generate.** Did the answer stay within the chunks? If it went beyond them, as here, the fix belongs in the answer prompt or a groundedness check, not in the search.

Checking the steps in order avoids tuning the wrong one. Rewording the answer prompt does nothing if the search has already picked the wrong product; tuning the search does nothing if the model ignores what it was given.

## Limits

This is one recorded run of a tutorial app with a 2024-era model and a tiny catalogue. It shows the method of localising a failure, not how often grounded prompts are ignored. The question also invited the error: "what brands make footwear?" reads as a general-knowledge question, and the system prompt did not say to answer only about the shop's own products.

## References

- Microsoft Learn, [Part 2: Build a custom knowledge retrieval (RAG) app](https://learn.microsoft.com/en-gb/azure/ai-studio/tutorials/copilot-sdk-build-rag), the tutorial the app follows.
- Microsoft Learn, [Retrieval-augmented generation in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview).
- Microsoft Learn, [Vector search in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/vector-search-overview).
- Prompt flow, [Tracing](https://microsoft.github.io/promptflow/how-to-guides/tracing/index.html).
- Patrick Lewis et al., [“Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”](https://arxiv.org/abs/2005.11401), NeurIPS 2020.
