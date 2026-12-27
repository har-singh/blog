---
layout: post
title: "Terraform environments: why dev is selected at init and again at plan"
date: 2026-02-12 12:00
comments: true
categories: [azure]
---

A Terraform directory that deploys to development, test and production ends up naming the environment twice: once to `terraform init`, to choose where the state lives, and once to `terraform plan`, to choose what to deploy. Terraform reads the backend before it evaluates any input variable, so the two cannot be merged into one argument. They can be derived from one choice, and the two values that result should be shown side by side.

## The setting

I was standardising ten Terraform directories in one Azure repository, each deploying a separate component such as API Management, a web app or a SQL database. The aim was one layout for all ten: each directory deploys to a development, test or production subscription, with a separate state per environment. After the change, a local run looked like this:

```bash
terraform init -backend-config=../environments/dev.tfbackend
terraform plan -var='env=dev'
```

Why tell Terraform it is `dev` twice?

## Two decisions, made at different times

**Backend selection happens at `init`.** The *backend* is where Terraform keeps its *state*, the record of which real resources correspond to which blocks of code. With the `azurerm` backend, that is a blob in an Azure storage account. Terraform's documentation is explicit: "A backend block cannot refer to named values (like input variables, locals, or data source attributes)." The backend has to be known before Terraform can read the state, and the state comes before anything else. So the backend block stays deliberately incomplete:

```hcl
# backend.tf, identical in every environment
terraform {
  backend "azurerm" {
    key              = "apim.tfstate"
    use_azuread_auth = true
    use_oidc         = true
  }
}
```

This is a *partial configuration*. The missing arguments arrive at `init` from a file or from `-backend-config` flags:

```hcl
# environments/dev.tfbackend (not committed)
storage_account_name = "stdevexample001"
container_name       = "crdevexample"
subscription_id      = "00000000-0000-0000-0000-000000000001"
tenant_id            = "00000000-0000-0000-0000-00000000000a"
```

**Target selection happens at `plan`.** Once the state is loaded, an ordinary input variable picks the subscription and anything else that differs between environments:

```hcl
variable "env" {
  type = string
  validation {
    condition     = contains(["dev", "test", "prod"], var.env)
    error_message = "Environment must be one of: dev, test, prod."
  }
}

locals {
  env_config = {
    dev  = { subscription_id = "00000000-0000-0000-0000-000000000001" }
    test = { subscription_id = "00000000-0000-0000-0000-000000000002" }
    prod = { subscription_id = "00000000-0000-0000-0000-000000000003" }
  }
  subscription_id = local.env_config[var.env].subscription_id
}
```

The validation rejects a typo such as `-var='env=prd'`. It cannot check that the variable agrees with the backend, because the configuration cannot see which backend was used.

## When the two disagree

Terraform stores the backend settings from the last `init` in the `.terraform` directory and reuses them on every later command. Switching environments locally therefore needs a fresh `init`; Terraform refuses to proceed with changed backend arguments until told whether to move the existing state (`-migrate-state`) or simply point at the new location (`-reconfigure`):

```bash
terraform init -reconfigure -backend-config=../environments/prod.tfbackend
terraform plan -var='env=prod'
```

Forget the `init`, and `plan -var='env=prod'` compares production configuration with the development state. Choosing the right subscription does not rescue a run that reads the wrong state: the plan describes changes to the wrong set of resources. A fresh working directory per environment avoids inheriting yesterday's selection.

## Choose once in the pipeline

In GitHub Actions, a single `workflow_dispatch` input chose the environment, and both arguments came from it. The same input selected the GitHub *environment*, so the job also received that environment's own secrets:

{% raw %}
```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [dev, test, prod]

jobs:
  terraform:
    environment: ${{ inputs.environment }}
    steps:
      - run: |
          terraform init \
            -backend-config="storage_account_name=st${{ inputs.environment }}example001" \
            -backend-config="container_name=cr${{ inputs.environment }}example" \
            -backend-config="subscription_id=${{ secrets.AZURE_SUBSCRIPTION_ID }}" \
            -backend-config="tenant_id=${{ secrets.AZURE_TENANT_ID }}"
      - run: terraform plan -input=false -var="env=${{ inputs.environment }}" -out tfplan
```
{% endraw %}

The `.tfbackend` files never reach the repository, since they contain subscription and tenant IDs; the pipeline passes the same values as flags. One input, two derived arguments: there is no second place to type the wrong environment.

The next improvement I would make is to write the resolved state location and target subscription to the run summary. Those are the two facts to compare before reading a surprising plan.

## Why not workspaces?

Terraform *workspaces* keep several states under one backend configuration and select one with `terraform workspace select`, which would remove the duplicated argument. Here each environment had its own storage account and its own subscription, with separate credentials, and HashiCorp recommends other approaches "for complex deployments requiring separate credentials and access controls". Separate backend configurations keep that separation, at the cost of naming the environment twice.

## References

- HashiCorp, [Backend block configuration overview, including partial configuration](https://developer.hashicorp.com/terraform/language/backend)
- HashiCorp, [`azurerm` backend](https://developer.hashicorp.com/terraform/language/backend/azurerm)
- HashiCorp, [`terraform init`: backend initialisation, `-reconfigure` and `-migrate-state`](https://developer.hashicorp.com/terraform/cli/commands/init)
- HashiCorp, [Input variables: custom validation rules](https://developer.hashicorp.com/terraform/language/values/variables#custom-validation-rules)
- HashiCorp, [Workspaces: when not to use multiple workspaces](https://developer.hashicorp.com/terraform/cli/workspaces)
- GitHub, [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
