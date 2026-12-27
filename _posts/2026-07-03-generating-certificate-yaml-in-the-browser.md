---
layout: post
title: "Generating certificate automation YAML in a static web page"
date: 2026-07-03 12:00
comments: true
categories: [f5]
---

Certificate automation for F5 BIG-IP load balancers reads one YAML file per certificate, and the files were produced by a Python script from a CSV export. Preparing a single new certificate needs only a handful of inputs, so I had a static web page built that renders the same YAML in the browser: no server, no build step, nothing to install. The work was less in the page than in matching the Python output exactly, including the cases where a field is left blank, because YAML gives a blank value a meaning of its own.

## The situation

The automation requests certificates from a certificate authority over ACME and installs them on BIG-IP devices. Each certificate has a YAML file naming the common name (CN), the subject alternative names (SANs), the devices, the partition, the client SSL profile to attach the certificate to and the virtual servers involved. Existing files had been generated in bulk: a Python script read a CSV of current certificates and filled a Jinja2 template, one file per row.

For a new certificate there is no CSV row. Writing the file by hand invites indentation errors and drift from the template; running the script means creating a one-line CSV first. A form that asks for the five things that vary and fills in the rest from defaults is quicker, and none of it needs a connection to a load balancer or the certificate authority. That made a static page a good fit: one HTML file, one JavaScript file and one stylesheet, opened from disk or served with `python3 -m http.server`.

## What the page asks for

| Field | Required | Behaviour |
|---|---|---|
| Common name | Yes | Must have at least four labels (see below) |
| SANs | No | Comma, space or newline separated; blank gives no SAN entries |
| Virtual server | Yes | Generation is refused without it |
| Partition | Yes | Chosen from a list |
| Client SSL profile | No | Blank leaves the setting commented out |

Device names and addresses, key type and size, and the parent profile come from defaults for the chosen device class. Credentials never appear in the file: the template's `username` and `password` lines are comments pointing at a separate credentials configuration, and the page keeps them that way.

## Matching the Python output

The page is only useful if its files are interchangeable with the script's. Three behaviours needed care.

**A blank SAN field.** The Jinja2 template writes the key and then loops over the list:

{% raw %}
```jinja
  san_domains:
  {%- for san_domain in san_domains %}
    - {{ san_domain }}
  {%- endfor %}
```
{% endraw %}

With no SANs, the output is `san_domains:` followed by nothing. YAML reads an empty value as null, not as an empty list:

```python
>>> yaml.safe_load("san_domains:")
{'san_domains': None}
>>> yaml.safe_load("san_domains: []")
{'san_domains': []}
```

In a text preview the two look almost the same. The page reproduces the bare `san_domains:` deliberately, because that is what the script's files already contain. Emitting `[]` would be more explicit, but it would make browser-generated files differ from the rest.

**No client SSL profile.** When no profile is given, one is generated when the automation runs. The page writes the line as a comment, `# use_clientssl: generated at runtime/execution`, and uncomments it with the profile name when one is supplied. A commented line means the key is absent after parsing; a bare `use_clientssl:` would instead be present with a null value, and a consumer may treat those differently.

**The file name.** The script derives the top-level `name` from the CN with `common_name.rsplit('.', 3)[-4]`: split off the last three labels and keep everything before them. The JavaScript does the same with `split(".")` and `slice`:

| CN | Python `rsplit('.', 3)[-4]` | Page |
|---|---|---|
| `www.shop.example.co.uk` | `www.shop` | `www.shop` |
| `app.example.co.uk` | `app` | `app` |
| `app.example.com` | `IndexError` | Refused with a message |

The rule assumes a registered domain under a two-label suffix such as `co.uk`. Python fails loudly on a shorter name; the port checks for fewer than four labels and shows an error rather than producing a wrong name.

## Comparing the two generators

A text diff between the page's output and the script's is noisy: comments and blank lines differ without affecting anything. The useful comparison is between the parsed structures, for example with `yaml.safe_load` on both files and an equality check, so that only differences the consumer would see remain. A field that loads as a string in one file and a list in the other is a real difference; a moved comment is not.

## Two browser details

- **Clipboard access needs a secure context.** `navigator.clipboard.writeText()` is available only over HTTPS or from `localhost`. Opened from another host over plain HTTP, the page falls back to selecting a hidden text area and calling `document.execCommand("copy")`, which is deprecated but still works in current browsers.
- **Download without a server.** The YAML is wrapped in a `Blob`, given an object URL and saved through a temporary link, so the file never leaves the browser.

The page prepares configuration for review. It holds no keys or credentials and cannot request or install a certificate; the automation still does that, from a file someone has read.

## References

- YAML, [YAML 1.2.2 specification](https://yaml.org/spec/1.2.2/), on empty nodes and null
- PyYAML, [documentation](https://pyyaml.org/wiki/PyYAMLDocumentation), `safe_load`
- Jinja, [Template Designer Documentation](https://jinja.palletsprojects.com/en/stable/templates/), whitespace control and `for` loops
- Python, [`str.rsplit`](https://docs.python.org/3/library/stdtypes.html#str.rsplit)
- MDN, [`Clipboard.writeText()`](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard/writeText), [Secure contexts](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts) and [`Blob`](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
- IETF, [RFC 8555: Automatic Certificate Management Environment (ACME)](https://www.rfc-editor.org/rfc/rfc8555.html)
