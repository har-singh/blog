---
layout: post
title: "A classifier scored 66%. A blind guess scored 76%"
date: 2026-11-23 16:00
author: har-singh
comments: true
categories: [blog]
---

Thinking done in chat with a language model is easy to do and hard to find again. Problems are explained, answers are challenged and decisions are made, and then all of it is scattered across thousands of prompts. A small personal knowledge management project sets out to recover that thinking as notes: what was decided, what was learnt and what kept being asked for. Its corpus is about 7,300 of my own prompts.

One early step labels each prompt by **what it does**. Is it asking for something, asserting a fact, committing to an action or voicing a reaction? Philosophers of language call these *speech acts*, and John Searle's 1976 taxonomy sorts them into five families:

| Act | The speaker… | Example prompt |
|---|---|---|
| Directive | gets the hearer to act | "Rewrite this paragraph." |
| Assertive | vouches for a proposition | "The service only retries on 503." |
| Commissive | binds themself to a future action | "I'll review the tests tomorrow." |
| Expressive | conveys an attitude | "Thanks, that's much clearer." |
| Declaration | changes a state of affairs by saying so | "This plan is approved." |

The labels matter because assertives and commissives hold the knowledge worth keeping. Directives are mostly scaffolding.

## A respectable-looking 66%

Two hundred prompts received labels drafted by a language model from the definitions above. The model flagged 46 of them as uncertain. The prompts already had embeddings, numeric vectors produced for topic clustering, so those vectors became the features. A logistic regression with `class_weight="balanced"`, scored by stratified five-fold cross-validation, reached **66% accuracy**.

The label counts tell a different story:

| Label | Examples |
|---|---:|
| Directive | 152 |
| Assertive | 43 |
| Expressive | 3 |
| Commissive | 2 |
| Declaration | 0 |

Prompts to an assistant are overwhelmingly requests. A "classifier" that ignores the text and always answers *directive* scores 152 / 200 = **76%**. This is the *majority-class baseline*, and the trained model fell ten points below it.

Accuracy flatters such a model because every correct answer counts the same, so the dominant class swamps the score. **Macro F1** corrects for this. It computes F1, the balance of precision and recall, separately for each class and then takes an unweighted mean, so a rare class carries as much weight as a common one:

| Class | F1 |
|---|---:|
| Directive | 0.78 |
| Assertive | 0.33 |
| Expressive | 0.00 |
| Commissive | 0.00 |
| **Macro F1** (four classes) | **0.28** |

The model could recognise a request and little else, and the classes that mattered most were the ones it missed.

## Three further cracks

- **Five folds, two examples.** Stratification tries to give every fold its share of each class. With two commissives and five folds, at least three folds have none to test. scikit-learn emits a warning about this, and in a notebook it scrolls past easily.
- **Circular labels.** No human had checked the labels, and 46 were flagged as uncertain. A high score would only have shown agreement between two models. It would not have shown that either one was right. Labels drafted by a model and never verified are sometimes called *silver* labels, in contrast to a checked *gold standard*.
- **One act per prompt is a fiction.** "The tests fail on Windows; can you check the path handling?" is an assertive **and** a directive. A single-label scheme forces a choice, and the directive usually wins. The assertion, the knowledge worth keeping, is lost.

## The check that comes first

Before any real model, score a baseline that cannot read. scikit-learn ships one:

```python
from sklearn.dummy import DummyClassifier
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for scoring in ("accuracy", "f1_macro"):
    base = cross_val_score(DummyClassifier(strategy="most_frequent"), X, y, cv=cv, scoring=scoring)
    model = cross_val_score(clf, X, y, cv=cv, scoring=scoring)
    print(f"{scoring}: baseline {base.mean():.2f}, model {model.mean():.2f}")
```

If the model does not clearly beat the baseline on macro F1, its score carries no information yet.

The run is recorded with its scores and limits, and its predictions are not relied on. The way forward is *multi-label* classification, with a set of acts for each prompt, plus enough commissive and expressive examples to evaluate and a human pass over the flagged labels. The habits apply to any imbalanced problem. Count the labels before reading a score. Beat the trivial baseline before believing the model. Remember that a model trained on another model's unchecked guesses can only learn to agree with them.

## References

- Searle, J. R. (1976). [A classification of illocutionary acts](https://doi.org/10.1017/S0047404500006837). *Language in Society*, 5(1), 1–23.
- scikit-learn, [`DummyClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.dummy.DummyClassifier.html)
- scikit-learn, [`StratifiedKFold`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html)
- scikit-learn, [Precision, recall and F-measures](https://scikit-learn.org/stable/modules/model_evaluation.html#precision-recall-f-measure-metrics)
