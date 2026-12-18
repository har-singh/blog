---
layout: post
title: Comparing ARP tables from Cisco, Brocade and Aruba
date: 2023-02-21 12:00
author: har-singh
comments: true
categories: [networking]
---

I wanted to compare ARP entries from several switches. Before I could compare anything, I had to persuade Python that these examples represent the same MAC address:

```text
0200.0000.0001
020000-000001
02:00:00:00:00:01
```

Removing punctuation is easy. Picking the correct column from each vendor's output is the interesting bit. One format starts with an index, another with `Internet`, another with the IP address itself.

## Parse separately, compare together

I find it easier to give each format its own parsing step and produce a common set of fields: device, interface, IP, MAC and capture time.

```python
import re

def normalise_mac(value):
    digits = re.sub(r"[.:-]", "", value).lower()
    if not re.fullmatch(r"[0-9a-f]{12}", digits):
        raise ValueError(value)
    return ":".join(digits[i:i+2] for i in range(0, 12, 2))
```

There's another trap when comparing two captures. An inner join on IP shows entries present in both. It quietly drops the addresses that appeared or disappeared. For that question I need an outer join, keeping the routing context if address spaces overlap.

Even then, a missing ARP entry only means it wasn't in that table at that time. The entry may simply have aged out.
