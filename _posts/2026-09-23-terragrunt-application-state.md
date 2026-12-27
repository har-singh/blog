---
layout: post
title: "What Terragrunt adds to Terraform: one state per application and environment"
date: 2026-09-23 12:00
comments: true
categories: [azure]
---

Terraform modules already let one block of code deploy many Microsoft Entra application registrations. What Terragrunt added, in a repository I was working on, was the *deployment* around that module: it derives each unit's backend, state key and inputs from the unit's directory, so every application and environment gets its own state without repeating the backend set-up in each directory. The price is that a directory's path is now its state key, and moving one is a state migration.

## The question

The repository manages application registrations for workload teams: the app's redirect URIs, roles, API permissions, group assignments and a client secret stored in Key Vault. A single Terraform module, `entra-application`, describes all of that. Each application's settings live in its own YAML file, with an entry per environment.

I kept asking the same question. If Terraform already has modules, what is Terragrunt for? Terragrunt is a wrapper: it generates configuration, then runs Terraform. Terraform still does every create, update and delete.

The answer became clear once I looked at what I wanted to **plan and apply separately**. Take two applications, each with a test and a production registration. One reusable module is right for all four. One state for all four is not: a change to the test registration of one application should not produce a plan that also covers production registrations of another. Four registrations, four states:

```text
orders/test        → state A
orders/production  → state B
reports/test       → state C
reports/production → state D
```

## One file per unit, one root file for all

Terraform can do this alone. Each of the four becomes a *root module*, a directory Terraform runs in, with its own backend block, provider block, module call and variables, nearly identical to the other three. Multiply by every application and the duplication becomes the maintenance problem.

With Terragrunt, each deployment unit's directory holds one file of three lines:

```hcl
# sales/orders/test/terragrunt.hcl
include "root" {
  path = find_in_parent_folders("root.hcl")
}
```

Everything else lives once, in `root.hcl`. It works out where the unit is, loads the matching YAML, and generates the backend:

```hcl
locals {
  # "sales/orders/test", relative to the directory holding root.hcl
  unit_path   = path_relative_to_include()
  path_parts  = split("/", local.unit_path)
  team        = local.path_parts[0]
  application = local.path_parts[1]
  environment = local.path_parts[2]

  app_config = yamldecode(file("${get_repo_root()}/config/${local.team}-${local.application}.yaml"))
}

remote_state {
  backend  = "azurerm"
  generate = { path = "backend.tf", if_exists = "overwrite_terragrunt" }
  config = {
    storage_account_name = "stexamplestate001"
    container_name       = "tfstate"
    key                  = "${local.unit_path}/terraform.tfstate"
    use_azuread_auth     = true
    use_oidc             = true
  }
}

terraform {
  source = "${get_repo_root()}/modules/entra-application"
}
```

`terragrunt plan` in `sales/orders/test` therefore reads `config/sales-orders.yaml`, merges the team defaults, application settings and the `test` entry into module inputs, writes a `backend.tf` whose key is `sales/orders/test/terraform.tfstate`, and runs `terraform plan` against that state alone. The real root file also checks that the path has exactly three parts and that the YAML names the same team and application, failing with a readable message otherwise.

## Generating the units

Adding an application still means creating its directories and their three-line files. I already had, in another repository, a Python script that read YAML and wrote complete Terraform directories from templates. Comparing the two clarified the difference: that script is a **build-time generator** that writes persistent Terraform files; Terragrunt is a **run-time wrapper** that supplies backend and inputs at execution and leaves little to generate.

They combine well. A short Python script, `generate-deployment-units.py`, reads every application YAML file, validates names and environments, creates any missing unit directories and refreshes the application and environment choices in the GitHub Actions workflow. It writes only files whose content would change, so re-running it is safe.

## The path is the state key

Because the key comes from the directory, renaming `orders` to `order-service` changes the key. Terragrunt finds no state at the new key, and Terraform plans to create the application registration from scratch. Entra ID does not require display names to be unique, so applying that plan can leave two registrations with the same name.

Moving or renaming a deployed directory is therefore a state migration: back up the state, copy it to the new key, and expect a no-change plan before applying anything else. Moving the whole tree together with `root.hcl` is different: `path_relative_to_include()` is relative to the root file, so the keys stay the same. Before trusting the first plan from a new location, check which key it read.

The same reasoning applies to two root files sharing one container. Two deployment trees whose units resolve to the same team, application and environment would also share a state key.

## References

- Gruntwork, [Terragrunt HCL blocks: `remote_state`, `include`, `terraform`](https://docs.terragrunt.com/reference/hcl/blocks/)
- Gruntwork, [Terragrunt HCL functions: `path_relative_to_include`, `find_in_parent_folders`](https://docs.terragrunt.com/reference/hcl/functions/)
- HashiCorp, [Terraform modules](https://developer.hashicorp.com/terraform/language/modules)
- HashiCorp, [Terraform state](https://developer.hashicorp.com/terraform/language/state)
- Microsoft, [Application model in the Microsoft identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/application-model)
