---
layout: post
title: "Reporting Terraform plan changes in GitHub Actions"
date: 2024-04-26 12:00
comments: true
categories: [git]
---

A GitHub Actions run of `terraform plan` gets a green tick whether the plan proposes forty changes or none. With `-detailed-exitcode`, the plan's exit code says which: 0 for no changes, 2 for changes, 1 for an error. A few lines of Bash turn that code into one sentence on the run's summary page, once two defaults that hide the code are changed.

## Why the green tick is not enough

The tick certifies only that the plan *ran*. To learn whether the infrastructure has **drifted**, meaning whether reality has moved away from the code, someone must open the log and find a line such as `Plan: 3 to add, 0 to change, 1 to destroy`. On a quiet day that is a pointless scroll; on a busy day it is easy to skip. A reviewer needs one of three sentences instead: **no changes**, **changes to review** or **the plan failed**.

## Three outcomes in one number

With `-detailed-exitcode`, `terraform plan` encodes its result in the exit status:

| Exit code | Meaning |
|---|---|
| 0 | Plan succeeded, no changes |
| 1 | Error |
| 2 | Plan succeeded, changes present |

GitHub Actions gives every step a file, `$GITHUB_STEP_SUMMARY`; Markdown appended to it appears on the run's summary page.

## Two defaults that hide the code

**`bash -e`.** GitHub Actions runs `bash` steps with *errexit*, so any non-zero status ends the step at once. Exit code 2, success with changes, ends the step before the next line can read `$?`. Wrapping the plan in `set +e … set -e` lets the script inspect the code.

**The `setup-terraform` wrapper.** By default, `hashicorp/setup-terraform` wraps the `terraform` binary in a small Node.js script. The wrapper exposes stdout, stderr and the exit code as step outputs, and decides the step's result itself: 0 and 2 count as success, anything else as failure. The shell sees the wrapper's verdict, not Terraform's code. Switching the wrapper off restores the raw code:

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

The `exit "$code"` in the last branch is the easiest line to omit and the costliest to forget. After `set +e`, error handling belongs to the script: without an explicit exit, a plan that fails with a syntax error writes "Plan failed" to the summary and the step still finishes green. Test the error path as deliberately as the other two, for example by breaking a variable name on a branch and confirming the run turns red.

The final line publishes the code as a step output. Given `id: plan`, a later step can run `apply` only when there is something to apply, with `if: steps.plan.outputs.tfplan_exit_code == '2'`; an empty plan (code 0) skips it.

With the step in place, the green tick means *the plan is valid*, and whether anything will change is on the summary page, without reading the log.

## References

- HashiCorp, [`terraform plan`: `-detailed-exitcode`](https://developer.hashicorp.com/terraform/cli/commands/plan#detailed-exitcode)
- HashiCorp, [`setup-terraform` inputs and wrapper](https://github.com/hashicorp/setup-terraform#inputs)
- GitHub, [Adding a job summary](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions#adding-a-job-summary)
- GitHub, [Exit codes and error action preference](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions#exit-codes-and-error-action-preference)
