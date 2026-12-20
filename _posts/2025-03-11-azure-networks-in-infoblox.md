---
layout: post
title: Registering Azure network ranges in Infoblox with Terraform
date: 2025-03-11 12:00
author: har-singh
comments: true
categories: [networking]
---

I had network ranges in the Azure landing zone configuration and wanted them in IP address management (IPAM) as well. Maintaining a second list of CIDRs by hand didn't appeal to me.

The Azure configuration was organised for deploying infrastructure. The IPAM provider needed a collection of individual networks. The interesting work was reshaping the data between them.

## Give each range a stable name

Here's a simplified version of the result after flattening the landing zones and their environments:

```hcl
locals {
  networks = {
    "shop-dev-app"  = "10.12.0.0/24"
    "shop-test-app" = "10.12.1.0/24"
  }
}

resource "infoblox_ipv4_network" "azure" {
  for_each = local.networks
  cidr     = each.value
  comment  = "Azure: ${each.key}"
}
```

`for_each` makes the map key part of the Terraform resource address. Reordering the input doesn't change those addresses. Renaming a key does, even if the CIDR stays the same.

I'd check the plan particularly carefully for networks that IPAM already knows about. Having the same CIDR in a configuration file doesn't tell Terraform that it owns the existing record.
