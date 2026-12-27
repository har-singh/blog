---
layout: post
title: "Registering Azure virtual network ranges in Infoblox IPAM with Terraform"
date: 2025-03-11 12:00
comments: true
categories: [networking]
---

The address ranges of every Azure virtual network were already listed in the landing zone configuration, but not in IP address management (IPAM), where on-premises allocations are recorded. Rather than keep a second list by hand, a small Terraform configuration reads the same YAML, flattens it into a map of named ranges and creates one Infoblox network per entry. Most of the work is reshaping the data; the decision that matters is the map key, because it becomes each record's Terraform address.

## One source for address ranges

An organisation's **IPAM** is its register of which address ranges are in use and by whom; here it is an Infoblox NIOS grid. A range missing from IPAM can be allocated twice, and an overlap between an Azure virtual network and an on-premises subnet breaks routing between them.

The Azure side is described in one YAML file that the landing zone Terraform already reads. Platform areas such as identity and management have a list of virtual network ranges; each workload landing zone has environments, each with its own list:

```yaml
identity:
  network:
    vnet: [10.10.1.0/24]

management:
  network:
    vnet: [10.10.2.0/24]

landing_zones:
  shop:
    environments:
      dev:
        network:
          vnet: [10.12.0.0/24, 10.12.1.0/24]
      test:
        network:
          vnet: [10.12.4.0/24]
```

That shape suits deploying infrastructure, one landing zone and environment at a time. The Infoblox provider wants something else: a flat collection of individual networks.

## Flattening to one map

Nested `for` expressions produce a list of small objects, one per range; `flatten` removes the nesting, and a final `for` turns the list into a map:

```hcl
locals {
  lz_vnets = {
    for entry in flatten([
      for lz_key, lz in local.config.landing_zones : [
        for env_key, env in lz.environments : [
          for idx, cidr in env.network.vnet : {
            key   = "${lz_key}-${env_key}-vnet${idx + 1}"
            value = cidr
          }
        ]
      ]
    ]) : entry.key => entry.value
  }

  platform_vnets = {
    for entry in flatten([
      for name, area in {
        identity   = local.config.identity
        management = local.config.management
      } : [
        for idx, cidr in area.network.vnet : {
          key   = "${name}-vnet${idx + 1}"
          value = cidr
        }
      ]
    ]) : entry.key => entry.value
  }

  all_vnets = merge(local.lz_vnets, local.platform_vnets)
}

resource "infoblox_ipv4_network" "azure" {
  for_each = local.all_vnets
  cidr     = each.value
  comment  = "Azure ${each.key}. Created by Terraform."
}
```

For the YAML above, `local.all_vnets` is:

```hcl
{
  "identity-vnet1"     = "10.10.1.0/24"
  "management-vnet1"   = "10.10.2.0/24"
  "shop-dev-vnet1"     = "10.12.0.0/24"
  "shop-dev-vnet2"     = "10.12.1.0/24"
  "shop-test-vnet1"    = "10.12.4.0/24"
}
```

and the plan shows resources such as `infoblox_ipv4_network.azure["shop-dev-vnet2"]`. The comment makes the record's origin visible to someone browsing IPAM, who might otherwise edit or delete it by hand.

## The key is the address

With `for_each`, the map key is part of each resource's address in the state. Terraform matches configuration to existing records by that address, not by CIDR. Two consequences follow:

- **Reordering landing zones is harmless.** Map keys are names, so moving a landing zone within the YAML changes nothing.
- **Reordering a list is not.** The `vnet1`, `vnet2` suffixes come from list positions. Inserting a range at the front of an environment's list shifts every later key, and the plan proposes changing existing records instead of adding one. Appending keeps existing keys; where a rename is unavoidable, a `moved` block tells Terraform that an old address and a new one are the same record.

Keying by the CIDR itself would avoid the index, but then a key changes whenever a range is resized, and the name loses the landing zone it belongs to.

## Records that already exist

Terraform manages only what is in its state. A range that someone registered in IPAM by hand appears in the plan as a create, like any other, and the conflict only surfaces at apply, when Infoblox refuses a second network with the same CIDR in the same network view. Before the first apply, it is worth comparing the planned list with what IPAM already holds and bringing existing records under management with an `import` block rather than deleting and recreating them.

## Running it

The configuration is another root module in the platform repository, deployed by the same GitHub Actions workflow as the rest, with its own state. The Infoblox username and password come from Azure Key Vault through data sources, so no credential is stored in the repository; Terraform does record data source results in its state, so the state needs the same protection as the secret. The job runs on a self-hosted runner inside the network, which can reach the grid's API.

A new landing zone's ranges now reach IPAM the next time this configuration is applied, with no second list to update.

## References

- HashiCorp, [The `for_each` meta-argument](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)
- HashiCorp, [`flatten` function](https://developer.hashicorp.com/terraform/language/functions/flatten)
- HashiCorp, [Refactoring with `moved` blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- HashiCorp, [Import existing resources](https://developer.hashicorp.com/terraform/language/import)
- HashiCorp, [Sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data)
- Infoblox, [`infoblox_ipv4_network` resource (provider v2.9.0)](https://github.com/infobloxopen/terraform-provider-infoblox/blob/v2.9.0/docs/resources/infoblox_ipv4_network.md)
