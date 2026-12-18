---
layout: post
title: My web app opens offline. Where's the data?
date: 2025-11-29 12:00
author: har-singh
comments: true
categories: [blog]
---

For an expenses app, opening the home screen without a connection is only useful if I can see the expenses.

While working on a progressive web app (PWA), I found it helpful to separate three very different promises:

| Offline behaviour | What has to be available |
|---|---|
| Open the app | HTML, JavaScript, CSS and icons |
| Read the last list | A local copy of the records |
| Add an expense | A durable local write and a way to upload it later |

I was working on the second one. A cached list can appear immediately while the app asks for fresh data. If the request fails, the old list is still useful, provided I know it's old.

## A small test

Open the list online, make a note of the last item, close the app and disconnect. Now open it again. Trying this with the original tab still open can give a misleading result: the records might just be in memory.

I'd also try a browser with no previous visit. An empty cache and a successful response containing no expenses deserve different messages.
