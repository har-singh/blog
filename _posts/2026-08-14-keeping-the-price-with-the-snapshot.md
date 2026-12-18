---
layout: post
title: Which price did my dashboard use last Thursday?
date: 2026-08-14 12:00
author: har-singh
comments: true
categories: [blog]
---

I asked a fairly basic question about a portfolio dashboard I'd been working on: where does the price on this page come from?

There were several plausible answers. A price returned with the account position, a value calculated from the position, a separate price history and a price converted into the account currency.

## A small example

Suppose a snapshot contains ten units worth $12 each and the account shows a position value of £94.80.

Dividing £94.80 by ten gives £9.48. That's useful, but replacing the original $12 with £9.48 loses both the quoted price and the currency in which it was quoted.

I added storage for the original position data and instrument prices, followed by prices in pounds. Now there's evidence to go back to when two views disagree.

One other distinction helps: *what was the holding worth on Thursday?* and *what would Thursday's holding be worth today?* use the same quantity but different price dates.

I'd put the date and currency next to the price in a report. They're considerably harder to reconstruct from a chart six months later.
