---
layout: post
title: "GitHub Actions and Azure OIDC: check the environment name"
date: 2025-12-02 12:00
author: har-singh
comments: true
categories: [azure]
---

One of the smaller Terraform changes I've made for GitHub Actions was a change to a single string: the subject of a federated identity credential.

With OpenID Connect (OIDC), the workflow presents a token to Microsoft Entra ID. The trust configuration has to match the claims in that token. Knowing the repository name is only part of the picture.

Here are two examples using GitHub's default subject format:

```text
repo:example/shop:ref:refs/heads/main
repo:example/shop:environment:dev
```

A job can run from `main` **and** reference the `dev` environment. In that case I'd expect the second subject, not the first.

## Two checks I keep separate

- **Sign-in:** does the issuer, audience and subject match the configured trust? Check the job's `environment`, including when it calls a reusable workflow.
- **Authorisation:** once signed in, does that identity have the required Azure role at the right scope?

Giving the principal another Azure role won't fix a subject mismatch. Equally, a successful sign-in doesn't mean the deployment can modify a resource.
