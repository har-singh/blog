---
layout: post
title: Why should I need an Azure login to create a Terraform directory?
date: 2026-11-27 12:00
author: har-singh
comments: true
categories: [azure]
---

I use the GitHub CLI quite a bit. Someone starting a new workload repository might not have it installed. They might not have Azure access yet either.

That made me reconsider what a scaffolding tool actually needed to do.

## Start from the handover

The platform already knows the environment names and the details needed to configure a Terraform backend. If it supplies those values as structured data, a local program can prepare the files without querying Azure.

```text
Platform handover (YAML)
        + baseline files
        ↓
Workload repository
        + environment settings
        + Terraform root modules
        + commands for the operator
```

I'd keep the commands visible rather than have the generator create remote repositories or deploy anything. That leaves a useful point at which to inspect the result in Git.

There's one extra piece of information I like to keep: the commit of the generator that created the files. When two repositories differ six months later, it helps distinguish a local change from a different starting template.

Creating the directory offline is straightforward. Keeping a copied handover current when platform values change is a separate problem.
