---
layout: post
title: Generating the handover for a new Azure landing zone
date: 2023-12-20 12:00
author: har-singh
comments: true
categories: [azure]
---

An Azure *landing zone* is a subscription prepared before an application team arrives. It is already connected to the shared network, governed by policy and wired into identity. The term comes from Microsoft's Cloud Adoption Framework, and the analogy is apt: the platform team prepares the ground, and the application team lands on it. The last step is the **handover**, a short document telling the team what has been prepared for them and how to start deploying.

The handover holds about a dozen facts:

- the subscription's name and ID
- the security group that grants access
- the service principal used for deployment, and the Key Vault holding its secret
- the subnet allocated to the workload
- the GitHub repositories trusted through OpenID Connect (OIDC) federation
- a few rules of the road, such as *workflows must run on the private runner*

Every one of these facts already exists somewhere. Some are in the landing zone's configuration file and others are derived from naming conventions. The rest, such as the subscription ID, come from Terraform outputs. Copying them into a document by hand creates a second source of truth, and that copy is where a development subscription ID ends up in a production handover.

## One context, many renderings

The repository already had a Python script that scaffolds each new landing zone. It renders Jinja templates into `backend.tf`, `main.tf` and the GitHub Actions workflow. The handover becomes **one more template**, rendered from the same context dictionary:

```text
config.yaml (landing zones, environments)  ─┐
naming conventions                          ├─► context ─► Jinja ─► backend.tf, main.tf, …
Terraform outputs                           ─┘                    ─► workflow.yml
                                                                  ─► handover-document.md
```

The shared context is the point. If the handover said `sp-dev-shop` while `main.tf` created `sp-dev-shp`, the discrepancy would appear in the review of the generated files, long before the application team saw it.

A shortened template, with example names:

{% raw %}
```jinja
# {{ lz_name }} {{ env|capitalize }} landing zone

- **Subscription:** {{ subscription_name }} ({{ subscription_id }})
- **Access group:** {{ group_name }}
- **Deployment identity:** {{ sp_name }}; secret in Key Vault **{{ kv_name }}**, rotated every 30 days
{%- if expiry_date is not none %}
- **Expires:** {{ expiry_date }}
{%- endif %}
- **Subnet:** {{ snet }}

OIDC is configured for:
{% for repo in github_repos %}
- {{ repo }}
{%- endfor %}

{% if env == "sbox" %}{% include "handover-sbox-include.jinja" %}
{% else %}{% include "handover-lz-include.jinja" %}{% endif %}
```
{% endraw %}

Sandboxes and full landing zones need different guidance. A sandbox has an expiry date. A landing zone needs private endpoints, DNS registration and the private runner. Jinja's `include` selects the relevant section, so nobody has to work out which half of a generic document applies to them.

One fact resists automation. The link to the access group needs the group's object ID, which the configuration does not hold when the handover is rendered. Rather than leave a document that looks complete but is not, the template writes a marker beside the link that no reviewer can miss:

```text
- **Access group:** grp-shop-dev-users (link) # 🍎 EDIT GUID
```

## The second run

The scaffolding script runs whenever a landing zone is added, and it renders every landing zone each time. A handover that has since been edited, for example to fill in that GUID, then faces a choice. Should it be regenerated or left alone?

The script leaves it alone: **an existing file is never overwritten**. The same rule now covers the generated workflow files. Re-running the script is therefore *idempotent* for what already exists: running it again changes nothing that has been delivered, and it adds only what is new.

That rule settles what a handover is. It is a **record** of what the team was told, on the day it was told, not a **view** that stays current. The trade-off is deliberate. If a group is renamed, an old handover stays wrong until someone deletes it and lets the script render it again. For a message that has already been sent, that is the honest behaviour.

The general rule carries beyond Azure. When a document repeats facts from code, render it from the inputs the code uses, and mark plainly the gaps that automation cannot fill. Before writing the generator, decide whether its output is a record, written once, or a view, regenerated every time. Mixing the two is what makes the second run awkward.

## References

- Microsoft, [What is an Azure landing zone?](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- Jinja, [Template designer documentation: `include`](https://jinja.palletsprojects.com/en/stable/templates/#include)
- GitHub, [Configuring OpenID Connect in Azure](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure)
