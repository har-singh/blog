---
layout: post
title: "Azure cost triage: compare Mondays with Mondays, and with Sunday"
date: 2026-09-11 12:00
comments: true
categories: [azure]
---

A development environment that shuts down at weekends costs more on Monday than on Sunday, every week. A daily cost report that compares each day only with the day before flags that rise every Monday, while a slow, persistent increase barely registers. Comparing each day with the **median of the same weekday over the previous eight weeks** removes the weekly cycle; keeping the previous-day comparison alongside it separates a new spike from spend that has stayed high.

## The report

Azure Cost Management's built-in anomaly alerts were already enabled on our subscriptions. I wanted a daily report at resource-group level, with our own thresholds and a recommended action for each finding, so I worked on a scheduled GitHub Actions pipeline. It queries the Cost Management Query API for each subscription's daily `ActualCost` by resource group, classifies each resource group as Critical, Warning or Informational, and emails Warning and Critical findings with the services that contributed most to each change.

The goal had two halves: catch costs creeping up over time, and catch sudden spikes so someone can decide whether they were expected. A single comparison cannot do both.

## Two comparisons, two questions

Three resource groups on the same Monday, with illustrative figures:

| Resource group | Sunday | Monday | Typical Monday | Change from Sunday | Change from typical Monday |
|---|---:|---:|---:|---:|---:|
| Weekday dev workload | £10 | £80 | £79 | +£70 (+700%) | +£1 |
| Analytics cluster | £120 | £121 | £60 | +£1 | +£61 (+102%) |
| Data ingest | £20 | £107 | £21 | +£87 | +£86 (+410%) |

**Against the previous day**, the dev workload looks the most alarming and the analytics cluster looks flat. Both readings are wrong: the dev workload is doing what it does every Monday, and the analytics cluster has cost double its usual amount since at least Sunday.

**Against the same weekday**, the weekly cycle disappears. Mondays are compared with Mondays, so the dev workload is unremarkable and the analytics cluster stands out.

The data-ingest group is high on both counts: a new spike, well above its normal Monday. Only that combination justifies "investigate now". The rules that came out of this:

- **Critical:** at least £50 above the same-weekday baseline *and* at least £50 above the previous day.
- **Warning:** at least £50 above the baseline without a new spike, or smaller increases that pass both a percentage threshold (25% or 50%) and a £20 floor.
- **Informational:** everything else, including all decreases. Recorded in the JSON artefact, left out of the email.

The analytics cluster is a Warning: its cost is real, but it did not start today. Requiring both comparisons for Critical was the fix for the weekly-cycle false positive.

## Why the median of eight

The baseline is the median of the preceding eight occurrences of the same weekday. With eight earlier Mondays for the data-ingest group:

```text
£95  £46  £20  £22  £19  £19  £19  £70
sorted: 19 19 19 20 | 22 46 70 95
median = (20 + 22) / 2 = £21.00      mean = £38.75
```

Two expensive Mondays nearly double the mean, which would make the next real spike look smaller. The median ignores them.

Two refinements followed:

- **A missing day is not a zero.** If the data has no row for a Monday, that Monday is left out of the baseline, not counted as £0. Counting it as zero dragged the median down for intermittent workloads, inflated percentage changes and, at worst, labelled an established resource group as new.
- **Too few samples, no percentage rule.** With fewer than four spending Mondays, the percentage rules are skipped and only the currency thresholds apply.

A brand-new resource group has no baseline at all, so any spend is an infinite percentage increase. It is judged on its amount alone.

## Show the amount

A percentage without its base misleads. A finding of "+410%" next to a change of £86 prompts the question: how can £86 be 410%? Because the baseline was £21; the percentage is relative to the typical day, not to today's cost. The email therefore shows the analysis-day cost, the previous day's cost, the eight-week baseline and the change in pounds next to the percentage, so a reader can see the base without doing the algebra.

## Analyse yesterday, not today

Billing data arrives after the usage. Microsoft documents that for Enterprise Agreement and Microsoft Customer Agreement subscriptions, cost data is "typically available in Cost Management within 8-24 hours". A run at 10:00 UTC that analysed the current day compared a partly posted day with eight complete ones. The report now analyses the previous UTC day by default. Even that day's figures can still change as late charges post.

## References

- Microsoft, [Cost Management Query API: usage](https://learn.microsoft.com/en-us/rest/api/cost-management/query/usage)
- Microsoft, [Understand Cost Management data: data updates and retention](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/understand-cost-mgt-data)
- Microsoft, [Identify anomalies and unexpected changes in cost](https://learn.microsoft.com/en-us/azure/cost-management-billing/understand/analyze-unexpected-charges)
- Python, [`statistics.median`](https://docs.python.org/3/library/statistics.html#statistics.median)
