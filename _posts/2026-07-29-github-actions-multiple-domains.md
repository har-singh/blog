---
layout: post
title: "Passing a list of custom domains between GitHub Actions steps"
date: 2026-07-29 15:00
comments: true
categories: [git]
---

An app's deployment file listed two custom domains, but after a successful GitHub Actions run only the first was bound to the Azure Container App. The configuration was a list; the step that read it published a single value, and nothing complained about the entries it dropped. The fix was a multiline step output carrying every domain and a loop that binds each one. Testing the second domain then exposed a second assumption: the certificate lookup checked only a certificate's subject name, not its subject alternative names.

## The setup

Each app kept its deployment settings in a small YAML file in its own directory, read by a shared deployment workflow. Custom domains were already a list:

```yaml
custom_domains:
  - shop.example.com
  - orders.example.net
```

A Python script parsed the file and wrote each setting to `$GITHUB_OUTPUT`, the file through which a step publishes values for later steps. A later step passed the domain to a script that found a matching certificate in the Container Apps environment and called `az containerapp hostname bind`.

## Where the second domain went

The parser's comment said it all: *first entry of custom_domains (single domain for now)*.

```python
domains = cfg.get("custom_domains", [])
out.write(f"custom_domain={domains[0] if domains else ''}\n")
```

The binding step read one `DOMAIN` and bound one domain. The run went green. The second domain was not mentioned anywhere, so the only sign of the problem was a hostname that did not answer.

The YAML file could describe several domains; the step output, the environment variable and the binding script were each built for one. The data changed shape at the boundary between the parser and the workflow, and that is where it lost entries.

## A multiline step output

A plain `name=value` line in `$GITHUB_OUTPUT` cannot hold a newline. For several lines, GitHub Actions accepts a heredoc-style block: `name<<DELIMITER`, the value's lines, then the delimiter on a line of its own. The parser now writes both the old single value, still used by the run summary, and the full list (shown with a delimiter no host name can contain):

```python
out.write(f"custom_domain={domains[0] if domains else ''}\n")
out.write("custom_domains<<END_DOMAINS\n")
for d in domains:
    out.write(f"{d}\n")
out.write("END_DOMAINS\n")
```

GitHub's documentation warns that the delimiter must never appear on a line of its own within the value, and that completely arbitrary text belongs in a file instead. A list of hostnames is not arbitrary: host names may contain only letters, digits, hyphens and dots, so a delimiter with an underscore cannot collide with one.

The binding step reads the output through an environment variable and calls the script once per line:

{% raw %}
```yaml
- name: Bind custom domains
  env:
    DOMAINS: ${{ steps.app.outputs.custom_domains }}
  run: |
    while IFS= read -r domain; do
      [[ -z "$domain" ]] && continue
      DOMAIN="$domain" python3 bind_domain.py
    done <<< "$DOMAINS"
```
{% endraw %}

`IFS=` and `-r` keep each line exactly as written, and the empty-line check skips the trailing newline. The binding script did not change: it still handles one domain, and the loop supplies them.

## The certificate lookup

With both domains reaching the script, the second produced *No matching cert found — bind manually once cert is provisioned.* A certificate for it did exist in the environment. Its **subject name** (the certificate's primary name, often called the CN) was a different host; the second domain appeared only among its **subject alternative names** (SANs), the list of further names the certificate is valid for.

The lookup built two candidates, the domain itself and a wildcard for its parent, and compared them with the subject name alone. It now collects every name on the certificate:

```python
domain_parts = domain.split(".")
candidates = {domain, f"*.{'.'.join(domain_parts[1:])}"}

def cert_matches(cert):
    props = cert.get("properties", {})
    names = {props.get("subjectName", "")}
    names.update(props.get("subjectAlternativeNames") or [])
    return bool(names & candidates)
```

For `orders.example.net` the candidates are `orders.example.net` and `*.example.net`. A certificate with subject name `www.example.net` and SANs `www.example.net, orders.example.net` now matches. Modern TLS clients check the SAN list rather than the subject name, so matching on SANs mirrors how the browser will judge the certificate. The wildcard candidate covers one label only: `*.example.net` does not cover `a.b.example.net`.

## What a green run does not show

The "no matching cert" path writes a line to the run summary and exits successfully, by design: a certificate may not be issued yet when an app is first deployed. That also means a green run does not prove every domain is bound. The summary is the place to check, one line per domain.

The list survived YAML parsing and became a single string at the step output. A deployment with two entries, checked domain by domain in the summary, shows that kind of loss on the first run.

## References

- GitHub Docs, [Workflow commands: setting an output parameter](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions#setting-an-output-parameter) and [multiline strings](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions#multiline-strings)
- Microsoft Learn, [Custom domain names and certificates in Azure Container Apps](https://learn.microsoft.com/azure/container-apps/custom-domains-certificates)
- Microsoft Learn, [`az containerapp hostname bind`](https://learn.microsoft.com/cli/azure/containerapp/hostname#az-containerapp-hostname-bind) and [`az containerapp env certificate list`](https://learn.microsoft.com/cli/azure/containerapp/env/certificate#az-containerapp-env-certificate-list)
- IETF, [RFC 1123, section 2.1: host name syntax](https://www.rfc-editor.org/rfc/rfc1123.html)
- IETF, [RFC 6125: service identity in TLS certificates](https://www.rfc-editor.org/rfc/rfc6125.html), including wildcard matching
