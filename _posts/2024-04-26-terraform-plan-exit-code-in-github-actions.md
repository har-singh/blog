---
layout: post
title: "Terraform plan in GitHub Actions: exit code 2 can be good news"
date: 2024-04-26 12:00
author: har-singh
comments: true
categories: [git]
---

I wanted the GitHub Actions summary to tell me whether Terraform had anything to change. A successful `terraform plan` on its own doesn't answer that.

With `-detailed-exitcode` there are three results:

| Exit code | Meaning |
|---|---|
| 0 | Plan succeeded, no changes |
| 1 | Error |
| 2 | Plan succeeded, changes present |

The catch is that a Bash step running with `-e` can stop at the very line whose exit code I want to inspect.

## Capture the result straight away

Here's a small version for a Bash step with Terraform already initialised:

```bash
result=0
terraform plan -input=false -detailed-exitcode || result=$?

case "$result" in
  0) message="No changes" ;;
  2) message="Changes to review" ;;
  *) echo "Plan failed ($result)" >> "$GITHUB_STEP_SUMMARY"
     exit "$result" ;;
esac

echo "$message" >> "$GITHUB_STEP_SUMMARY"
```

This handles the non-zero status locally. I don't need to turn off error handling for the rest of the script.

One detail worth checking if you use `setup-terraform`: I used `terraform_wrapper: false` so the shell received Terraform's own exit status. A green job now means a valid plan, not necessarily an empty one.
