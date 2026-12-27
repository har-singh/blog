---
layout: post
title: "Associating an Azure Front Door WAF policy with its domains in Terraform"
date: 2024-09-16 12:00
comments: true
categories: [azure]
---

In Azure Front Door Standard and Premium, a web application firewall (WAF) policy protects nothing on its own. A separate **security policy** links it to a list of domains, so the question "is this hostname covered?" is answered there, not in the WAF rules. Two further details decide what the WAF actually does: whether the policy is in Detection or Prevention mode, and whether the default `azurefd.net` hostnames are in the list as well as the custom domains.

## Front Door in front of API gateways

The Front Door profile, built in Terraform, sits in front of Azure API Management instances. Each API is reached through a **custom domain** such as `api.example.com`, carried by a **route** to an **origin group** containing the API Management gateway. Every route also belongs to an **endpoint**, which has a default hostname of its own under `azurefd.net`.

With the routing working, the next step was a WAF policy. Reading the Terraform afterwards, the firewall policy and its rule sets were easy to find. What took longer was a practical question: which hostnames does this policy evaluate?

## Two resources with nearly the same name

The `azurerm` provider has two resources whose names differ by one word:

- `azurerm_cdn_frontdoor_firewall_policy` defines **what** the WAF does: mode, rule sets, block response.
- `azurerm_cdn_frontdoor_security_policy` defines **where** it applies: one firewall policy, associated with domains and path patterns.

The object model in the profile looks like this:

```text
Front Door profile (Premium)
├── Endpoint ............ default hostname, e.g. api-dev-x1y2.azurefd.net
├── Custom domain ....... api.example.com
├── Route ............... endpoint + custom domain → origin group
└── Security policy
      ├── WAF policy reference
      └── Association
            ├── Domain IDs (custom domains and/or endpoints)
            └── Path patterns ("/*")
```

A working URL proves the route; it says nothing about the security policy.

## The policy and its association

The firewall policy, in outline:

```hcl
resource "azurerm_cdn_frontdoor_firewall_policy" "main" {
  name                = "wafexamplepolicy001"
  resource_group_name = azurerm_resource_group.afd.name
  sku_name            = azurerm_cdn_frontdoor_profile.main.sku_name
  enabled             = true
  mode                = "Detection"

  custom_block_response_status_code = 403
  custom_block_response_body        = base64encode("<html><body>Access blocked.</body></html>")

  managed_rule {
    type    = "Microsoft_DefaultRuleSet"
    version = "2.1"
    action  = "Log"
  }

  managed_rule {
    type    = "Microsoft_BotManagerRuleSet"
    version = "1.1"
    action  = "Log"
  }
}
```

The policy's SKU must match the profile's. Managed rule sets, such as Microsoft's Default Rule Set and the bot manager rules, need the Premium tier; Standard allows custom rules only. The custom block body must be Base64-encoded, which `base64encode()` makes readable in the source.

The security policy collects the IDs of every custom domain and every endpoint created for the routes:

```hcl
locals {
  waf_domain_ids = concat(
    [for d in values(azurerm_cdn_frontdoor_custom_domain.main) : d.id],
    [for e in values(azurerm_cdn_frontdoor_endpoint.main) : e.id],
  )
}

resource "azurerm_cdn_frontdoor_security_policy" "main" {
  name                     = "wafexamplesecpol001"
  cdn_frontdoor_profile_id = azurerm_cdn_frontdoor_profile.main.id

  security_policies {
    firewall {
      cdn_frontdoor_firewall_policy_id = azurerm_cdn_frontdoor_firewall_policy.main.id

      association {
        dynamic "domain" {
          for_each = local.waf_domain_ids
          content {
            cdn_frontdoor_domain_id = domain.value
          }
        }
        patterns_to_match = ["/*"]
      }
    }
  }
}
```

A `domain` block accepts either a custom domain or an endpoint. The endpoint's `azurefd.net` hostname is a domain in its own right: an association that lists only custom domains leaves it outside the WAF. These routes set `link_to_default_domain = false`, so the default hostname should not serve them, but including the endpoints keeps coverage independent of that setting. `patterns_to_match` accepts only `/*`, so the association is per domain, not per path.

Because the list is built from the same `for_each` maps as the routes, a new API added to the map is covered by the WAF in the same change. The cost: with the provider version in use, adding an entry made the plan replace the whole security policy rather than add one domain to it. A replacement in the plan deserves a look before apply, since the association for every domain is removed and recreated.

## Detection is not enforcement

The policy above is in **Detection** mode: the WAF evaluates each request and logs the rules it matches, but lets the request through. A rule match in the WAF log is therefore not a blocked request, and the custom 403 page is never served. The managed rule sets are also set to the `Log` action. Moving to enforcement means switching the policy to **Prevention** and reviewing those rule actions against what the Detection logs show.

## Checking a hostname

To answer "is `api.example.com` protected, and how?":

1. Find the custom domain's resource ID, and the endpoint behind its route.
2. Look for both in the `association` of a security policy on the same profile.
3. Follow that security policy to its firewall policy and read the `mode` and rule actions.

Only the third step is about the WAF rules. The first two are about the association, which is where an uncovered hostname hides.

## References

- Microsoft Learn, [Azure Web Application Firewall on Azure Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/afds-overview)
- Microsoft Learn, [Policy settings for Web Application Firewall in Azure Front Door](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-policy-settings)
- Microsoft Learn, [Azure Front Door tier comparison](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/tier-comparison)
- Microsoft Learn, [Web Application Firewall DRS rule groups and rules](https://learn.microsoft.com/en-us/azure/web-application-firewall/afds/waf-front-door-drs)
- Terraform Registry, [`azurerm_cdn_frontdoor_security_policy`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cdn_frontdoor_security_policy)
- Terraform Registry, [`azurerm_cdn_frontdoor_firewall_policy`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/cdn_frontdoor_firewall_policy)
