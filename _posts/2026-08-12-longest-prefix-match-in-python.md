---
layout: post
title: Which subnet contains this address? It depends how specific you get
date: 2026-08-12 12:00
author: har-singh
comments: true
categories: [networking]
---

When matching an address from a request to a network inventory, I found that asking for the first matching entry was the wrong question.

Take `10.20.3.17`. It belongs to all three of these ranges:

```text
10.20.0.0/16
10.20.3.0/24
10.20.3.16/28
```

For the most specific match I need the longest prefix. Python's standard library already does most of the work:

```python
from ipaddress import ip_address, ip_network

address = ip_address("10.20.3.17")
ranges = map(ip_network, ["10.20.0.0/16", "10.20.3.0/24", "10.20.3.16/28"])
matches = [network for network in ranges if address in network]
print(max(matches, key=lambda network: network.prefixlen, default=None))
# 10.20.3.16/28
```

Changing the order of the input no longer changes the answer.

There are two limits to this little example. First, I need to select the right address space before comparing ranges. Two independent networks can use the same private addresses. Second, finding the most specific inventory entry doesn't tell me which firewall rule will be evaluated first. That's a different question, with its own ordering rules.
