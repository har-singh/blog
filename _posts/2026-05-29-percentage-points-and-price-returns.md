---
layout: post
title: Why my four-week price change was wrong after a repurchase
date: 2026-05-29 14:00
author: har-singh
comments: true
categories: [blog]
---

I was comparing two snapshots in a dashboard. To show how an instrument had performed over four weeks, the calculation subtracted the earlier gain percentage from the latest one.

The problem became obvious when I tried a sale and repurchase with simple numbers.

| | Four weeks ago | Today |
|---|---:|---:|
| Purchase price per unit | £50 | £100 |
| Market price per unit | £100 | £105 |
| Gain on current holding | 100% | 5% |

The gain has fallen by 95 percentage points. The market price has **risen by 5%**.

Both calculations are correct. Only one answers the question I wanted on the dashboard.

```python
start_price = 100
end_price = 105
price_return = (end_price - start_price) / start_price * 100
print(f"{price_return:.1f}%")  # 5.0%
```

The repurchase changed the cost basis. I therefore switched the period comparison to the price per unit at each snapshot.

This still isn't the return earned by the account. It doesn't account for the timing of trades, distributions or fees. The useful change was to give the column one question to answer and label it accordingly.
