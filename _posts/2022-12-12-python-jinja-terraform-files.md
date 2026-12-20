---
layout: post
title: Generating more than one Terraform file with Python and Jinja
date: 2022-12-12 12:00
author: har-singh
comments: true
categories: [azure]
---

I started with a Python script to create the directory structure and backend configuration for a landing zone. A multiline string was quite manageable for one file.

Then came the provider settings, local values and GitHub Actions workflow. Editing Terraform and YAML inside Python strings was getting awkward.

What helped was moving the templates into their own files and keeping a small mapping between the template and the destination.

```python
from jinja2 import Environment, FileSystemLoader, StrictUndefined

templates = Environment(
    loader=FileSystemLoader("templates"),
    undefined=StrictUndefined,
    keep_trailing_newline=True,
)
files = {"backend.jinja": "backend.tf", "provider.jinja": "provider.tf"}

for source, destination in files.items():
    text = templates.get_template(source).render(env="dev")
    print(destination, text, sep="\n")
```

This example just prints the results. I like `StrictUndefined` here: a misspelt variable should stop generation rather than leave a blank value inside an otherwise convincing file.

The distinction I keep in mind is which tool needs the value. Python knows which directories to create. Terraform knows the result of evaluating a resource reference. I don't need to teach the template engine to do both jobs.
