---
layout: post
title: Generating the handover for a new Azure landing zone
date: 2023-12-20 12:00
author: har-singh
comments: true
categories: [azure]
---

In 2023 I worked on a team that built Azure *landing zones* for application teams. A landing zone is a subscription, or set of subscriptions, already wired into the organisation's network, identity and policy. The term comes from Microsoft's Cloud Adoption Framework. Each new landing zone ended with a handover: a message telling the application team what had been created for them and how to start deploying into it.

This post covers why we stopped writing that handover by hand, how we generated it from the same configuration that built the landing zone, and the one design question that turned out to matter most: what happens when the generator runs again.

## The problem

A handover needs about a dozen facts, and every one has to be right:

- the subscription name and ID
- the security group that grants access
- the service principal used for deployment, and where its secret is kept
- the subnet allocated to the workload
- which GitHub repositories can deploy through OpenID Connect (OIDC) federation
- environment-specific notes, for example *your workflows must run on the private runner*

All of these facts already existed. Some were in the landing zone's configuration file and others came from naming conventions. The rest, such as the subscription ID, came from Terraform outputs. The handover was being copied from these sources by hand. That is how a development subscription ID ends up in a production handover, or a team waits a day because a group name has a typo.

## What I did

The repository already had a small Python script that created the folder for each new landing zone. It rendered Jinja templates for the Terraform files and the GitHub Actions workflow. I added the handover as **one more template**, rendered from the same context dictionary:

```text
config.yaml (landing zones, environments)  ─┐
naming conventions                          ├─► context ─► Jinja ─► backend.tf, main.tf, …
Terraform outputs                           ─┘                    ─► workflow.yml
                                                                  ─► handover-document.md
```

Using the same context was the point. If the handover said `sp-dev-shop` but `main.tf` created `sp-dev-shp`, the mistake would appear in the code review of the generated files. It would not reach the application team.

The template is mostly the facts as a list. Here is a shortened version with example names:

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

Two details earned their place:

- **`include` instead of one long document.** Sandboxes and production landing zones need different notes. A sandbox has an expiry date. A landing zone needs private endpoints, DNS registration and the private runner. With `include`, the team receives only the section that applies to them, so they do not have to decide which half of a generic document is theirs.
- **A visible marker for the one manual step.** The link to the access group needs the group's object ID, which did not exist in our configuration when the handover was generated. Instead of pretending the document was complete, the template wrote `# 🍎 EDIT GUID` beside the link, so the reviewer could not miss it.

## The second run

The script runs whenever a landing zone is added, and it renders **every** landing zone each time. So what should it do with a handover that already exists, especially one an engineer has edited, for example to add the group ID?

We chose this rule: **never overwrite an existing file**. The script skips any output that already exists. A week later, we applied the same rule to the generated workflow files.

That rule turns the handover into a **record**: what we told the team, on the day we told them. The cost is that it never updates itself. If a group is renamed, an old handover stays wrong until someone deletes it and regenerates it. We accepted that cost. A handover is a message that has been sent, not a live document.

## What came next

The template grew as the platform grew. Later versions added the DNS resolver, VPN access and online, internet-facing landing zones. In 2025 the handover also became a structured YAML file next to the Markdown file. By late 2026 that YAML was being used as input to another tool, which scaffolds an application team's own repository offline. A handover generated from data becomes data for the next tool.

## What I learnt

- If a document repeats facts from code, generate it from the **same inputs** as the code. Then a reviewer can see the facts and the infrastructure side by side.
- Mark the gaps that automation cannot fill. A clear `EDIT` marker is better than a document that looks complete but is not.
- Before you write a generator, decide whether its output is a **record** or a **view**. Records are never overwritten. Views are always regenerated. Mixing the two causes the awkward second run.

## References

- Microsoft, [What is an Azure landing zone?](https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/)
- Jinja, [Template designer documentation: `include`](https://jinja.palletsprojects.com/en/stable/templates/#include)
- GitHub, [Configuring OpenID Connect in Azure](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure)
