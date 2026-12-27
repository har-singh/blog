---
layout: post
title: "Scaffolding Terraform workload repositories from a handover file, without a cloud login"
date: 2026-11-27 12:00
comments: true
categories: [azure]
---

Creating a new workload repository for an Azure landing zone, with its Terraform roots, meant copying files from an existing repository and editing values by hand. The values already existed: the platform layer that creates each landing zone knows the subscription, tenant and state storage. Once it wrote them to a structured YAML handover file, a small Python script could build the repository offline, with no Azure login and no GitHub CLI. The script prints the `gh` commands with every value filled in rather than running them, so the result works for people with and without the CLI set up.

## The problem with copying

Each landing zone had a workload repository holding several Terraform **roots**, directories that Terraform plans and applies independently, each with its own state. Every root carried a handful of shared `*.common.tf` files declaring providers, the environment variable, the tenant and subscription, and where to find the platform's Terraform state. Those files were copied from root to root and repository to repository, with values edited in each copy, and the copies had drifted apart.

The platform layer already produced a Markdown handover document for each landing zone and environment, written for people. Parsing its prose would have broken the first time a label was reworded.

## Structured data as the input

The platform's generator now writes a YAML file next to the Markdown, with the same facts in machine-readable form. Synthetic values:

```yaml
lz: contoso
env: dev
tenant_id: 00000000-0000-0000-0000-000000000001
subscription_id: 00000000-0000-0000-0000-000000000002
sp_name: sp-contoso-dev
l3_state:
  storage_account: stplatformstate
  container: contoso
  key: dev.tfstate
l4_state:
  storage_account: stcontosodevstate
  container: contoso
github_repos: [workload-contoso]
```

That file is the only input. Nothing is typed twice, and nothing needs to be looked up in Azure to create files.

## What the script does

One Python script, using only the standard library and PyYAML, has four subcommands: `init` for a new repository, `env` for a further environment, `root` for a new Terraform root, and `backend` to write backend files. The documented step is to copy the handover file next to the script and run it against a target directory:

```text
$ python scripts/scaffold.py init --target ~/src/workload-contoso --root network --owner "Platform Team"
wrote ~/src/workload-contoso/environments/dev.yml
wrote ~/src/workload-contoso/environments/dev.tfbackend
gh variable set WLZ --repo example-org/workload-contoso --body contoso
gh api -X PUT repos/example-org/workload-contoso/environments/dev
gh variable set TENANT_ID --env dev --repo example-org/workload-contoso --body 00000000-0000-0000-0000-000000000001
gh variable set AZURE_SUBSCRIPTION_ID --env dev --repo example-org/workload-contoso --body 00000000-0000-0000-0000-000000000002
# az ad sp list --display-name sp-contoso-dev --query "[0].appId" -o tsv, or the Azure portal
gh variable set ENTRAID_CLIENT_ID --env dev --repo example-org/workload-contoso --body "<client-id>"
wrote ~/src/workload-contoso/network
git -C ~/src/workload-contoso init
git -C ~/src/workload-contoso add -A
git -C ~/src/workload-contoso commit -m "Initialise from accelerator 3ec0a7c"
gh repo create example-org/workload-contoso --private --source ~/src/workload-contoso --push
```

The handover is stored in the new repository as `environments/dev.yml`, and each root reads it at plan time, so the copied Terraform holds no landing-zone values:

```hcl
locals {
  handover        = yamldecode(file("${path.module}/../environments/${var.env}.yml"))
  tenant_id       = local.handover.tenant_id
  subscription_id = local.handover.subscription_id
}
```

That makes the shared file identical in every root of every repository, so a difference between two copies is a real change rather than a different landing zone.

## Why the commands are printed

I use the GitHub CLI daily; not everyone who will create these repositories has it installed or signed in, and some use Windows. A script that called `gh` or `az` would fail for them at the first step. Printing the commands keeps the script's job local: whoever has the CLI pastes them, and anyone else reads the same values from the output into the GitHub web interface.

It also leaves a natural checkpoint. The files are on disk and can be inspected in Git before anything is created on GitHub or in Azure.

## Backend files stay local

Terraform's `backend` block cannot use variables or functions, so it cannot read the YAML. Each root declares a partial backend with only its state key, and the rest comes from a `.tfbackend` file passed at `terraform init`:

```hcl
# dev.tfbackend, written by scaffold.py backend
storage_account_name = "stcontosodevstate"
container_name       = "contoso"
subscription_id      = "00000000-0000-0000-0000-000000000002"
tenant_id            = "00000000-0000-0000-0000-000000000001"
```

These files are not committed. After cloning, one `backend` command rewrites them from the committed environment files, instead of each engineer writing them by hand.

## Recording where the files came from

The `init` commit message, and a short note the script writes into the new repository, record the commit of the scaffolding repository that produced the files. Months later, when two workload repositories differ, that separates a local change from a different starting template.

## Checks and limits

A test `init` from a development handover produced a root that passed `terraform validate`, as did a root created with a non-default region. `validate` checks configuration only; it does not touch Azure, so it says nothing about permissions or state access.

Not every value is in the handover. The pipeline needs the service principal's client ID, which the handover does not carry, so the script prints a placeholder and a hint to look it up with `az` or in the portal. The placeholder is quoted because an unquoted `<client-id>` is a shell redirection.

The output above has a bug, as of this date: `init` prints the `gh variable` and `gh api` commands before `gh repo create`, so pasting them in order fails until the repository exists. Run `gh repo create` first.

Choices that belong to one root stay out of the handover. One existing root ran in a different region from its siblings, so the region became a per-root setting with a default rather than a landing-zone fact.

The printed commands are only as current as the handover copied next to the script. If the platform changes a value later, the workload repository's copy is stale until someone copies the new file in, and creating the directory offline does nothing about that.

## References

- HashiCorp, [Backend partial configuration](https://developer.hashicorp.com/terraform/language/backend#partial-configuration) and the [`azurerm` backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- HashiCorp, [`yamldecode` function](https://developer.hashicorp.com/terraform/language/functions/yamldecode)
- Microsoft, [Azure Landing Zones IaC Accelerator](https://azure.github.io/Azure-Landing-Zones/accelerator/), the model for this approach one layer up
- GitHub CLI manual, [`gh variable set`](https://cli.github.com/manual/gh_variable_set) and [`gh repo create`](https://cli.github.com/manual/gh_repo_create)
- [PyYAML documentation](https://pyyaml.org/wiki/PyYAMLDocumentation)
