---
layout: post
title: My classifier scored 66%. One guess would have scored 76%
date: 2026-11-23 16:00
author: har-singh
comments: true
categories: [blog]
---

I do much of my thinking in chats with language models. I explain a problem, push back on answers and decide what to build. By late 2026 I had about 7,300 of my own prompts across many conversations, and almost none of that thinking could be found again. I started a small personal knowledge management project to turn those prompts into notes I could re-read: what I decided, what I learnt and what I kept asking for.

One step was to label each prompt by **what it does**. Am I asking for something, stating a fact, committing to something, or reacting? This is the old idea of *speech acts*. I used John Searle's five categories:

| Act | The speaker… | Example prompt |
|---|---|---|
| Directive | asks the hearer to do something | "Rewrite this paragraph." |
| Assertive | states something as true | "The service only retries on 503." |
| Commissive | commits to a future action | "I'll review the tests tomorrow." |
| Expressive | states an attitude | "Thanks, that's much clearer." |
| Declaration | changes a state by saying it | "This plan is approved." |

The labels would let me separate instructions from what I stated or decided. The statements and decisions are what I wanted to keep. This post covers the first classifier I trained, why its score was meaningless, and what I check now before believing a score.

## What I did

1. **Labels.** I picked 200 prompts. A language model drafted a label for each one from the definitions above, and flagged any it was unsure of: 46 of the 200.
2. **Features.** Each prompt was already embedded as a vector for topic discovery, so I reused those vectors.
3. **Model.** I trained a logistic regression with `class_weight="balanced"` and evaluated it with stratified five-fold cross-validation.

The result was **66% accuracy**. That sounded like a reasonable start.

## Why 66% meant nothing

Then I counted the labels:

| Label | Examples |
|---|---:|
| Directive | 152 |
| Assertive | 43 |
| Expressive | 3 |
| Commissive | 2 |
| Declaration | 0 |

Most prompts to a chat assistant are requests, so 152 of 200 are directives. A "classifier" that ignores the text and always answers *directive* scores 152 / 200 = **76%**. My model scored ten points **below** that guess.

Accuracy hid this because it counts every correct prediction equally. The common class therefore dominates the score. **Macro F1** fixes that by computing F1 separately for each class and then averaging them, so a rare class counts as much as a common one:

| Class | F1 |
|---|---:|
| Directive | 0.78 |
| Assertive | 0.33 |
| Expressive | 0.00 |
| Commissive | 0.00 |
| **Macro F1** (four classes) | **0.28** |

The model was fairly good at recognising requests and poor at everything else. The classes I most wanted, statements and commitments, were the ones it could not find.

Three more problems made the number even less meaningful:

- **Five folds, two examples.** Stratified *k*-fold puts a share of each class into every fold. With two commissives and five folds, at least three folds had none to test. scikit-learn warns about this; the warning is easy to miss in a notebook.
- **The labels were another model's guesses.** No person had checked them, and 46 had been flagged as unsure. A high score would only have shown that my classifier agreed with the labelling model. It would not have shown that either model was right.
- **One act per prompt is false.** "The tests fail on Windows; can you check the path handling?" is an assertive **and** a directive. Forcing one label meant the assertive part was usually lost to the directive.

## The check I now run first

Before any real model, I score a baseline that ignores the input. scikit-learn has one built in:

```python
from sklearn.dummy import DummyClassifier
from sklearn.model_selection import StratifiedKFold, cross_val_score

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
for scoring in ("accuracy", "f1_macro"):
    base = cross_val_score(DummyClassifier(strategy="most_frequent"), X, y, cv=cv, scoring=scoring)
    model = cross_val_score(clf, X, y, cv=cv, scoring=scoring)
    print(f"{scoring}: baseline {base.mean():.2f}, model {model.mean():.2f}")
```

If the model does not clearly beat the baseline on macro F1, the score tells you nothing yet.

## What came next

I recorded the run with its scores and its limits, and did not rely on the predictions. The next steps were to move to **multi-label** classification, where one prompt can have several acts. I would also need enough commissive and expressive examples to evaluate, and to review the flagged labels myself before training again.

## What I learnt

- Count the labels before looking at any score. The class balance tells you which score to trust.
- Always compare with the "always predict the commonest class" baseline. On imbalanced data, accuracy can make a useless model look good.
- A model trained on another model's unchecked labels can only learn to agree with that model. Review a sample before trusting either.

## References

- Searle, J. R. (1976). [A classification of illocutionary acts](https://doi.org/10.1017/S0047404500006837). *Language in Society*, 5(1), 1–23.
- scikit-learn, [`DummyClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.dummy.DummyClassifier.html)
- scikit-learn, [`StratifiedKFold`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html)
- scikit-learn, [Classification metrics: precision, recall and F-measures](https://scikit-learn.org/stable/modules/model_evaluation.html#precision-recall-f-measure-metrics)
