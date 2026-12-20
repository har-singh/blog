---
layout: post
title: "Azure Front Door: where does the WAF policy actually apply?"
date: 2024-09-16 12:00
author: har-singh
comments: true
categories: [azure]
---

When reading the Terraform for Azure Front Door, I could find the web application firewall policy and its rules. What I wanted to know was whether a particular hostname was covered.

For the Front Door Standard/Premium resources I was working with, that answer was in a **security policy**.

```text
Front Door profile
  └── Security policy
        ├── WAF policy reference
        └── Association
              ├── Domain IDs
              └── Path patterns
```

The two resources have very similar names:

- `azurerm_cdn_frontdoor_firewall_policy` defines the WAF behaviour.
- `azurerm_cdn_frontdoor_security_policy` associates it with the domains and paths.

There's a second distinction. The policy I was reading was in Detection mode. A match in the WAF logs didn't mean the request had been blocked.

When adding a custom domain, I now look for the domain ID in the association as well as the routing configuration. A working URL tells me the route works. It tells me very little about which WAF policy evaluated the request.
