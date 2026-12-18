---
layout: post
title: "F5 iControl REST: keep the reference as well as the name"
date: 2021-10-20 12:00
author: har-singh
comments: true
categories: [f5]
---

While working through BIG-IP SSL configuration in Python, I made a note to myself: keep `kind` and `selfLink`.

I was quite happy extracting names from the JSON until I wanted to follow a virtual server to its profiles. At that point I needed to know what sort of object I was looking at and how to get back to it.

Three fields served different purposes:

| Field | Why I kept it |
|---|---|
| `kind` | Identify the type of response or object |
| `selfLink` | Refer back to the object |
| `profilesReference.link` | Find the collection of profiles attached to a virtual server |

One small Python detail: getting the path from a URL is easier than splitting it by hand.

```python
from urllib.parse import urlsplit

link = "https://example.com/objects/blue/profiles?version=1"
parts = urlsplit(link)
print(parts.path)   # /objects/blue/profiles
print(parts.query)  # version=1
```

The path doesn't include the query string. If the request depends on the version, keep that too.

I still want short names in the report. I just don't want the reporting columns to be the only information left for the next step.
