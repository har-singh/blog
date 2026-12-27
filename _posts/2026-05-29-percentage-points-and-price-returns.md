---
layout: post
title: "Four-week performance after a repurchase: price return, not a change in gain"
date: 2026-05-29 14:00
comments: true
categories: [blog]
---

A dashboard column meant to show how each holding had performed over four weeks subtracted the earlier gain percentage from the latest one. After a sale and repurchase inside the window, for one holding that difference was −126 percentage points while its price had fallen by about 6%. A gain percentage is measured against what was paid, and the repurchase changed what was paid. Measuring the change in price per unit between the two snapshots gave the figure the column was meant to show.

## The report

A small portfolio tool of mine takes a snapshot of each account's holdings and stores, for each instrument, the quantity, the price per unit, the current value, the invested cost and the unrealised profit or loss. A multi-period report compares the latest snapshot with ones about four and twelve weeks earlier. Its four-week column was labelled "4W Return Chg pp" and computed:

```python
curr_ret = curr_pl / curr_cost * 100
ref_ret = ref_pl / ref_cost * 100
ret_chg_pp = curr_ret - ref_ret
```

The report also feeds a model-generated weekly summary. The model flagged six holdings whose four-week figures ran from about −34 to −126 percentage points as calculation artefacts, and noted that each had been sold and bought back during the window.

## Two denominators

A **percentage point** (pp) is the arithmetic difference between two percentages: a rate that goes from 10% to 15% has risen by 5 percentage points, or by 50 per cent. Subtracting two percentages is meaningful only when they share a denominator. Here each gain percentage has the holding's **cost basis**, the amount paid for the units currently held, as its denominator, and a repurchase replaces it.

With illustrative numbers:

| | Four weeks ago | Today |
|---|---:|---:|
| Price paid per unit | £50 | £100 |
| Market price per unit | £100 | £105 |
| Gain on current holding | 100% | 5% |

The units bought at £50 were sold at £100 and replaced at £100. The gain on the current holding has fallen by 95 percentage points; the market price has risen by 5%. Both numbers are correct. Only the second describes how the instrument performed over the four weeks. The first mostly describes the trade: the earlier gain was realised by the sale and no longer appears in the unrealised figure.

```python
ref_price, curr_price = 100, 105
ref_gain, curr_gain = (100 - 50) / 50 * 100, (105 - 100) / 100 * 100

print(f"{curr_gain - ref_gain:.0f} pp")                       # -95 pp
print(f"{(curr_price - ref_price) / ref_price * 100:.1f}%")   # 5.0%
```

## The change

The column now uses the **price return** over the period, from the price per unit already stored in each snapshot:

```python
curr_price = curr.get("currentPrice", 0)
ref_price = ref.get("currentPrice", 0)
if ref_price and ref_price > 0:
    ret_chg_pp = (curr_price - ref_price) / ref_price * 100
else:
    ret_chg_pp = None
```

The price does not depend on how much was paid, so a sale, a repurchase or a top-up inside the window leaves it unchanged. For a holding that was simply held, it measures the same market movement the old column was meant to show. A missing earlier price yields an empty cell rather than a misleading number.

Run against the live snapshots, the six flagged holdings showed four-week price returns between about −6% and +45%.

The label had to follow the calculation. In the model-facing summary the header changed from "Ret pp" to "Price Ret %", with a note that period returns are price-based. The report file kept its old column name for now, so a reader of the file still has to know that "pp" there means a percentage.

## What it does not measure

A price return is not the return the account earned. It ignores when units were bought or sold, distributions, fees and new money paid in. An account that bought most of its units the day before a fall shows the same price return as one that held throughout. Answering that question needs a time-weighted or money-weighted return built from cash flows, which the snapshots alone do not provide.

## References

- Wikipedia, [Percentage point](https://en.wikipedia.org/wiki/Percentage_point)
- Investopedia, [Cost basis](https://www.investopedia.com/terms/c/costbasis.asp)
- Investopedia, [Holding period return](https://www.investopedia.com/terms/h/holdingperiodreturn-yield.asp)
- Investopedia, [Time-weighted rate of return](https://www.investopedia.com/terms/t/time-weightedror.asp)
