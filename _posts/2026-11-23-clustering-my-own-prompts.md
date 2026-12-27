---
layout: post
title: "Clustering 7,281 chat prompts with BERTopic: 130 topics and 43% outliers"
date: 2026-11-23 14:00
comments: true
categories: [blog]
---

I grouped 7,281 of my own chat prompts by meaning with BERTopic, to find related ideas across conversations without remembering which project each was in. With default clustering settings it produced 130 topics and left 3,138 prompts, 43.1%, as **outliers** belonging to no topic. Every check on the data passed; none of them showed whether the topics were any use. Before tuning the outlier share down, the topics need reading.

## The prompts

The input was my catalogue of AI chat sessions: 19,380 messages, of which 9,782 were my prompts. Not every prompt is worth clustering, so a preparation step set some aside, first match wins:

| Status | Rule | Prompts |
|---|---|---:|
| Excluded, short | under 20 characters | 1,486 |
| Excluded, long | over 5,000 characters | 194 |
| Excluded, pasted | a line opening a code fence, or an angle-bracket tag | 821 |
| **Kept** | | **7,281** |

Short prompts ("yes", "go on") carry no topic of their own. Long and pasted ones are mostly logs, code or text I did not write, and would pull clusters towards their content rather than my questions.

## The pipeline

Each kept prompt became an **embedding**, a vector representing its meaning, using the `all-MiniLM-L6-v2` sentence-transformer model (384 dimensions). The model reads at most 256 tokens, so longer prompts were cut into consecutive windows of up to 254 tokens; 333 prompts needed more than one. A prompt's vector was the mean of its windows' vectors, rescaled to unit length.

BERTopic then chains three established steps:

1. **UMAP** reduces the 384 dimensions to a handful, keeping prompts that were close together close together.
2. **HDBSCAN** finds dense regions in the reduced space. It does not need the number of topics in advance and, unlike *k*-means, does not force every point into a cluster: points in sparse regions are labelled `-1`, noise.
3. **c-TF-IDF** labels each cluster with the words that distinguish it from the others.

The configuration, with the precomputed vectors passed in:

```python
from bertopic import BERTopic
from sklearn.feature_extraction.text import CountVectorizer
from umap import UMAP

model = BERTopic(
    umap_model=UMAP(n_neighbors=15, n_components=5,
                    metric="cosine", random_state=42),
    vectorizer_model=CountVectorizer(stop_words="english"),
    calculate_probabilities=True,
)
topics, probabilities = model.fit_transform(texts, embeddings)
```

HDBSCAN ran with BERTopic's defaults, including a minimum topic size of 10.

## The result

| Measure | Value |
|---|---:|
| Topics, excluding outliers | 130 |
| Prompts assigned to a topic | 4,143 |
| Outliers (topic `-1`) | 3,138 (43.1%) |
| Wall time | 84 s |
| Peak memory | 925 MiB |

The checks covered the data, not the meaning. The topic table had exactly one row per kept prompt and none for excluded ones; the topic sizes summed to 7,281; every probability lay between 0 and 1; SQLite's integrity and foreign-key checks passed. All of that says the run is complete and consistent. None of it says that the prompts in any one topic belong together.

The outlier group's c-TF-IDF label was *need, code, use, information, does*: generic words, with no theme.

## Why not tune the outliers away straight away

There are two standard ways to shrink the outlier share:

- **Loosen the clustering**, for example by lowering the minimum topic size, so smaller groups count as topics. Risk: unrelated prompts merge.
- **Reassign outliers** to their nearest topic; BERTopic's `reduce_outliers` does this. Risk: prompts are forced into topics that do not fit.

Both make the number smaller without making the topics better, and the number is only a problem if the outliers are prompts that do belong to a theme. A random sample of 20 outliers, compared with the topics, answers that: if many clearly fit an existing topic, the clustering is too strict; if most are one-off requests, the outliers are real.

I suspect many are context-dependent follow-ups. *What about the other one?* is a clear question inside its conversation; on its own, nothing in it says whether the subject is a firewall rule or a car. That is a hypothesis this run did not test. One thing a first random sample of outliers did show: at least one outlier was not in English, which the English stop-word list and an English-trained embedding model handle poorly.

I deferred the tuning. The pipeline can be rebuilt from the catalogue at any time, so the outlier share is easy to change later. The next check is a practical one: pick a subject I actually want to revisit, read its topic, and see which useful prompts the grouping finds and which it leaves in the outliers.

## References

- Maarten Grootendorst, [“BERTopic: Neural topic modeling with a class-based TF-IDF procedure”](https://arxiv.org/abs/2203.05794), 2022.
- BERTopic documentation, [Outlier reduction](https://maartengr.github.io/BERTopic/getting_started/outlier_reduction/outlier_reduction.html) and [Parameter tuning](https://maartengr.github.io/BERTopic/getting_started/parameter%20tuning/parametertuning.html).
- Leland McInnes, John Healy and James Melville, [“UMAP: Uniform Manifold Approximation and Projection for Dimension Reduction”](https://arxiv.org/abs/1802.03426), 2018.
- hdbscan documentation, [How HDBSCAN works](https://hdbscan.readthedocs.io/en/latest/how_hdbscan_works.html).
- Hugging Face, [`sentence-transformers/all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2).
