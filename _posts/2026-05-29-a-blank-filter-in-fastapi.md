---
layout: post
title: "FastAPI: an optional integer and an empty form field"
date: 2026-05-29 10:00
author: har-singh
comments: true
categories: [blog]
---

The exercise library loaded when I opened the page directly. Submitting the filter form with no year group selected was a different matter.

These URLs look equivalent to someone who hasn't selected a year:

```text
/library
/library?yearGroup=
```

In the first request the parameter is missing. In the second it's present and its value is an empty string. An optional integer accepts a missing value, but an empty string isn't an integer.

## Where to make the distinction

I changed the page and the API to handle the form value before building the database query. Another way to approach it is to omit the empty field when submitting the form.

The cases I'd put next to each other are:

| Input | Intended result |
|---|---|
| Missing | All year groups |
| Empty | All year groups |
| `7` | Only year 7 |
| `seven` | Explain that a number is required |

That last case is worth a separate decision. My first fix treated non-numeric input like a blank. It solved the form problem, but a malformed filter could now show more results than the caller expected.
