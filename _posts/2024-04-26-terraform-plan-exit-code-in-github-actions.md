---
layout: post
title: "Terraform plan in GitHub Actions: exit code 2 can be good news"
date: 2024-04-26 12:00
author: har-singh
comments: true
categories: [git]
---

A deployment workflow that runs `terraform plan` ends with a green tick whether the plan proposes forty changes or none. The tick certifies only that the plan *ran*. To learn whether the infrastructure has **drifted**, meaning whether reality has moved away from the code, someone has to open the log and find the line `Plan: 3 to add, 0 to change, 1 to destroy`. On a quiet day that is a pointless scroll, and on a busy day it is easy to skip.

What a reviewer needs is one sentence on the run's summary page: **no changes**, **changes to review**, or **the plan failed**. Terraform already computes that sentence. It only needs to be read.

## Three outcomes in one number

With `-detailed-exitcode`, `terraform plan` encodes its result in the process exit status:

| Exit code | Meaning |
|---|---|
| 0 | Plan succeeded, no changes |
| 1 | Error |
| 2 | Plan succeeded, changes present |

GitHub Actions gives every step a file, `$GITHUB_STEP_SUMMARY`. Markdown appended to it appears on the run's summary page. Mapping the code to a sentence is a few lines of Bash. Two defaults stand in the way.

## Two defaults that swallow the code

**`bash -e`.** GitHub Actions runs `bash` steps with *errexit*, so any non-zero status ends the step at once. Exit code 2, *success with changes*, therefore kills the step before the next line can read `$?`. Wrapping the plan in `set +e … set -e` lets the script inspect the code.

**The `setup-terraform` wrapper.** By default, `hashicorp/setup-terraform` puts a small Node.js wrapper around the `terraform` binary. The wrapper exposes stdout, stderr and the exit code as step outputs, and it also decides the step's fate: 0 and 2 count as success, anything else as failure. The shell sees the wrapper's verdict, not Terraform's own code. Switching the wrapper off restores the raw code:

```yaml
- uses: hashicorp/setup-terraform@v3
  with:
    terraform_wrapper: false
```

## The step

```bash
set +e
terraform plan -input=false -out tfplan -detailed-exitcode
code=$?
set -e

case "$code" in
  0) echo "✔️ No changes. Infrastructure matches the configuration." >> "$GITHUB_STEP_SUMMARY" ;;
  2) echo "❌ Changes required. Review the plan before applying." >> "$GITHUB_STEP_SUMMARY" ;;
  *) echo "Plan failed (exit code $code)." >> "$GITHUB_STEP_SUMMARY"
     exit "$code" ;;
esac

echo "tfplan_exit_code=$code" >> "$GITHUB_OUTPUT"
```

The `exit "$code"` in the last branch is the line that is easiest to omit and most costly to forget. `set +e` hands error handling to the script. Without an explicit exit, a plan that fails with a syntax error writes "Plan failed" to the summary and the step still finishes green, which is worse than the problem this step set out to solve. Test the error path as deliberately as the two happy paths: for example, break a variable name on a branch and confirm the run turns red.

The final line publishes the code as a step output. Given `id: plan`, a later step can run `apply` only when there is something to apply, using `if: steps.plan.outputs.tfplan_exit_code == '2'`; an empty plan (code 0) skips it.

## What changes

The green tick now means something narrower and more honest: *the plan is valid*. Whether anything will change appears one click away, without reading the log. The broader rule is to read what a setup action installs. One default, `terraform_wrapper: true`, quietly changes what `$?` means. When a script takes error handling over from the shell, it inherits the shell's duty to fail loudly.

## References

- HashiCorp, [`terraform plan`: `-detailed-exitcode`](https://developer.hashicorp.com/terraform/cli/commands/plan#detailed-exitcode)
- HashiCorp, [`setup-terraform` inputs and wrapper](https://github.com/hashicorp/setup-terraform#inputs)
- GitHub, [Adding a job summary](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions#adding-a-job-summary)
- GitHub, [Exit codes and error action preference](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions#exit-codes-and-error-action-preference)
