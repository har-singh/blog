---
layout: post
title: "Rotating service principal secrets in their own Terraform state"
date: 2026-09-03 12:00
comments: true
categories: [azure]
---

Service principal secrets in our Azure platform expire after 30 days, and the Terraform that renewed them lived in the same root module as every application registration, group, Key Vault and network the identity platform owns. A routine monthly rotation therefore meant planning and applying the whole identity estate. Moving the rotation into its own root module, with its own state, lets it run alone; the cost is a one-off state migration and an ordering rule between the two deployments.

## Two rates of change in one state

Each landing zone, an Azure subscription prepared for one workload team, gets a *service principal*: the identity its pipelines use to deploy. The identity root module created that application registration and service principal, plus the groups, Key Vaults, private networking and role assignments around them. It also generated a client secret for each service principal and copied it into the landing zone's Key Vault.

Most of that changes when a landing zone is added or reconfigured, a few times a year. The secrets change every month. While both shared one state, every rotation refreshed and planned the whole estate, and any unrelated drift turned up in a run that was only meant to renew secrets.

The question I put was simple: can the password generation and the copy to Key Vault have a dedicated state file?

## The rotation module

The new root module manages three resources per service principal and nothing else:

```hcl
data "azuread_application" "env_sp" {
  for_each     = local.flat_environments
  display_name = each.value.sp_name
}

resource "time_rotating" "env_sp" {
  for_each      = local.flat_environments
  rotation_days = 27
}

resource "azuread_application_password" "env_sp" {
  for_each       = local.flat_environments
  display_name   = "Terraform"
  application_id = data.azuread_application.env_sp[each.key].id
  end_date       = timeadd(timestamp(), "720h")
  rotate_when_changed = {
    rotation = time_rotating.env_sp[each.key].id
  }
  lifecycle {
    ignore_changes = [end_date]
  }
}

resource "azurerm_key_vault_secret" "env_sp_secret" {
  for_each     = local.flat_environments
  name         = each.value.kv_secret
  value        = azuread_application_password.env_sp[each.key].value
  key_vault_id = data.azurerm_key_vault.kv["${each.value.lz_id}-admin"].id
}
```

`time_rotating` holds a timestamp that becomes due 27 days after creation. When a plan runs after that date, the resource is replaced, its ID changes, and `rotate_when_changed` makes the password follow. The new value flows into the Key Vault secret. The `ignore_changes` on `end_date` stops `timestamp()`, which differs on every run, from forcing a new password each time.

Two choices keep the modules independent:

| Identity deployment | Rotation deployment |
|---|---|
| Creates the application registration, service principal, groups, Key Vaults and networking | Looks up the existing application and Key Vault by name with data sources |
| Changes when a landing zone is added or altered | Runs on its own, whenever a secret is due |
| Has `enable_password = false` on its service principal module | Owns the password and the Key Vault secret |

**Data sources, not remote state.** The rotation module reads the application by display name from Microsoft Entra ID, not from the identity module's state file, so it does not need read access to that state.

**One configuration file.** Both modules iterate over the same landing-zone list. A new landing zone added to that file is picked up by both; nobody has to remember a second inventory.

## Moving resources without rotating them

Deleting the resources from one module and declaring them in another is, to Terraform, a destroy in the first state and a create in the second. Applied naively, the identity deployment would delete every live secret, and the rotation deployment would mint new ones: an unplanned rotation of every service principal at once.

The resources have to move between states instead. In each environment, `terraform state rm` drops them from the identity state without touching Azure, and `terraform import` adopts the existing password, timestamp and Key Vault secret into the rotation state. The check is the first plan on each side: no changes in the identity module, nothing to create in the rotation module. I rolled the change out in development and test first and in production last.

One reference was easy to miss. Turning off password generation makes the service principal module's secret output `null`, and a Key Vault secret elsewhere in the identity module still read that output. Left alone, it would have overwritten a live secret with nothing. Before applying, search for every consumer of the old output, not just the resources being moved.

## What the split does not solve

- **Order.** The identity deployment must create a service principal before the rotation deployment can find it. A new landing zone needs both runs, in that order.
- **Rotation needs a run.** `time_rotating` only marks a secret as due; nothing happens until someone or something applies the module. With a 27-day trigger and a 30-day lifetime, a run has to land in a three-day window.
- **Delivery is not use.** An updated Key Vault secret does not prove that the pipelines reading it have picked up the new value. That needs its own check.

## References

- HashiCorp, [`time_rotating` resource](https://registry.terraform.io/providers/hashicorp/time/latest/docs/resources/rotating)
- HashiCorp, [`azuread_application_password` resource](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/application_password)
- HashiCorp, [`azuread_application` data source](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/data-sources/application)
- HashiCorp, [`terraform state rm`](https://developer.hashicorp.com/terraform/cli/commands/state/rm)
- HashiCorp, [Import existing resources](https://developer.hashicorp.com/terraform/language/import)
- HashiCorp, [The `removed` block](https://developer.hashicorp.com/terraform/language/block/removed), a declarative alternative to `state rm`
