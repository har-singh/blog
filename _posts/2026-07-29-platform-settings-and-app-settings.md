---
layout: post
title: Which repository should own the Container Apps configuration?
date: 2026-07-29 11:00
author: har-singh
comments: true
categories: [azure]
---

An application deployment needs to know where its Azure Container Apps environment is. That doesn't mean every application repository should maintain a copy of the environment details.

I found a useful dividing line by asking who would notice first if a value changed.

| Platform team | Application team |
|---|---|
| Shared environment and resource identifiers | Image and application settings |
| Shared registry and service references | CPU, memory and scaling |
| Where to obtain the platform configuration | Custom domains and authentication choices |

In the setup I worked on, the platform published a small YAML document to blob storage. The deployment workflow used its federated identity to read it and combined it with the application's own settings.

## The trade-off

There are fewer copies to maintain, but a deployment now depends on the published document being available and compatible.

For troubleshooting, I'd record the application commit and the version or digest of the platform document used in that run. Re-running yesterday's application commit against today's platform settings isn't quite the same deployment.
