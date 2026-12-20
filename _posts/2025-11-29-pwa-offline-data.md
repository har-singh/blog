---
layout: post
title: The app opens offline. Where's the data?
date: 2025-11-29 12:00
author: har-singh
comments: true
categories: [blog]
---

A small expenses app I built shows the trap well. It is a React single-page app built with Vite and installed on a phone as a progressive web app (PWA), an ordinary website that the phone treats like an installed app. The data lives in a Google Sheet, read and written through the Sheets API after a Google sign-in. A spreadsheet needs no server or database to run, and the app simply makes it quicker to check and add expenses from a phone.

The PWA plug-in had already generated a service worker, so the home-screen icon opened even in flight mode. What it opened was a spinner, then a sign-in button, and no expenses. Online, every launch also waited for Google sign-in before showing anything. Technically the app "worked offline". In practice it was useless without a connection.

## Three different promises

"Works offline" covers three promises, and each needs different storage on the device:

| Offline promise | What the device must hold |
|---|---|
| The app **opens** | The *app shell*: HTML, JavaScript, CSS and icons |
| The last data is **readable** | A copy of the records |
| A new record can be **added** | A durable queue of writes, and code that replays it later |

A service worker that precaches the build keeps only the first promise. The second is the one users notice. The third is a synchronisation problem, with conflicts and retries, and deserves a decision rather than a half-measure. This app keeps the first two and openly declines the third.

## Shell, data and honesty

**The shell.** `vite-plugin-pwa` generates a Workbox service worker that precaches every built asset. Google's API scripts get a runtime cache too, because the app cannot even start without them:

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

**The data.** After every successful load, the parsed data goes into `localStorage` with a timestamp:

```js
localStorage.setItem("expenses_cache", JSON.stringify({ timestamp: Date.now(), data }));
```

One person's expenses are small, so `localStorage` is enough. It is synchronous and limited to a few megabytes. Larger data belongs in IndexedDB.

On start-up the app reads that copy and renders the list **before** sign-in. Once sign-in completes, it fetches fresh rows and swaps them in. If the fetch fails, the cached list stays. This is *stale-while-revalidate*: show the stale copy at once, then revalidate it in the background. Here it lives in the app rather than in the service worker, because the data request carries an OAuth access token that exists only after sign-in. A service worker caches requests, and this request cannot be made until the user has signed in.

**The honesty.** A stale list that looks live is worse than no list. A banner states the data's *provenance*, where it came from and how old it may be:

- 📴 *You're offline – viewing cached data*, when `navigator.onLine` is false
- 📋 *Viewing cached data – sign in to refresh*, when online but not yet signed in

Adding or editing an expense while offline produces a short message, not a form whose save is doomed to fail. Declining the third promise openly is better than appearing to keep it.

## Testing without fooling yourself

Load the list online and note the newest expense. Then **close the app completely**, switch on flight mode and reopen it. A tab left open may still hold the data in memory, which makes the test pass for the wrong reason. A fresh browser profile with no earlier visit is worth a second run. There, an empty cache should read as *no cached data yet*, not as an empty list that suggests there are no expenses.

Naming which offline promise is being built clarifies the work, and labelling old data as old is what makes it useful.

## References

- MDN, [Offline and background operation for PWAs](https://developer.mozilla.org/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation)
- web.dev, [Stale-while-revalidate](https://web.dev/articles/stale-while-revalidate)
- Vite PWA, [Workbox `generateSW` and runtime caching](https://vite-pwa-org.netlify.app/workbox/generate-sw)
- Chrome for Developers, [Workbox caching strategies](https://developer.chrome.com/docs/workbox/caching-strategies-overview)
- MDN, [Storage quotas and eviction criteria](https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
