---
layout: post
title: "Keeping the quoted price and its currency in portfolio snapshots"
date: 2026-08-14 12:00
comments: true
categories: [blog]
---

The price per unit in my portfolio dashboard's snapshots was not the price the broker quoted. It was the position's value in pounds divided by the quantity, stored under the same name as the broker's price and without a currency. For a US share, that figure mixes the share's price with the exchange rate, and once stored it cannot be separated again. The snapshots now also keep the broker's response as received, and a shared collection records each instrument's quoted price, its currency and a sterling equivalent, per day.

## Where the price came from

The dashboard is a small web app over snapshots of several brokerage accounts. A command-line tool calls the broker's positions endpoint for each account, aggregates the positions into holdings, and writes at most one snapshot document per account per day. The analysis pages read the holdings' `currentPrice`.

Asking where that price comes from turned up several candidates: the price in the broker's positions response, a value calculated from the position, a fallback calculation in the web app for older snapshots, and the converted value in the account's currency. Reading the snapshot code settled it: the stored price was calculated, not copied.

## A worked example

A position as the broker returns it (synthetic values):

```json
{
  "instrument": { "ticker": "EXMPL_US_EQ", "isin": "US0000000000", "currency": "USD" },
  "quantity": 10,
  "currentPrice": 12.00,
  "averagePricePaid": 11.00,
  "walletImpact": { "currency": "GBP", "totalCost": 84.20, "currentValue": 94.80 }
}
```

Two fields look like prices, and they answer different questions:

- `currentPrice` is the market price of one unit, in the **instrument's currency**: $12.00.
- `walletImpact.currentValue` is the whole position's value in the **account's currency**: £94.80. It is derived from the market price, the quantity and a currency conversion; it is not itself a market price.

The snapshot step divided the second by the quantity and stored the result as the holding's price:

```json
{ "ticker": "EXMPL_US_EQ", "ownedQuantity": 10, "currentPrice": 9.48 }
```

£9.48 is a reasonable figure for sterling totals. As a price, it has lost two facts: that the quote was $12.00, and that it was in dollars. A week in which the share is flat and the dollar weakens shows up as a fall in "price". For an instrument quoted in pounds the two figures agree, which is why the problem did not show on every row.

The response contains no exchange rate. An implied one can be worked out, here 94.80 / (10 × 12.00) = 0.79 pounds per dollar, but it may include the broker's spread and the timing of its valuation, and it is only available on dates when the position was held.

## What the snapshots keep now

Existing calculations stay as they are, so current views do not change. Two additions record the source data next to them.

**The raw response in each snapshot.** Each snapshot document gains a `positions` field holding the positions response exactly as received. When two views disagree, the original numbers are there to check against.

**A shared price history.** A collection, `instrument_prices`, holds one document per instrument (a form of what MongoDB calls the bucket pattern), keyed by ISIN (the international securities identification number), with the instrument's metadata, including its currency, and one history entry per day:

```json
{
  "_id": "US0000000000",
  "instrument": { "ticker": "EXMPL_US_EQ", "currency": "USD" },
  "history": [
    { "date": "2026-08-14", "price": 12.00, "priceInGbp": 9.48,
      "timestamp": "2026-08-14T07:45:00Z" }
  ]
}
```

`price` is the broker's `currentPrice`, unchanged. `priceInGbp` is `walletImpact.currentValue / quantity`, recorded only when the account currency is pounds and the quantity is positive, and named for what it is. Every account that holds the instrument writes to the same document, so the web app can read one price series instead of aggregating several accounts' snapshots.

Three design choices kept it simple. The history is keyed by date, matching the snapshots: a second run on the same day removes that date's entry and writes a new one, so there is at most one price per instrument per day. All accounts share it, since a quoted price does not depend on which account observed it. And there is a single document per instrument rather than one per year: at one entry of under 100 bytes per day, MongoDB's 16 MB document limit would take centuries to reach.

## Limits

Snapshots taken before this change hold only the calculated sterling figure, so their quoted prices and currencies cannot be recovered. `priceInGbp` inherits the broker's conversion, whatever rate and timing that used. And the holdings' `currentPrice` field still holds the calculated value, so any period return computed from it still mixes price and currency movements until the views move to the new history.

In a report, the date and currency belong next to every price. They are cheap to store at the time and hard to reconstruct from a chart months later.

## References

- Wikipedia, [ISO 4217 currency codes](https://en.wikipedia.org/wiki/ISO_4217)
- Wikipedia, [International Securities Identification Number (ISO 6166)](https://en.wikipedia.org/wiki/International_Securities_Identification_Number)
- MongoDB, [`$push`](https://www.mongodb.com/docs/manual/reference/operator/update/push/) and [`$pull`](https://www.mongodb.com/docs/manual/reference/operator/update/pull/) update operators
- MongoDB, [Group data with the bucket pattern](https://www.mongodb.com/docs/manual/data-modeling/design-patterns/group-data/bucket-pattern/)
- MongoDB, [BSON document size limit](https://www.mongodb.com/docs/manual/reference/limits/#mongodb-limit-BSON-Document-Size)
