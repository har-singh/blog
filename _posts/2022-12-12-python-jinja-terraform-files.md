---
layout: post
title: "Generating Terraform files for each environment with Python and Jinja"
date: 2022-12-12 12:00
comments: true
categories: [azure]
---

Every environment of an Azure landing zone needs the same handful of files: a Terraform backend, provider settings, local values and a GitHub Actions workflow. A Python script that kept those files as multiline strings became awkward once there were four of them. Moving each file into its own Jinja template, with a short YAML map from template to output file, made the templates readable and turned "add another generated file" into a one-line change. Two details needed care: the workflow template contains GitHub's own {% raw %}`${{ }}`{% endraw %} expressions, which Jinja tries to evaluate, and the generator must not overwrite files people have already edited.

## The files behind each environment

A **landing zone** here is a set of Azure subscriptions prepared for one workload, with a development, test and production environment. Each environment gets its own Terraform directory, `<landing zone>/<environment>`, so that each has a separate **state file**, the record Terraform keeps of what it has deployed. The landing zones and their environments are already described in a YAML file that the Terraform code reads:

```yaml
landing_zones:
  shop:
    id: shop
    environments:
      dev:
        id: dev
        subscription: 00000000-0000-0000-0000-000000000001
      test:
        id: test
        subscription: 00000000-0000-0000-0000-000000000002
```

The first version of the script read this file, created each directory and wrote three files into it. The backend was a Jinja `Template` built from a Python string; the provider and locals files were plain strings written verbatim. That was fine for one file. Adding a fourth, a GitHub Actions workflow, meant editing YAML inside a Python string inside a loop, with no syntax highlighting and indentation that belonged to two languages at once.

## Templates in files, a map in YAML

Jinja's `FileSystemLoader` reads templates from a directory, so each generated file can live as a normal file with its own syntax. A second, small YAML file says which template produces which output:

```yaml
templates:
  backend.jinja: backend.tf
  provider.jinja: provider.tf
  locals.jinja: locals.tf
  workflow.jinja: workflow.yml
```

The script loops over landing zones, environments and that map:

```python
import pathlib
import yaml
from jinja2 import Environment, FileSystemLoader

config = yaml.safe_load(open("config.yml"))
files = yaml.safe_load(open("templates/files.yml"))["templates"]
jinja = Environment(loader=FileSystemLoader("templates"), keep_trailing_newline=True)

for lz in config["landing_zones"].values():
    for env in lz["environments"].values():
        directory = pathlib.Path(lz["id"], env["id"])
        directory.mkdir(parents=True, exist_ok=True)
        for template, output in files.items():
            target = directory / output
            if target.is_file():
                continue
            text = jinja.get_template(template).render(
                date="2022-12-12",
                env=env["id"],
                st_name=f"st{lz['id']}001",
                cr_name=f"cr{env['id']}{lz['id']}",
            )
            target.write_text(text, encoding="utf-8")
            print(f"{target} created")
```

The backend template shows what the variables fill in:

{% raw %}
```jinja
# Created on {{ date }} by the landing zone generator

terraform {
  backend "azurerm" {
    storage_account_name = "{{ st_name }}"
    container_name       = "{{ cr_name }}"
    key                  = "{{ env }}.tfstate"
    use_azuread_auth     = true
  }
}
```
{% endraw %}

For `shop/dev` it produces a `backend.tf` whose state lives in container `crdevshop` under the key `dev.tfstate`. The header comment tells a later reader that the file was generated and when, so they know where to look before editing it.

## When the output contains braces too

A GitHub Actions workflow refers to secrets and inputs with expressions such as {% raw %}`${{ secrets.AZURE_CLIENT_ID }}`. Jinja sees `{{`{% endraw %} and tries to render `secrets.AZURE_CLIENT_ID` as one of its own variables. Jinja's `raw` block passes a section through untouched:

{% raw %}
```jinja
name: "{{ lz_name }} {{ env }} deployment"

jobs:
  terraform:
    runs-on: ubuntu-latest
    env:
    {% raw %}
      ARM_CLIENT_ID: ${{ secrets.AZURE_CLIENT_ID }}
      ARM_TENANT_ID: ${{ secrets.AZURE_TENANT_ID }}
{% endraw %}    {{ "{% endraw " }}%}
```

Everything outside the block is still a template; everything inside it reaches the workflow file as written.

## Scaffolding, not synchronisation

The `is_file()` check makes the script safe to rerun: it creates directories and files that are missing and leaves existing ones alone, so a new environment can be added to the YAML without disturbing the others or anyone's hand edits. The cost is that a change to a template reaches only newly generated files. Existing environments need the change by hand, or their files deleting and regenerating.

Jinja's default for an unknown variable is an empty string, so a misspelt name in a template produces a file that looks complete and fails later in Terraform. Passing `undefined=StrictUndefined` to `Environment` makes the render raise an error instead. It does not catch a value of the wrong kind: passing the whole environment mapping as `env` renders {% raw %}`{{ env }}`{% endraw %} as a Python dictionary, so pass the scalar `env["id"]`, as in the loop above.

## Which tool fills in which value

The locals template contains no Jinja variables at all:

```hcl
locals {
  location          = data.terraform_remote_state.platform.outputs.default_location
  caf_subscriptions = data.terraform_remote_state.platform.outputs.caf_subscriptions
}
```

Those values come from the state of another deployment and are only known when Terraform runs. Python fills in what the YAML already says, such as directory, storage account and container names; Terraform evaluates references at plan time. Keeping that boundary means the template engine never needs to imitate Terraform.

## References

- Pallets, [Jinja API: loaders](https://jinja.palletsprojects.com/en/stable/api/#loaders)
- Pallets, [Jinja API: undefined types](https://jinja.palletsprojects.com/en/stable/api/#undefined-types)
- Pallets, [Jinja template designer documentation: escaping](https://jinja.palletsprojects.com/en/stable/templates/#escaping)
- GitHub, [Evaluate expressions in workflows and actions](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/evaluate-expressions-in-workflows-and-actions)
- HashiCorp, [Backend type: azurerm](https://developer.hashicorp.com/terraform/language/backend/azurerm)
