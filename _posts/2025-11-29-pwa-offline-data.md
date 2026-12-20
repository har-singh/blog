---
layout: post
title: My web app opens offline. Where's the data?
date: 2025-11-29 12:00
author: har-singh
comments: true
categories: [blog]
---

In 2025 I built a small personal expenses app. It is a React single-page app, built with Vite and installed on a phone as a progressive web app (PWA). The data lives in a Google Sheet, which the app reads and writes through the Google Sheets API after a Google sign-in. A spreadsheet needs no server or database of my own; the app only makes it quicker to view and add expenses from a phone.

The app already "worked offline": the PWA plug-in had added a service worker, and the home-screen icon opened even in flight mode. What it opened was a spinner, then a sign-in button. Without a network there was no list of expenses. Even with a network, every launch waited for Google sign-in before showing anything. This post explains what I changed and the distinction that made the change easy to reason about.

## Three different promises

"Works offline" can mean three things, and each needs something different:

| Offline promise | What must be stored on the device |
|---|---|
| The app **opens** | The app shell: HTML, JavaScript, CSS and icons |
| I can **read** the last data | A copy of the records |
| I can **add** a record | A durable queue of writes, and code that sends them later |

A service worker that precaches the build covers the first row only. My app had row 1 and needed row 2. Row 3, offline writes, is a sync problem with conflicts and retries. I decided not to support it and to say so in the interface.

## What I did

**1. Precache the shell and cache Google's scripts.** `vite-plugin-pwa` generates a Workbox service worker. I made it precache all built assets. I also added runtime caching for Google's API scripts, because the app cannot start without them:

```js
VitePWA({
  registerType: "autoUpdate",
  workbox: {
    globPatterns: ["**/*.{js,css,html,ico,png,svg,woff2}"],
    runtimeCaching: [
      { urlPattern: /^https:\/\/apis\.google\.com\/.*/i, handler: "CacheFirst",
        options: { cacheName: "google-apis", expiration: { maxAgeSeconds: 7 * 24 * 3600 } } },
    ],
  },
})
```

**2. Keep a copy of the last good response.** After every successful load from the sheet, the app saves the parsed data in `localStorage` with a timestamp:

```js
localStorage.setItem("expenses_cache", JSON.stringify({ timestamp: Date.now(), data }));
```

One person's expenses are small, so `localStorage` is enough. It is synchronous and limited to a few megabytes, so for larger data I would use IndexedDB.

**3. Show the cache first, then refresh.** On start-up, before Google sign-in, the app reads the cache and shows the list at once. When sign-in finishes, it fetches fresh data and replaces the list. If the fetch fails, the cached list stays on screen. This is the *stale-while-revalidate* pattern, applied in the app instead of the service worker. The service worker cannot do it here, because the data request needs an access token that exists only after sign-in.

**4. Say what the user is looking at.** A cached list that looks live is worse than no list. The app shows one of two banners:

- 📴 *You're offline – viewing cached data*, when `navigator.onLine` is false;
- 📋 *Viewing cached data – sign in to refresh*, when online but not yet signed in.

Adding or editing an expense while offline shows a short message instead of a form whose save would fail.

## How I tested it

Open the app online and note the newest expense. Then **close the app completely**, turn on flight mode and open it again. If you test in a tab that is still open, the data may simply still be in memory, so the test can pass when the feature does not work. Also try a fresh browser profile with no previous visit. The app should show "no cached data yet", not an empty list that looks like "no expenses".

## What came next

A month later I merged this app with two similar ones, for fuel and document renewals, into a single home PWA. The approach carried over: use the cache first, and sign in only when saving. That *lazy authentication* became the rule for the whole hub: browsing never waits for sign-in.

## What I learnt

- "Offline support" is three features. Name the row you are building, and say in the interface which rows you are not supporting.
- A service worker caches **requests**. When the data request needs an access token, caching the **data** in the app is simpler.
- Old data is useful only if it is labelled as old.

## References

- MDN, [Offline and background operation for PWAs](https://developer.mozilla.org/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation)
- web.dev, [Stale-while-revalidate](https://web.dev/articles/stale-while-revalidate)
- Vite PWA, [Workbox `generateSW` and runtime caching](https://vite-pwa-org.netlify.app/workbox/generate-sw)
- Chrome for Developers, [Workbox caching strategies](https://developer.chrome.com/docs/workbox/caching-strategies-overview)
- MDN, [Storage quotas and eviction criteria](https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
