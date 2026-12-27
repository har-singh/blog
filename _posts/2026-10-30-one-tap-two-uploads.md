---
layout: post
title: "Counting an offline tap once with an idempotency key"
date: 2026-10-30 12:00
comments: true
categories: [blog]
---

A teacher taps **+** to give a student a point. The phone saves the tap and uploads it when it can. If the server applies the point but the response never reaches the phone, the phone cannot tell a lost request from a lost reply, and its retry adds a second point. Giving each tap an ID on the device, and having the server apply each ID once, makes the retry harmless.

## The app and its weak signal

The app is a small attendance and points register for a classroom, used on phones where the signal comes and goes. It is **offline-first**: pages read and write only the browser's IndexedDB database, and a sync layer moves data between IndexedDB and the server, a Cloudflare Worker in front of MongoDB Atlas. A tap is saved locally at once and shown at once; the upload happens when the network allows.

Points only go up. There is no minus button: the app stays positive, and a phone has no room for a correction control. A teacher may tap the same student several times in a row, and each deliberate tap must count.

## Why a retry can double-count

Attendance was already safe to retry. A mark says "this student was present on this date"; sending it twice leaves the same state. A point is different: it is an **increment**. Sending "add one" twice adds two.

The dangerous case is not the phone being fully offline. Then the upload fails before reaching the server, the tap stays queued, and a later attempt sends it once. The dangerous case is a partial failure: the request arrives, the server adds the point, and the connection drops before the response returns. The browser's `fetch` rejects with the same network error in both cases, so the phone keeps the tap and sends it again.

The fix is to make the upload **idempotent**: repeating the same operation has the same effect as doing it once. That requires something that distinguishes "the same tap, again" from "another tap".

## An ID per tap

When the teacher taps, the browser stores the tap in IndexedDB with an ID generated on the device:

```js
await transact("points", "readwrite", store =>
  store.put({ id: crypto.randomUUID(), studentId, at: Date.now() })
);
```

The upload loop sends the oldest queued tap and deletes it from the queue only after the server accepts it. A network error leaves the tap queued for the next attempt, with the **same ID**. A `400` or `404` can never succeed on retry, so that tap is dropped and the error shown, rather than blocking the queue for ever.

The server records which IDs it has applied on the student's own document and adds the point in the same update:

```js
const applied = await students.updateOne(
  { _id: studentId, point_ids: { $ne: pointId } },
  { $inc: { points: 1 }, $push: { point_ids: pointId } }
);
// A repeated ID matches nothing; only a missing student is an error.
```

The filter matches only if this ID is not yet in `point_ids`. When it matches, the counter and the list change together. When the ID is already there, nothing matches and nothing changes, and the server still answers success, because from the phone's point of view the tap has been delivered.

| Event | ID sent | Points added on the server |
|---|---|---:|
| First tap | `3f2b…` | 1 |
| Retry after a lost response | `3f2b…` | 0 |
| Second deliberate tap | `9c41…` | 1 |

## Check and update in one operation

The check and the increment must be one operation. A version that first reads the student, checks whether the ID is in the list, then writes the new total, leaves a gap: two copies of the same upload can both pass the check before either writes. A MongoDB update on a single document is atomic, so with the ID test in the filter and the increment in the update, at most one copy can match.

## What a short cooldown does not solve

The **+** button is disabled for 500 ms after each tap. That stops an accidental double tap, and the teacher can still award more points straight afterwards. It cannot stop the duplicate described above: that duplicate comes from the network after one genuine tap, not from a second tap. The cooldown deals with the person; the ID deals with the network.

## Limits

- The list of applied IDs grows by one entry per point and is never trimmed, because totals are lifetime. At classroom scale that is small, but the list would need pruning on a busier system.
- Until a tap is uploaded, only that phone knows about it. The page shows the last synced total plus the phone's queued taps; other devices see the point after the upload.
- Taps still queued when the teacher logs out are cleared with the rest of the unsynced data, so they are never uploaded.

The lost-response case is the one worth testing deliberately: let the server apply a point, cut the connection before the response arrives, reconnect, and confirm the total rises by one.

## References

- MDN, [Using IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB)
- MDN, [`Crypto.randomUUID()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/randomUUID)
- MDN, [`fetch()`: exceptions](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch#exceptions)
- MongoDB, [Atomicity and Transactions](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/)
- MongoDB, [`$ne`](https://www.mongodb.com/docs/manual/reference/operator/query/ne/), [`$inc`](https://www.mongodb.com/docs/manual/reference/operator/update/inc/) and [`$push`](https://www.mongodb.com/docs/manual/reference/operator/update/push/)
- IETF, [RFC 9110: HTTP Semantics, §9.2.2 Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110.html#name-idempotent-methods)
- IETF HTTPAPI Working Group, [The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) (Internet-Draft)
