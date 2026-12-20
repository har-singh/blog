---
layout: post
title: "Which subnet contains this address? Ask for the longest prefix"
date: 2026-08-12 12:00
author: har-singh
comments: true
categories: [networking]
---

A firewall request usually arrives as prose: *allow the reporting app to reach the database on 1433*. Turning that into a rule means resolving every address in it to **context**: which landing zone owns it, which environment it belongs to, and which policy file the rule belongs in. That context lives in a subnet inventory, a list of CIDR ranges, each annotated with its owner. The lookup sounds like a one-liner: find the range that contains the address.

The one-liner works until the inventory gains *catch-alls*. Add broad entries, such as the campus range or the private blocks `10.0.0.0/8` and `172.16.0.0/12`, so that no address goes unresolved, and an address now sits inside several ranges at once:

```text
10.0.0.0/8       private catch-all
10.20.0.0/16     landing zone allocation
10.20.3.0/24     application subnet
10.20.3.16/28    database subnet
```

`10.20.3.17` is in all four. A lookup that returns the **first** containing range now answers according to the order of the file. Sorted one way, the database belongs to "private catch-all". Sorted another way, it belongs to its subnet. The answer depends on an accident of editing.

## The router's answer

Routers met this problem decades ago, and their rule is the *longest-prefix match* (LPM): among all routes that contain the destination, choose the one with the longest prefix, because a longer prefix describes a smaller, more specific network. A `/28` says more about an address than a `/8`. Applied to the inventory, LPM makes catch-alls exactly what they should be: the answer only when nothing more specific exists.

Python's standard library does the arithmetic:

```python
from ipaddress import ip_address, ip_network

inventory = [ip_network(c) for c in ("10.0.0.0/8", "10.20.0.0/16", "10.20.3.0/24", "10.20.3.16/28")]

def most_specific(address, networks):
    matches = [n for n in networks if ip_address(address) in n]
    return max(matches, key=lambda n: n.prefixlen, default=None)

print(most_specific("10.20.3.17", inventory))   # 10.20.3.16/28
print(most_specific("10.99.0.1", inventory))    # 10.0.0.0/8
```

Shuffle the inventory and the answers stay the same. The result is now *order-independent*: it depends on the data, not on how the data happens to be arranged.

Requests often name a range rather than a host, such as *the 10.20.3.0/26 web tier*. The same rule applies with `subnet_of`, which asks whether one network lies wholly inside another:

```python
query = ip_network("10.20.3.0/26")
matches = [n for n in inventory if query.subnet_of(n)]
```

## Where the rule stops

Three limits keep the result honest:

- **Ties are data errors.** Two inventory entries with the *same* prefix and the same network make LPM unable to choose. That is not a case for a tie-break rule. It is a duplicate in the inventory, to be reported and fixed.
- **One address space at a time.** Private ranges repeat. Two isolated networks, or two routing tables on one device, can both contain `10.20.3.0/24`. LPM is meaningful only within a single address space, so choose the space first and then compare prefixes.
- **Containment is not precedence.** The most specific subnet says where an address *lives*. It does not say which firewall rule will *fire*. Firewall policies are usually evaluated top-down, with the first match winning, a different ordering with its own consequences.

The same rule that has decided routes for decades works just as well in a spreadsheet-sized inventory. Catch-alls become safe to add, and the lookup's answer no longer depends on who last sorted the file.

## References

- RFC 4632, [Classless Inter-domain Routing (CIDR), section 5.1: forwarding on a longest-match basis](https://datatracker.ietf.org/doc/html/rfc4632#section-5.1)
- RFC 1918, [Address allocation for private internets](https://datatracker.ietf.org/doc/html/rfc1918)
- Python, [`ipaddress`: `subnet_of`, `prefixlen`](https://docs.python.org/3/library/ipaddress.html)
