---
layout: post
title: "GitHub Actions: what happened to the second custom domain?"
date: 2026-07-29 15:00
author: har-singh
comments: true
categories: [git]
---

The first custom domain was configured correctly. The second was in the YAML file but didn't get picked up.

It was a useful reminder to check the shape of the data at every step. The configuration could describe several domains, while the deployment step expected one.

## Passing several lines to the next step

For a list of validated hostnames, GitHub Actions supports a multiline step output. Here's the producer side in Bash, in a step with `id: settings`:

```bash
{
  echo 'domains<<END_DOMAINS'
  echo 'shop.example.com'
  echo 'orders.example.com'
  echo 'END_DOMAINS'
} >> "$GITHUB_OUTPUT"
```

In the next step I'd pass the `domains` output through an environment variable called `DOMAINS` and read it a line at a time:

```bash
while IFS= read -r domain; do
  [ -n "$domain" ] || continue
  printf 'Domain: %s\n' "$domain"
done <<< "$DOMAINS"
```

A hostname can't contain the underscore in that delimiter under the hostname rules used here. For arbitrary text I'd use a file instead.

The summary can show a primary domain. The deployment needs the entire list.
