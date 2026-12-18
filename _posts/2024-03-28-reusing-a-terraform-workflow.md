---
layout: post
title: One Terraform workflow with several starting points
date: 2024-03-28 12:00
author: har-singh
comments: true
categories: [git]
---

I like being able to find a particular infrastructure deployment by name in GitHub Actions. I don't like maintaining a copy of the Terraform steps behind every name.

The distinction that helped me was between **what starts the work** and **how the work runs**.

A small caller can keep its own name and trigger:

```yaml
name: Plan connectivity
on: workflow_dispatch

jobs:
  plan:
    uses: ./.github/workflows/plan.yml
    with:
      directory: connectivity
```

The called workflow declares what it accepts:

```yaml
on:
  workflow_call:
    inputs:
      directory:
        required: true
        type: string
```

The second snippet is just the interface. The checkout, setup, authentication and Terraform jobs belong below it in the called workflow.

Notice where `uses` sits in the caller. It replaces the job implementation, rather than appearing inside `steps` like an action.

The next time I change how a plan is presented, there's one implementation to edit. I can still give the operator a recognisable button for each deployment.
