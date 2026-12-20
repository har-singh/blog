---
layout: post
title: "Terraform: selecting dev twice"
date: 2026-02-12 12:00
author: har-singh
comments: true
categories: [azure]
---

I was standardising several Terraform directories so that each could be used for development, test and production. I ended up with commands that looked slightly ridiculous:

```bash
terraform init -backend-config=environments/dev.tfbackend
terraform plan -var='env=dev'
```

Why am I telling Terraform it's dev twice?

## Two separate decisions

`init` configures the backend. In this example the backend file tells Terraform where to find the state. It needs that information before it can evaluate the ordinary input variables in the root module.

`plan` uses the variable to select environment-specific configuration, such as the target subscription.

The two values can disagree. Picking the dev subscription doesn't rescue me if I've initialised the directory against the wrong state.

In a workflow I'd rather select the environment once and derive both arguments from that selection. I'd still show the state key and the target subscription in the run summary. Those are the two things I want to compare before reading a surprising plan.

For repeated local use, remember that Terraform keeps backend configuration in the working directory. A fresh directory per environment avoids inheriting yesterday's selection.
