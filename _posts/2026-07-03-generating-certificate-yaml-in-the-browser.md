---
layout: post
title: A certificate configuration tool that doesn't need a server
date: 2026-07-03 12:00
author: har-singh
comments: true
categories: [f5]
---

I wanted a convenient way to prepare YAML for a certificate automation tool. The existing Python tooling knew the format, but filling in the configuration didn't actually require a connection to a load balancer or a certificate authority.

That made it a good candidate for a static web page. Enter the names, inspect the YAML and copy the result for review.

## What happens when a field is blank?

This was a more useful comparison with the Python version than filling in every box.

| Input | Behaviour I wanted |
|---|---|
| No virtual server | Don't generate a configuration |
| No extra subject alternative names | Keep the list empty |
| An existing client SSL profile | Include the corresponding option |

In YAML, `names: []` and `names:` are different. The first is an empty list; the second normally loads as null. They look almost identical in a browser preview.

To compare two generators, I'd parse their output and compare the resulting data structures. Comments and indentation can differ without affecting the consumer. A list turning into a string is a different matter.

The page prepares configuration. It doesn't need private keys or the ability to issue a certificate.
