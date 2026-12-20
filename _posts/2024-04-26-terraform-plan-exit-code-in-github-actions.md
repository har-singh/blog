---
layout: post
title: "Terraform plan in GitHub Actions: exit code 2 can be good news"
date: 2024-04-26 12:00
author: har-singh
comments: true
categories: [git]
---

In 2024 our Azure infrastructure was deployed by GitHub Actions workflows that ran `terraform plan` and then, if requested, `terraform apply`. Every run finished with the same green tick. To find out whether a plan would change anything, someone had to open the log and scroll to `Plan: 3 to add, 0 to change, 1 to destroy`. Few people did, especially on the many runs where nothing had changed.

I wanted the run's summary page to say, in one line, which of three things had happened: **no changes**, **changes to review**, or **the plan failed**. This post shows how I did that, the two traps I hit, and the version we still use.

## The exit code already knows

`terraform plan` can report the result in its exit code when you add `-detailed-exitcode`:

| Exit code | Meaning |
|---|---|
| 0 | Plan succeeded, no changes |
| 1 | Error |
| 2 | Plan succeeded, changes present |

GitHub Actions gives each step a file, `$GITHUB_STEP_SUMMARY`. Markdown appended to it appears on the run's summary page. So the step only has to map the exit code to a sentence and append it to the file.

## Trap 1: the step stops before you can read the code

GitHub Actions runs `bash` steps with `-e`, so any non-zero exit code ends the step at once. Exit code 2, which means *success, with changes*, therefore stops the step before the next line can read `$?`. The first version turned this behaviour off with `set +e` and then read `$?`.

## Trap 2: the wrapper hides the code

`hashicorp/setup-terraform` installs a wrapper around the `terraform` binary by default. The wrapper is a small Node.js script that captures stdout, stderr and the exit code as step outputs. It also decides how the step ends. It treats 0 and 2 as success and fails the step on anything else. With the wrapper in place, the shell never sees Terraform's own exit code. To get it back, I turned the wrapper off:

```yaml
- uses: hashicorp/setup-terraform@v3
  with:
    terraform_wrapper: false
```

## The bug in the first version

The first version, merged on 26 April 2024, wrote the right sentence for every code. However, `set +e` meant the step **succeeded even when the plan failed**. It wrote "Error occurred" to the summary and then carried on, so the run still showed a green tick. A week later we fixed it by exiting with Terraform's code on anything other than 0 or 2:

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

The last line passes the result to later steps. For example, if the step has `id: plan`, a later step can skip `apply` when there is nothing to apply, using `if: steps.plan.outputs.tfplan_exit_code == '2'`.

## What I learnt

- **Green no longer means "nothing changed".** It means "the plan is valid". The summary page says whether anything changed, without opening the log.
- **When you take over error handling, test the error path.** `set +e` stops Bash from failing the step on error, so the script must do it. I had tested exit codes 0 and 2, but not 1.
- **Read what your setup actions install.** One default (`terraform_wrapper: true`) changed the meaning of `$?` without any warning.

The idea lasted. By 2026 the same step also wrote a table of resource changes for each plan to the summary, built from `terraform show -json`.

## References

- HashiCorp, [`terraform plan` `-detailed-exitcode`](https://developer.hashicorp.com/terraform/cli/commands/plan#detailed-exitcode)
- HashiCorp, [`setup-terraform` and its wrapper](https://github.com/hashicorp/setup-terraform#inputs)
- GitHub, [Adding a job summary](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions#adding-a-job-summary)
- GitHub, [Default shell options for `bash` steps](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions#exit-codes-and-error-action-preference)
