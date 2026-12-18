---
layout: post
title: Does a monthly credential rotation need the entire Terraform plan?
date: 2026-09-03 12:00
author: har-singh
comments: true
categories: [azure]
---

I was looking at a recurring maintenance task that involved planning a much larger set of identity resources. Most of those resources had nothing to do with the task.

The difference was the frequency of change. Creating an application registration is occasional. Rotating a credential can be monthly.

I separated the rotation into its own Terraform deployment.

| Main identity deployment | Rotation deployment |
|---|---|
| Creates and manages the application identity | References the existing identity |
| Owns the surrounding platform configuration | Manages the credential and corresponding Key Vault value |
| Runs for identity changes | Can run on the maintenance schedule |

Both use the same source configuration. A new application shouldn't require someone to remember a second inventory.

## What the split doesn't solve

The two deployments now have an order: the identity must exist before rotation can use it. Moving existing resources also needs a deliberate state migration. I wouldn't accept a plan that unexpectedly recreated identities just because the directory layout changed.

And a successful update in Key Vault doesn't prove an application has picked up the new value. That's a separate operational check.
