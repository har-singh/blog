---
layout: post
title: "Deploying an Azure Container App with Bicep instead of create-or-update scripts"
date: 2026-05-15 12:00
comments: true
categories: [azure]
---

A shared GitHub Actions workflow deployed several Azure Container Apps with the Azure CLI. Because `az containerapp create` and `az containerapp update` take different arguments, the script first asked whether the app existed and then took one of two branches, and the two branches had drifted apart. Replacing both with one Bicep resource handed the create-or-update decision to Azure Resource Manager (ARM) and left one place that describes what each app should look like. The workflows that called the shared one did not change.

## The setup

A platform team ran the Container Apps environment, the container registry and the managed identity used to pull images. Application repositories built an image and deployed it into that environment through a reusable workflow, a single workflow file that each app's own workflow calls with its own inputs: app name, image tag, CPU, memory, replica limits, target port, secrets and environment variables.

The deployment step had grown to about 80 lines of Bash. In outline:

```bash
EXISTS=$(az containerapp show --name "$APP" --resource-group "$RG" \
  --query name -o tsv 2>/dev/null || true)

if [[ -z "$EXISTS" ]]; then
  az containerapp create --name "$APP" ... \
    --min-replicas "$MIN" --max-replicas "$MAX" \
    --cpu "$CPU" --memory "$MEMORY" \
    --target-port "$PORT" ...
else
  az containerapp identity assign ...
  az containerapp registry set ...
  az containerapp secret set ...
  az containerapp update --name "$APP" ... \
    --image "$IMAGE" --set-env-vars "${ENV_ARGS[@]}"
fi
```

A second step then set ingress IP restrictions with one `az containerapp ingress access-restriction set` call per address range, on every run.

## Where the two branches disagreed

Read side by side, the branches did not describe the same app. The create branch set CPU, memory, replica limits and the target port. The update branch set the image, the revision suffix and environment variables, and re-applied identity, registry and secrets. A change to an existing app's CPU or replica count in its caller workflow was accepted, the run went green, and the running app kept its old values. Only a newly created app would have picked them up.

Nothing was wrong with any individual command. The fault was structural: with two paths, every new setting has to be added twice, and the script gives no warning when it is added once.

## One resource definition

Bicep is a declarative language that compiles to ARM templates. A template describes the resource as it should be; ARM creates it if it is missing and updates it if it exists. That removes the existence check entirely. The template declared the identity, registry, ingress with its IP rules, secrets, environment variables, CPU, memory and scale in one resource:

```bicep
resource containerApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: { '${pullIdentityId}': {} }
  }
  properties: {
    managedEnvironmentId: acaEnvironmentId
    configuration: {
      registries: [ { server: acrLoginServer, identity: pullIdentityId } ]
      secrets: parsedSecrets
      ingress: {
        external: true
        targetPort: targetPort
        ipSecurityRestrictions: [
          { name: 'allow-office', ipAddressRange: '198.51.100.0/24', action: 'Allow' }
        ]
      }
    }
    template: {
      containers: [ {
        name: appName
        image: image
        resources: { cpu: json(cpu), memory: memory }
        env: parsedEnvVars
      } ]
      scale: { minReplicas: minReplicas, maxReplicas: maxReplicas }
    }
  }
}
```

The workflow step became a single deployment:

```bash
az deployment group create \
  --resource-group "$RG" \
  --template-file container-app.bicep \
  --parameters @deploy-params.json
```

## Keeping the callers unchanged

The calling workflows passed secrets and environment variables as newline-separated `NAME=value` strings, and extra address ranges as a comma-separated list. Rather than change that interface, a short Python script turned those inputs into an ARM parameters file, a JSON document with one entry per template parameter. That kept the Bash array handling out of the workflow and meant no application repository needed an edit.

The division of work ended up as:

| Responsibility | Where it lives |
|---|---|
| Build and push the image | Caller workflow |
| Turn workflow inputs into template parameters | Python in the shared workflow |
| Describe identity, registry, ingress, scale and containers | Bicep |
| Decide between create and update | ARM |
| Bind a custom domain to a certificate | A separate CLI step after deployment |

The shared workflow went from about 380 lines to about 285. Deployments of three apps from the feature branch succeeded on the day of the change, and the first deployment from `main` after the merge did too.

## What the template now owns

An ARM deployment applies the resource's complete definition. Incremental mode, the default, protects other *resources* in the resource group, not other *properties* of a resource in the template: a property left out of the template is typically reset to its default, not preserved. Anything set by hand in the portal, or by a later CLI command, is at risk on the next deployment unless the template declares it too. Custom domain binding stayed a CLI step that runs after every deployment for that reason.

Some behaviour also stayed outside the template. The old script deleted and recreated an app left in a `Failed` provisioning state; that check stayed as its own step before the deployment rather than being assumed away.

Two tests are worth running before trusting the template with the next release: deploy the same image and configuration twice and confirm nothing changes, then change one value, such as the minimum replica count, and confirm the running app reflects it. The second is the test the old update branch would have failed.

## References

- Microsoft Learn, [What is Bicep?](https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview)
- Microsoft Learn, [`Microsoft.App/containerApps` template reference](https://learn.microsoft.com/azure/templates/microsoft.app/containerapps)
- Microsoft Learn, [ARM deployment modes](https://learn.microsoft.com/azure/azure-resource-manager/templates/deployment-modes), including "Redeploying an existing resource replaces its configuration"
- Microsoft Learn, [`az containerapp` CLI reference](https://learn.microsoft.com/cli/azure/containerapp)
- Microsoft Learn, [`az deployment group create`](https://learn.microsoft.com/cli/azure/deployment/group#az-deployment-group-create)
- GitHub Docs, [Reusing workflows](https://docs.github.com/actions/using-workflows/reusing-workflows)
