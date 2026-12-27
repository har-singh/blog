---
layout: post
title: "GitHub Actions OIDC to Azure: matching the environment subject"
date: 2025-12-02 12:00
comments: true
categories: [azure]
---
{% raw %}
A repository needed to deploy to Azure from GitHub Actions without a stored secret, so it was given a federated identity credential on an existing app registration. The credential's subject read `repo:example-org/webapp:dev`; a job that uses the `dev` environment presents `repo:example-org/webapp:environment:dev`. Microsoft Entra ID compares the two as exact strings, so no Azure role could make that sign-in work. The fix was one string in Terraform: the missing `environment:` segment.

## How the sign-in works

**OpenID Connect (OIDC)** lets a workflow job prove who it is with a short-lived token instead of a client secret. The job asks GitHub for a signed JSON Web Token describing the run. Entra ID, Microsoft's identity service, exchanges it for an Azure access token only if an app registration holds a **federated identity credential** whose issuer, audience and subject all match the token's claims. Microsoft calls this workload identity federation.

The **subject** (`sub` claim) is the part that identifies the workload. GitHub builds it from the repository and *one* of the following, in order of precedence:

| The job… | Subject |
|---|---|
| references an environment | `repo:example-org/webapp:environment:dev` |
| runs for a `pull_request` event | `repo:example-org/webapp:pull_request` |
| runs on a branch | `repo:example-org/webapp:ref:refs/heads/main` |
| runs on a tag | `repo:example-org/webapp:ref:refs/tags/v1.0` |

The first row wins whenever it applies. A job started from `main` with `environment: dev` presents the environment subject, not the branch one; a credential written for `ref:refs/heads/main` will not match it. The words `environment`, `ref` and `pull_request` are part of the format, not decoration.

## The credential in Terraform

Most credentials on the platform come from a shared module that builds the subject from a repository name and an environment name, so the format is written once:

```hcl
resource "azuread_application_federated_identity_credential" "github" {
  for_each       = toset(var.repositories)
  application_id = azuread_application.app.id
  display_name   = each.key
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://token.actions.githubusercontent.com"
  subject        = "repo:example-org/${each.key}:environment:${var.environment}"
}
```

This repository's credential was written by hand, outside the module, and that is where the segment went missing:

```diff
 resource "azuread_application_federated_identity_credential" "webapp" {
   application_id = "/applications/00000000-0000-0000-0000-000000000000"
   display_name   = "webapp-dev"
   audiences      = ["api://AzureADTokenExchange"]
   issuer         = "https://token.actions.githubusercontent.com"
-  subject        = "repo:example-org/webapp:dev"
+  subject        = "repo:example-org/webapp:environment:dev"
 }
```

The hand-written resource had already tripped over a second detail. In current versions of the `azuread` provider, `application_id` is the application's *resource ID*, `/applications/<object ID>`. A bare GUID is rejected with an error about the ID needing two segments. The GUID in that path is the application's object ID, not its client (application) ID and not the object ID of its service principal: one app registration has all three.

The matching workflow job names the environment, and needs permission to request the token:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
```

When the job is inside a reusable workflow, the environment is set on the job in the called workflow; the caller's job cannot set one. The subject still names the calling repository.

## Sign-in and authorisation are separate checks

A deployment identity has to pass two independent tests, and a failure in one says nothing about the other:

- **Sign-in:** do the token's issuer, audience and subject match a federated credential on the app registration? This is decided in Entra ID before Azure is involved.
- **Authorisation:** once signed in, does the service principal hold a role, such as Contributor, at the scope of the resources it changes? This is Azure role-based access control (RBAC).

Granting another Azure role cannot fix a subject mismatch, because the job never obtains a token to use it with. Equally, a successful `azure/login` step proves only the first test; the first `terraform plan` or `az` command that touches a resource tests the second.

When sign-in fails, compare the credential's subject with the one the job presents, character by character: environment name (including case), repository owner and name, and the fixed words between the colons.
{% endraw %}
## References

- GitHub, [OpenID Connect reference: example subject claims](https://docs.github.com/en/actions/reference/security/oidc)
- GitHub, [Using OpenID Connect with reusable workflows](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/using-openid-connect-with-reusable-workflows)
- Microsoft Learn, [Configure an app to trust an external identity provider](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust)
- Microsoft Learn, [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- Microsoft Learn, [Use GitHub Actions to connect to Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)
- Terraform Registry, [`azuread_application_federated_identity_credential`](https://registry.terraform.io/providers/hashicorp/azuread/latest/docs/resources/application_federated_identity_credential)
