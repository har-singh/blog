---
layout: post
title: "Finding an address's subnet with longest-prefix match in Python"
date: 2026-08-12 12:00
comments: true
categories: [networking]
---

When a subnet inventory has overlapping ranges, such as `10.0.0.0/8` and `10.20.3.16/28`, a lookup that returns the first range containing an address gives answers that depend on the order of the file. Routers solved this long ago with *longest-prefix match* (LPM): choose the most specific range that contains the address. Python's `ipaddress` module does it in a few lines.

## Why overlapping ranges appear

A firewall request usually arrives as prose: *allow the reporting app to reach the database on 1433*. Turning it into a rule means resolving each address to its context: which landing zone owns it, which environment it belongs to, and which policy file the rule goes in. That context lives in a subnet inventory, a list of CIDR ranges, each annotated with its owner.

Finding the range that contains an address works until the inventory gains *catch-alls*: broad entries, such as the campus range or the private blocks `10.0.0.0/8` and `172.16.0.0/12`, added so that no address goes unresolved. An address then sits inside several ranges at once:

```text
10.0.0.0/8       private catch-all
10.20.0.0/16     landing zone allocation
10.20.3.0/24     application subnet
10.20.3.16/28    database subnet
```

`10.20.3.17` is in all four. Sorted one way, a first-match lookup says the database belongs to "private catch-all"; sorted another way, to its subnet.

## Choosing the longest prefix

Among all ranges that contain the address, LPM chooses the one with the longest prefix, because a longer prefix describes a smaller, more specific network: a `/28` says more about an address than a `/8`. Catch-alls then answer only when nothing more specific exists.

```python
from ipaddress import ip_address, ip_network

inventory = [ip_network(c) for c in ("10.0.0.0/8", "10.20.0.0/16", "10.20.3.0/24", "10.20.3.16/28")]

def most_specific(address, networks):
    matches = [n for n in networks if ip_address(address) in n]
    return max(matches, key=lambda n: n.prefixlen, default=None)

print(most_specific("10.20.3.17", inventory))   # 10.20.3.16/28
print(most_specific("10.99.0.1", inventory))    # 10.0.0.0/8
```

Shuffle the inventory and the answers stay the same.

Requests often name a range rather than a host, such as *the 10.20.3.0/26 web tier*. The same rule applies with `subnet_of`, which asks whether one network lies wholly inside another:

```python
query = ip_network("10.20.3.0/26")
matches = [n for n in inventory if query.subnet_of(n)]
```

## Where the rule stops

- **Ties are data errors.** Two entries for the same network leave LPM unable to choose. That calls for fixing the duplicate in the inventory, not a tie-break rule.
- **One address space at a time.** Private ranges repeat: two isolated networks, or two routing tables on one device, can both contain `10.20.3.0/24`. Choose the address space first, then compare prefixes.
- **Containment is not precedence.** The most specific subnet says where an address *lives*, not which firewall rule will *fire*. Firewall policies are usually evaluated top-down, with the first matching rule winning.

## References

- RFC 4632, [Classless Inter-domain Routing (CIDR), section 5.1: forwarding on a longest-match basis](https://datatracker.ietf.org/doc/html/rfc4632#section-5.1)
- RFC 1918, [Address allocation for private internets](https://datatracker.ietf.org/doc/html/rfc1918)
- Python, [`ipaddress`: `subnet_of`, `prefixlen`](https://docs.python.org/3/library/ipaddress.html)
