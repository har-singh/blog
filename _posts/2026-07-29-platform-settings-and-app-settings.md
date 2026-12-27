---
layout: post
title: "Separating platform and application configuration for Azure Container Apps"
date: 2026-07-29 11:00
comments: true
categories: [azure]
---

Application deployments into a shared Azure Container Apps environment need two kinds of settings: facts about the platform, such as the environment, registry and pull identity, and choices about the app, such as CPU, replicas and custom domains. They had been mixed together, with a copy of the platform facts committed beside every app. Splitting them by owner fixed that: the platform's Terraform now publishes one YAML document to Azure Blob Storage, each app keeps a small settings file of its own, and the deployment workflow reads both at run time. The cost is a new run-time dependency on that published document.

## Two owners, one file

A platform team ran the Container Apps environment, the container registry and the managed identity used to pull images. Application repositories built and deployed apps into it through a shared, reusable GitHub Actions workflow.

The platform's pipeline produced its facts as a YAML file with this header:

```yaml
# Copy this file into your prototype repo and commit it.
# Re-generate whenever the platform stack is re-applied.
```

Each app directory held its own copy. App-specific settings, meanwhile, were inputs to the shared workflow, passed by every app's caller workflow. That arrangement had three costs:

- **Copies drift.** A re-applied platform stack meant updating every copy by hand.
- **The input list only grows.** Each new feature, such as authentication or extra allowed address ranges, added an input to the shared workflow and a line to every caller.
- **App owners edit the wrong file.** Adding a domain meant editing workflow YAML rather than the app's own settings.

A useful dividing line was who changes a value, and who notices first when it is wrong:

| Platform facts | Application settings |
|---|---|
| Resource group, environment name and ID | CPU and memory |
| Registry login server | Minimum and maximum replicas |
| Pull identity and its client ID | Custom domains |
| Key Vault name | Authentication app registration |
| Changes when the platform is re-applied | Changes with the app |

## Publishing the platform facts

The platform's Terraform already knew every value, so it now writes the document itself. `yamlencode` turns a Terraform object into YAML, and `azurerm_storage_blob` uploads the string directly, with no local file or pipeline artefact:

```hcl
locals {
  platform_config = {
    resource_group_name  = azurerm_resource_group.main.name
    aca_environment_id   = azurerm_container_app_environment.main.id
    acr_login_server     = azurerm_container_registry.main.login_server
    aca_pull_identity_id = azurerm_user_assigned_identity.pull.id
  }
}

resource "azurerm_storage_blob" "platform_config" {
  name                   = "platform.yml"
  storage_container_id   = azurerm_storage_container.platform.id
  type                   = "Block"
  source_content         = yamlencode(local.platform_config)
  content_type           = "application/x-yaml"
  depends_on             = [azurerm_role_assignment.pipeline_blob_writer]
}
```

The storage account has shared-key access disabled, so every read and write is authorised through Microsoft Entra ID. The platform pipeline's identity holds the *Storage Blob Data Contributor* role on the account; `depends_on` makes Terraform create that role assignment before it writes the blob, because a data-plane write fails without it.

## Reading both at deploy time

Each app's directory now holds `deploy.dev.yml`, one file per environment:

```yaml
cpu: "0.25"
memory: "0.5Gi"
max_replicas: 2
custom_domains:
  - shop.example.com
```

The shared workflow signs in to Azure with OpenID Connect (OIDC), a federated credential that lets the GitHub Actions run obtain a short-lived Azure token without a stored secret. It then downloads the platform document with that identity:

```bash
az storage blob download \
  --account-name stplatformexample \
  --container-name platform \
  --name platform.yml \
  --file platform.yml \
  --auth-mode login
```

`--auth-mode login` uses the signed-in identity rather than an account key. Two small scripts parse the two files and publish their values as step outputs, and the rest of the deployment uses them as before. The per-app inputs disappeared from every caller workflow, and the platform copies were deleted from six app directories.

## The trade-off

The deployment now depends on the published document at run time: if the blob is missing, unreadable or changes shape, every app's deployment fails. The first compatibility issue appeared at once. `yamlencode` quotes keys and string values (`"acr_login_server": "..."`), while the hand-copied files had used plain keys, so the workflow's small hand-written parser had to learn to strip quotes. A schema change on the platform side is now a change to a contract that every app consumes, and is worth treating as one.

Re-running an old application commit is also no longer quite the same deployment: it combines yesterday's app settings with today's platform document. The workflow did not record which version of the document a run used. Enabling blob versioning on the container, and writing the blob's version ID or ETag to the run summary, would make that traceable.

## References

- HashiCorp, [`yamlencode` function](https://developer.hashicorp.com/terraform/language/functions/yamlencode)
- Terraform Registry, [`azurerm_storage_blob`](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/storage_blob)
- Microsoft Learn, [Authorise access to blobs using Microsoft Entra ID](https://learn.microsoft.com/azure/storage/blobs/authorize-access-azure-active-directory) and [Assign an Azure role for access to blob data](https://learn.microsoft.com/azure/storage/blobs/assign-azure-role-data-access)
- Microsoft Learn, [`az storage blob download`](https://learn.microsoft.com/cli/azure/storage/blob#az-storage-blob-download)
- GitHub Docs, [Configuring OpenID Connect in Azure](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure)
- Microsoft Learn, [Blob versioning](https://learn.microsoft.com/azure/storage/blobs/versioning-overview)
