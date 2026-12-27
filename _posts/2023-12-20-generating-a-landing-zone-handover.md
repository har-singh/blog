---
layout: post
title: Generating an Azure landing zone handover from the Terraform scaffolding
date: 2023-12-20 12:00
comments: true
categories: [azure]
---

The handover document for a new Azure landing zone repeats about a dozen facts that already exist in configuration files and Terraform outputs. Typing them by hand creates a second copy that can drift, which is how a development subscription ID ends up in a production handover. Rendering the handover from the same Jinja context as the Terraform files keeps the two consistent, and one rule settles what happens on later runs: an existing handover is never overwritten.

## What a handover holds

An Azure *landing zone* is a subscription prepared before an application team arrives: already connected to the shared network, governed by policy and wired into identity. The term comes from Microsoft's Cloud Adoption Framework. The **handover** is the short document that tells the team what has been prepared and how to start deploying. It lists:

- the subscription's name and ID
- the security group that grants access
- the service principal used for deployment, and the Key Vault holding its secret
- the subnet allocated to the workload
- the GitHub repositories trusted through OpenID Connect (OIDC) federation
- a few rules, such as *workflows must run on the private runner*

Some of these facts are in the landing zone's configuration file, others follow from naming conventions, and the rest, such as the subscription ID, come from Terraform outputs.

## One context, several outputs

The repository already had a Python script that scaffolds each new landing zone by rendering Jinja templates into `backend.tf`, `main.tf` and the GitHub Actions workflow. The handover becomes one more template, rendered from the same context dictionary:

```text
config.yaml (landing zones, environments)  ─┐
naming conventions                          ├─► context ─► Jinja ─► backend.tf, main.tf, …
Terraform outputs                           ─┘                    ─► workflow.yml
                                                                  ─► handover-document.md
```

Because the context is shared, a mismatch such as `sp-dev-shop` in the handover and `sp-dev-shp` in `main.tf` shows up in the review of the generated files, before the application team sees it.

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

Sandboxes and full landing zones need different guidance. A sandbox has an expiry date; a landing zone needs private endpoints, DNS registration and the private runner. Jinja's `include` selects the relevant section, so nobody has to work out which half of a generic document applies.

One fact resists automation. The link to the access group needs the group's object ID, which the configuration does not hold when the handover is rendered. Rather than produce a document that looks complete but is not, the template writes a marker beside the link that a reviewer cannot miss:

```text
- **Access group:** grp-shop-dev-users (link) # 🍎 EDIT GUID
```

## The second run

The scaffolding script renders every landing zone each time it runs. A handover edited since, for example to fill in that GUID, would be lost if regenerated.

So **an existing file is never overwritten**, and the same rule now covers the generated workflow files. Re-running the script is *idempotent* for what already exists: it changes nothing already delivered and adds only what is new.

The rule makes the handover a **record** of what the team was told on the day, not a **view** that stays current. If a group is later renamed, an old handover stays wrong until someone deletes it and lets the script render it again. For a message already sent, that is the honest behaviour. Deciding up front whether a generated document is a record or a view avoids the awkward second run.

## References

- Microsoft, [What is an Azure landing zone?](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- Jinja, [Template designer documentation: `include`](https://jinja.palletsprojects.com/en/stable/templates/#include)
- GitHub, [Configuring OpenID Connect in Azure](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure)
