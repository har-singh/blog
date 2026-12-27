---
layout: post
title: "Recording when a used-car advert disappears"
date: 2024-08-27 12:00
comments: true
categories: [blog]
---

When an advert drops out of a classifieds site, the only facts available are when it was last seen and when it was first found to be unavailable. The removal date lies somewhere between the two, and nothing in either observation says the car was sold. Reading the removal check in my used-car data project showed it recorded neither fact cleanly: it overwrote the last sighting, and it treated any error from the site as a removal.

## The project

The project collects adverts from a used-car classifieds site into MongoDB, to see how long cars of a given make and age stay on sale. It runs in three steps:

1. **Listings** saves each advert found in search results, keyed by advert ID.
2. **Adverts** fetches the detail for each new listing from the site's GraphQL endpoint.
3. **Purge** revisits every listing not yet marked removed and not checked in the past seven days. If the detail request comes back with an `errors` field, the advert is copied to an archive collection and the listing is marked removed; otherwise the listing is marked as still active.

The third step went in on the day of this post, and it is the one that determines any "days on sale" figure.

## What can actually be known

Suppose a weekly check sees an advert on Monday 12 August and finds it unavailable on Monday 19 August:

| Observation | What it establishes |
|---|---|
| 12 August, detail returned | The advert existed |
| 19 August, detail not returned | The advert did not exist, or the request failed |

Statisticians call this kind of event **interval-censored**: it is known to have happened within an interval, not at a point. The advert was removed after 12 August and, if the second check was reliable, by 19 August. With a weekly check, the interval can be up to seven days wide. Removal itself has several possible causes: a sale, the seller withdrawing the car, or the car being re-listed under a new advert.

## What the check recorded

The purge step writes its result over the listing's `purge` field. After a successful check, the listing holds the time of that check:

```json
{
  "advertId": "A1001",
  "purge": { "checktime": "2024-08-12T09:00:00", "removed": false }
}
```

A week later, the check fails and the whole field is replaced:

```json
{
  "advertId": "A1001",
  "purge": { "datetime": "2024-08-19T09:00:00", "removed": true }
}
```

The second document keeps the end of the interval but has lost its start: `checktime` is gone. Any duration calculated from it measures up to the first unavailable check, which overstates time on sale by up to a week.

## Two kinds of failure

The check branches on the response:

- An HTTP status other than 200 returns nothing, and the listing is marked **still active**.
- An HTTP 200 response whose body contains `errors` marks the listing **removed** and archives the advert.

A GraphQL server normally reports failures in an `errors` array inside a successful HTTP response, and the array covers anything that stopped a field resolving: a missing advert, but also a validation error, a changed schema or a server fault. So a temporary problem on the site, or a change to its query schema, could archive every advert checked that day: a particularly good day for car sales that never happened. In the other direction, an outage that returns HTTP 5xx keeps gone adverts looking alive.

## What to record instead

Keep each observation, not a single verdict:

```json
{
  "advertId": "A1001",
  "lastSeen": "2024-08-12T09:00:00",
  "firstUnavailable": "2024-08-19T09:00:00",
  "lastCheck": {
    "at": "2024-08-19T09:00:00",
    "outcome": "not_found",
    "httpStatus": 200
  }
}
```

`outcome` takes one of three values: `present`, `not_found`, or `error`. Only `present` updates `lastSeen`. Only `not_found` sets `firstUnavailable`, and only when the error matches the site's not-found response, confirmed by checking an advert known to have been removed. Everything else is `error` and is retried at the next check, leaving the listing's state unchanged.

The project's archive already keeps the raw response for adverts that failed on their first fetch. Doing the same for purge checks would let a reclassification run later, once the not-found response is known.

For a chart of time on sale, the two defensible dates are **last seen** and **first confirmed unavailable**. The interval between them is part of the result, and "sold" is a label the data cannot support.

## References

- GraphQL Foundation, [GraphQL specification: Response format and errors](https://spec.graphql.org/October2021/#sec-Response-Format)
- MongoDB, [`$set` update operator](https://www.mongodb.com/docs/manual/reference/operator/update/set/)
- Wikipedia, [Censoring (statistics)](https://en.wikipedia.org/wiki/Censoring_%28statistics%29)
