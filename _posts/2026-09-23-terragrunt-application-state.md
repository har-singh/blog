---
layout: post
title: What did Terragrunt add to my Terraform setup?
date: 2026-09-23 12:00
author: har-singh
comments: true
categories: [azure]
---

I kept coming back to a question while working on Microsoft Entra application registrations. If Terraform already supports modules, what am I gaining from Terragrunt?

The answer became clearer when I looked at what I wanted to **deploy separately**.

Imagine two applications, each with test and production settings. I want one reusable Terraform module, but I don't want a change to the test registration for one application to require a plan covering all four registrations.

```text
orders/test        → state A
orders/production  → state B
reports/test       → state C
reports/production → state D
```

In this project, application YAML describes the environments. A generator makes a deployment unit for each combination. Terragrunt supplies shared settings and the backend configuration for each unit.

Terraform can have separate states without Terragrunt. What I found useful was applying the same conventions to many small deployments without hand-maintaining the same backend setup in every directory.

One consequence: if the state key comes from the directory path, moving a directory is no longer just tidying up. Check where the existing state lives before trusting the first plan from the new location.
