---
layout: post
title: Showing cached data when a progressive web app is offline
date: 2025-11-29 12:00
comments: true
categories: [blog]
---

A progressive web app (PWA) that "works offline" may only *open* offline: its service worker caches the code, not the data. My expenses app opened in flight mode to a spinner, a sign-in button and no expenses. The fix was to keep a copy of the last loaded data on the device, show it before sign-in, and label it clearly as cached.

## The app

The app is a React single-page app built with Vite and installed on a phone as a PWA, an ordinary website that the phone treats like an installed app. The data lives in a Google Sheet, read and written through the Sheets API after a Google sign-in. A spreadsheet needs no server or database, and the app makes it quicker to check and add expenses from a phone.

The PWA plug-in had generated a service worker, so the home-screen icon opened without a connection. Online, every launch also waited for Google sign-in before showing anything.

## Three offline promises

"Works offline" covers three promises, and each needs different storage on the device:

| Offline promise | What the device must hold |
|---|---|
| The app **opens** | The *app shell*: HTML, JavaScript, CSS and icons |
| The last data is **readable** | A copy of the records |
| A new record can be **added** | A durable queue of writes, and code that replays it later |

A service worker that precaches the build keeps only the first promise. The second is the one users notice. The third is a synchronisation problem, with conflicts and retries, and deserves a decision rather than a half-measure. This app keeps the first two and openly declines the third.

## Caching the shell

`vite-plugin-pwa` generates a Workbox service worker that precaches every built asset. Google's API scripts get a runtime cache too, because the app cannot start without them:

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

## Caching the data

After every successful load, the parsed data goes into `localStorage` with a timestamp:

```js
localStorage.setItem("expenses_cache", JSON.stringify({ timestamp: Date.now(), data }));
```

One person's expenses are small, so `localStorage`, synchronous and limited to a few megabytes, is enough. Larger data belongs in IndexedDB.

On start-up the app renders that copy **before** sign-in. Once sign-in completes, it fetches fresh rows and swaps them in; if the fetch fails, the cached list stays. This is *stale-while-revalidate*: show the stale copy at once, then refresh it in the background. It lives in the app rather than the service worker because the data request carries an OAuth access token that exists only after sign-in.

## Labelling cached data

A stale list that looks live is worse than no list, so a banner says where the data came from:

- 📴 *You're offline – viewing cached data*, when `navigator.onLine` is false
- 📋 *Viewing cached data – sign in to refresh*, when online but not yet signed in

Adding or editing an expense while offline shows a short message instead of a form whose save would fail.

## Testing it

Load the list online and note the newest expense. Then **close the app completely**, switch on flight mode and reopen it. A tab left open may still hold the data in memory, which makes the test pass for the wrong reason. Run it a second time in a fresh browser profile with no earlier visit: an empty cache should read as *no cached data yet*, not as an empty list that suggests there are no expenses.

## References

- MDN, [Offline and background operation for PWAs](https://developer.mozilla.org/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation)
- web.dev, [Stale-while-revalidate](https://web.dev/articles/stale-while-revalidate)
- Vite PWA, [Workbox `generateSW` and runtime caching](https://vite-pwa-org.netlify.app/workbox/generate-sw)
- Chrome for Developers, [Workbox caching strategies](https://developer.chrome.com/docs/workbox/caching-strategies-overview)
- MDN, [Storage quotas and eviction criteria](https://developer.mozilla.org/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
