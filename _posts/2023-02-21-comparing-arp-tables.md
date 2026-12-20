---
layout: post
title: "Is that /24 really free? Asking the ARP tables"
date: 2023-02-21 12:00
author: har-singh
comments: true
categories: [networking]
---

Azure lets an organisation *bring its own IP* addresses. Through a feature called a custom IP prefix, public addresses the organisation already owns are advertised from Azure instead of from its own network. The unit of exchange is a /24, 256 addresses, which is the smallest IPv4 block the internet's routing tables will generally carry. An organisation holding a large public range therefore faces a precise question: **which /24s are genuinely unused on premises**, and safe to hand over? Advertising a block from Azure that still serves a printer in a basement would cut that printer off.

Spreadsheets of allocations record intent. The network itself records reality, and the most direct record is the **ARP table**. Every router and layer-3 switch keeps a cache that maps the IP addresses it has recently talked to onto MAC addresses. An address appearing in some ARP table is, by that fact, alive.

## Four vendors, four dialects

A scheduled job in the network configuration manager collected `show arp` output from every device into one text file. One file, however, did not mean one format. The same kind of entry arrives in four dialects:

```text
Brocade:   24    198.51.100.16   0200.0000.0001 Dynamic  0    1/2*2/2   Valid
Cisco:     Internet  198.51.100.21     -   0200.0000.0002  ARPA   Vlan210
Aruba:     198.51.100.92    020000-000003     dynamic Trk1
Fortinet:  198.51.100.40    0          02:00:00:00:00:04 port5
```

Each vendor uses its own column order, and the MAC addresses alone come in three notations. Rather than parse each dialect with its own code, the parser takes a pragmatic shortcut. Device boundaries in the file supply the reporting device. Within each line, two regular expressions find the IPv4 address and the MAC address wherever they sit. The MAC address is then normalised to a single canonical form:

```python
import re

def normalise_mac(value):
    digits = re.sub(r"[.:-]", "", value).lower()
    if not re.fullmatch(r"[0-9a-f]{12}", digits):
        raise ValueError(value)
    return ":".join(digits[i:i + 2] for i in range(0, 12, 2))
```

`0200.0000.0001`, `020000-000001` and `02:00:00:00:00:01` now compare as equal. Lines matching neither pattern, such as headers, banners and a device's `ERROR:` reply, are skipped or recorded as errors against that device, never silently mixed with data.

## From entries to a census

Each address is mapped to its /24 using Python's `ipaddress` module, then the entries are counted:

```python
import ipaddress
import pandas as pd

df["subnet_24"] = df["ip"].map(lambda ip: str(ipaddress.ip_interface(f"{ip}/24").network))
census = df.groupby("subnet_24")["ip"].nunique()
```

Filtered to the organisation's public range, the census lists the occupied /24s and, by subtraction, the empty ones. Joining the entries with the management system's node report adds each device's name and site, so an occupied block can be traced to where it lives.

## Absence is weak evidence

An ARP entry proves an address was alive. A missing entry proves much less. Entries *age out*: Cisco's default timeout is four hours. A host that was switched off, quiet or simply not spoken to will vanish from the cache. One snapshot is a photograph, not a census. Three precautions turn it into evidence:

- **Repeat the snapshot.** Captures taken months apart, in September, January and February, show which blocks stay empty over time.
- **Triangulate.** The routing table shows whether a block is routed anywhere at all. A ping sweep shows whether anything answers. A block that is empty in every ARP snapshot, unrouted and silent is a strong candidate. A block that is merely absent from one capture is not.
- **Compare with an outer join.** When two captures are compared, an inner join keeps only addresses present in both and silently drops the ones that appeared or disappeared, which is the very change being sought. An outer join keeps them, with a gap on the side where each one is missing.

Normalise first, compare second, and treat a missing ARP entry as a hint rather than a verdict. The result is not a list of free blocks but a list of candidates, each carrying the evidence for its emptiness, ready for the people who own the range to confirm.

## References

- Microsoft, [Custom IP address prefix (BYOIP)](https://learn.microsoft.com/azure/virtual-network/ip-services/custom-ip-address-prefix)
- RFC 826, [An Ethernet Address Resolution Protocol](https://datatracker.ietf.org/doc/html/rfc826)
- Python, [`ipaddress`](https://docs.python.org/3/library/ipaddress.html); pandas, [`merge` and join types](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
- Nmap, [Host discovery](https://nmap.org/book/host-discovery.html)
