---
layout: post
title: A missing car advert doesn't mean the car was sold
date: 2024-08-27 12:00
author: har-singh
comments: true
categories: [blog]
---

While working on a small used-car data project, I wanted to know how long adverts stayed online. Finding new adverts was the easy part. Deciding when an advert had gone was less obvious.

Suppose I see an advert on Monday. On Thursday it isn't in my search results. On Saturday the detail page says it's no longer available.

What date should go in the database?

| Observation | What I know |
|---|---|
| Monday | The advert was visible |
| Thursday | My search didn't return it |
| Saturday | The advert was unavailable when checked |

Even if the advert disappeared permanently, I only know an interval. I don't know the sale date or whether a sale took place at all.

My project kept listings and advert details separately and had an archive for removed adverts. Looking back at the removal logic, I'd distinguish an explicit removal from an error fetching the details. Otherwise a temporary service problem could look like a particularly good day for car sales.

For a chart I'd use **last seen** and **first confirmed unavailable**. Those are observations I can defend.
