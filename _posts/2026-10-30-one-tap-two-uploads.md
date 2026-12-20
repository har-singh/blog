---
layout: post
title: One tap, two uploads, one point
date: 2026-10-30 12:00
author: har-singh
comments: true
categories: [blog]
---

I wanted a teacher to be able to tap a button, award a point and carry on, even when the internet connection was unreliable.

The awkward case isn't when the phone is completely offline. It's when the server has saved the point but the phone never receives the acknowledgement.

Should the app try again?

## Give the tap an identity

The browser saves the tap in IndexedDB with an ID generated on the device. If the upload needs another attempt, it sends the **same ID**.

| Event | ID | Points added on the server |
|---|---|---:|
| First tap | A | 1 |
| Retry after a lost response | A | 0 |
| Second deliberate tap | B | 1 |

The server needs to record the ID and apply the increment together. Checking a list and updating the total in two independent operations would leave a gap for simultaneous retries.

This is idempotency: repeating the same operation has the same effect as doing it once.

Disabling the button briefly solves a different problem. It can stop an accidental double tap. It can't tell the server that two uploads came from one tap.
