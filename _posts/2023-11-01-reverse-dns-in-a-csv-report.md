---
layout: post
title: Adding reverse DNS to a CSV report without losing the IP address
date: 2023-11-01 12:00
author: har-singh
comments: true
categories: [networking]
---

I had a CSV full of client IP addresses. Adding hostnames made it easier to read, but I didn't want an address to disappear simply because reverse DNS didn't work.

Python's `socket.gethostbyaddr()` returns a name, aliases and addresses. For a report I only wanted the first item.

```python
import socket

def reverse_name(address):
    try:
        name, _, _ = socket.gethostbyaddr(address)
    except socket.herror as error:
        return "", str(error)
    return name, ""
```

I would append both returned values to the original row. That gives me three useful columns: the address, the name if available and the lookup error if there was one.

## What does the name prove?

Suppose the report covers last Friday and I run the lookups today. Today's PTR record might refer to a different machine, particularly on a DHCP network. A successful lookup can be more misleading than a blank field.

For a quick inventory the extra column is handy. For an investigation, I'd keep the event time and lookup time separate and check the address assignment at the time of the event.
