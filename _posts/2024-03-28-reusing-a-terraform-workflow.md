---
layout: post
title: "Reusing one Terraform workflow from several GitHub Actions entry points"
date: 2024-03-28 12:00
comments: true
categories: [git]
---
{% raw %}
Seven GitHub Actions workflows deployed seven parts of an Azure platform with Terraform, and each repeated the same sixty lines: sign in to Azure, check out, install Terraform, `init`, `fmt`, `plan`, `apply`. Turning the shared steps into a **reusable workflow**, one that other workflows call as a job, shrank each of the seven to about twenty lines while keeping its own name and **Run workflow** button. Every change to how Terraform runs now has one place to go.

## Seven names, one procedure

The platform is split into separate Terraform root modules, one per area: connectivity, identity, management, DNS and so on. Each has its own workflow so that an operator can find "Connectivity deployment" in the Actions list, start it by hand and see that deployment's run history on its own.

The workflows differed in three values: the working directory, the secret holding the target subscription ID and the runner. Everything else was copied, so a new action version or an extra Terraform step meant seven matching edits, and a missed one left the copies quietly different.

The distinction that sorted this out is between **what starts the work** and **how the work runs**. The name, trigger and button belong to the first; the Terraform steps to the second.

## The called workflow declares its interface

A workflow becomes callable with the `workflow_call` trigger. Its inputs are its interface:

```yaml
name: Terraform deployment

on:
  workflow_call:
    inputs:
      directory:
        type: string
        required: true
      apply:
        type: boolean
        default: false
  workflow_dispatch:
    inputs:
      directory:
        type: choice
        options: [Connectivity, Identity, Management, DNS]
      apply:
        type: boolean
        default: false

permissions:
  id-token: write
  contents: read
```

Keeping `workflow_dispatch` as well lets the same workflow run directly, with a drop-down of deployments.

The first job turns the directory name into the three values that used to differ, from a small JSON table:

```bash
echo '{
  "Connectivity": {"path": "platform/connectivity", "subid": "AZURE_SUB_CONNECTIVITY", "runs_on": "ubuntu-latest"},
  "Identity":     {"path": "platform/identity",     "subid": "AZURE_SUB_IDENTITY",     "runs_on": "self-hosted"}
}' > platforms.json

pick() { jq -r --arg d "${{ inputs.directory }}" ".[\$d].$1" platforms.json; }
echo "WORKING_DIRECTORY=$(pick path)" >> "$GITHUB_OUTPUT"
echo "SUBSCRIPTION_SECRET=$(pick subid)" >> "$GITHUB_OUTPUT"
echo "RUNS_ON=$(pick runs_on)" >> "$GITHUB_OUTPUT"
```

The Terraform job then uses those outputs for `runs-on` and `working-directory`, and reads the subscription ID with an index rather than a fixed name, `${{ secrets[needs.config.outputs.SUBSCRIPTION_SECRET] }}`. The table stores secret *names*, never values.

The last step applies only when asked:

```yaml
      - name: Terraform plan
        run: terraform plan -input=false -out tfplan

      - name: Terraform apply
        if: inputs.apply
        run: terraform apply -input=false tfplan
```

With `apply` defaulting to `false`, every run plans and an apply needs a deliberate tick in the form.

## The caller keeps its name

Each of the seven workflows is now a thin caller:

```yaml
name: Connectivity deployment

on:
  workflow_dispatch:
    inputs:
      apply:
        description: Terraform apply
        type: boolean
        default: false

jobs:
  terraform:
    uses: ./.github/workflows/terraform.yml
    secrets: inherit
    with:
      directory: Connectivity
      apply: ${{ inputs.apply }}
```

Three details are easy to get wrong:

- **`uses` replaces the job body.** It sits at job level, where `runs-on` and `steps` would otherwise go, not inside `steps` like an action. A job that calls a workflow cannot have steps of its own.
- **Secrets are not passed by default.** Without `secrets: inherit`, or each secret passed by name, the called workflow sees empty values. `inherit` suits a workflow in the same repository; for a workflow shared across repositories, naming the secrets keeps the contract explicit.
- **The caller cannot set `environment`.** A deployment environment, with its protection rules and secrets, is set on the job inside the called workflow.

## What changed and what did not

In the change, each platform workflow went from about sixty lines to about twenty, and the called workflow gained an entry in its table for each new deployment. The same `apply` switch was added to the landing zone workflows, which are generated from a template; those remained full copies, so reusing the called workflow there is a separate step.

The caller still decides when a deployment starts and what it is called; the called workflow decides how Terraform runs. The next change to the Terraform steps is one edit.
{% endraw %}
## References

- GitHub, [Reusing workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- GitHub, [Workflow syntax: `jobs.<job_id>.uses`](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#jobsjob_iduses)
- GitHub, [Workflow syntax: `on.workflow_dispatch.inputs`](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions#onworkflow_dispatchinputs)
- GitHub, [Contexts: the `secrets` context](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/accessing-contextual-information-about-workflow-runs#secrets-context)
