---
layout: post
title: "Checking a classifier's accuracy against the majority-class baseline"
date: 2026-11-23 16:00
comments: true
categories: [blog]
---

A classifier labelling my prompts scored 66% accuracy. Always predicting the most common label would have scored 76%. When one class dominates, accuracy means little until it is compared with this *majority-class baseline*, and **macro F1** shows what accuracy hides. scikit-learn's `DummyClassifier` makes the comparison a few lines of code.

## What was being classified

A small personal knowledge management project turns about 7,300 of my prompts to language models into notes: what was decided, what was learnt and what kept being asked for. One early step labels each prompt by **what it does**: ask for something, assert a fact, commit to an action or voice a reaction. Philosophers of language call these *speech acts*, and John Searle's 1976 taxonomy sorts them into five families:

| Act | The speaker… | Example prompt |
|---|---|---|
| Directive | gets the hearer to act | "Rewrite this paragraph." |
| Assertive | vouches for a proposition | "The service only retries on 503." |
| Commissive | binds themself to a future action | "I'll review the tests tomorrow." |
| Expressive | conveys an attitude | "Thanks, that's much clearer." |
| Declaration | changes a state of affairs by saying so | "This plan is approved." |

Assertives and commissives hold the knowledge worth keeping; directives are mostly scaffolding.

## A 66% that meant little

Two hundred prompts received labels drafted by a language model from the definitions above; the model flagged 46 as uncertain. The prompts already had embeddings, numeric vectors produced for topic clustering, and these became the features. A logistic regression with `class_weight="balanced"`, scored by stratified five-fold cross-validation, reached **66% accuracy**.

The label counts explain why that is not good:

| Label | Examples |
|---|---:|
| Directive | 152 |
| Assertive | 43 |
| Expressive | 3 |
| Commissive | 2 |
| Declaration | 0 |

Prompts to an assistant are mostly requests. A "classifier" that ignores the text and always answers *directive* scores 152 / 200 = **76%**, ten points above the trained model.

Accuracy counts every correct answer the same, so the dominant class swamps the score. Macro F1 computes F1, the balance of precision and recall, separately for each class and takes an unweighted mean, so a rare class counts as much as a common one:

| Class | F1 |
|---|---:|
| Directive | 0.78 |
| Assertive | 0.33 |
| Expressive | 0.00 |
| Commissive | 0.00 |
| **Macro F1** (four classes) | **0.28** |

The model recognised requests and little else, and it missed the classes that mattered most.

## Three further problems

- **Five folds, two examples.** Stratification tries to give every fold its share of each class. With two commissives and five folds, at least three folds have none to test. scikit-learn warns about this, and in a notebook the warning scrolls past easily.
- **Unchecked labels.** No human had checked the labels, and 46 were flagged as uncertain. A high score would only have shown that two models agree, not that either is right. Model-drafted labels that nobody has verified are sometimes called *silver* labels, in contrast to a checked *gold standard*.
- **One act per prompt is a fiction.** "The tests fail on Windows; can you check the path handling?" is an assertive **and** a directive. A single-label scheme forces a choice, the directive usually wins, and the assertion, the knowledge worth keeping, is lost.

## Scoring the baseline first

Before trusting a model, score a baseline that cannot read the input:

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

The run is recorded with its scores and limits, and its predictions are not used. The next step is *multi-label* classification, with a set of acts for each prompt, enough commissive and expressive examples to evaluate, and a human pass over the flagged labels.

## References

- Searle, J. R. (1976). [A classification of illocutionary acts](https://doi.org/10.1017/S0047404500006837). *Language in Society*, 5(1), 1–23.
- scikit-learn, [`DummyClassifier`](https://scikit-learn.org/stable/modules/generated/sklearn.dummy.DummyClassifier.html)
- scikit-learn, [`StratifiedKFold`](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html)
- scikit-learn, [Precision, recall and F-measures](https://scikit-learn.org/stable/modules/model_evaluation.html#precision-recall-f-measure-metrics)
