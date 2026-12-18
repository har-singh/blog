---
layout: post
title: Replacing the create-or-update script for an Azure Container App
date: 2026-05-15 12:00
author: har-singh
comments: true
categories: [azure]
---

Deploying the first container was straightforward. The script became interesting when it had to deploy the second version.

Does the app exist? If it does, which settings need updating? Did I add the new setting to both the create command and the update command?

I moved that part of a reusable GitHub Actions workflow into Bicep. The application workflows calling it didn't need to change.

| Responsibility | Where I put it |
|---|---|
| Build and publish the image | GitHub Actions |
| Read application settings and prepare parameters | Deployment tooling |
| Describe the app identity, registry, ingress and scaling | Bicep |
| Create or update the resource | Azure Resource Manager |

## What I'd check afterwards

Deploy the same image and configuration twice. Then change one setting, such as the minimum number of replicas, and compare the resulting configuration.

The second test matters. A template can deploy successfully and still reset a property that was previously set by hand. I want to know which settings the template owns before relying on it for the next release.

The main benefit for me was having one place to read the intended configuration of an app.
