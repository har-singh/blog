---
layout: post
title: "Using ARP tables to find unused /24 blocks before moving them to Azure"
date: 2023-02-21 12:00
comments: true
categories: [networking]
---

Before a public /24 block is advertised from Azure, nothing on premises may still be using its addresses. ARP tables from the routers and switches give direct evidence of which addresses are in use. Parsing output from four vendors into one form and counting live addresses per /24 shows which blocks look empty. An empty block is a candidate, not proof, and three checks strengthen the evidence.

## Why the /24s matter

Azure lets an organisation *bring its own IP* addresses. With a custom IP prefix, public addresses the organisation already owns are advertised from Azure instead of from its own network. The unit is a /24, 256 addresses, the smallest IPv4 block the internet's routing tables generally carry. Advertising a block from Azure that still serves a printer in a basement would cut that printer off.

Allocation spreadsheets record intent; the network records what is actually there. Every router and layer-3 switch keeps an **ARP table**, a cache mapping the IP addresses it has recently talked to onto MAC addresses. An address in some ARP table is, by that fact, alive.

## Four vendors, four formats

A scheduled job in the network configuration manager collected `show arp` output from every device into one text file. The same kind of entry arrives in four formats:

```text
Brocade:   24    198.51.100.16   0200.0000.0001 Dynamic  0    1/2*2/2   Valid
Cisco:     Internet  198.51.100.21     -   0200.0000.0002  ARPA   Vlan210
Aruba:     198.51.100.92    020000-000003     dynamic Trk1
Fortinet:  198.51.100.40    0          02:00:00:00:00:04 port5
```

Column order differs by vendor, and the MAC addresses alone use three notations. Rather than write a parser per vendor, the script takes the reporting device from the device boundaries in the file, finds the IPv4 and MAC addresses in each line with two regular expressions, and normalises the MAC address to one form:

```python
import re

def normalise_mac(value):
    digits = re.sub(r"[.:-]", "", value).lower()
    if not re.fullmatch(r"[0-9a-f]{12}", digits):
        raise ValueError(value)
    return ":".join(digits[i:i + 2] for i in range(0, 12, 2))
```

`0200.0000.0001`, `020000-000001` and `02:00:00:00:00:01` now compare as equal. Lines matching neither pattern, such as headers, banners and a device's `ERROR:` reply, are skipped or recorded as errors against that device, never mixed with data.

## Counting addresses per /24

Python's `ipaddress` module maps each address to its /24, and pandas counts the distinct addresses in each:

```python
import ipaddress
import pandas as pd

df["subnet_24"] = df["ip"].map(lambda ip: str(ipaddress.ip_interface(f"{ip}/24").network))
census = df.groupby("subnet_24")["ip"].nunique()
```

Filtered to the organisation's public range, the counts list the occupied /24s and, by subtraction, the empty ones. Joining the entries with the management system's node report adds each device's name and site, so an occupied block can be traced to where it lives.

## A missing entry is weak evidence

A missing ARP entry proves much less than a present one. Entries *age out*; Cisco's default timeout is four hours, so a host that is switched off, quiet or not spoken to recently disappears from the cache. One snapshot shows a moment, not a pattern. Three precautions make it stronger:

- **Repeat the snapshot.** Captures taken months apart, in September, January and February, show which blocks stay empty.
- **Cross-check.** The routing table shows whether a block is routed anywhere; a ping sweep shows whether anything answers. A block that is empty in every snapshot, unrouted and silent is a strong candidate. A block missing from one capture is not.
- **Compare with an outer join.** An inner join of two captures keeps only addresses present in both, silently dropping those that appeared or disappeared, which is the very change being sought. An outer join keeps them, with a gap on the side where each is missing.

The output is therefore a list of candidate blocks, each with the evidence for its emptiness, for the owners of the range to confirm.

## References

- Microsoft, [Custom IP address prefix (BYOIP)](https://learn.microsoft.com/azure/virtual-network/ip-services/custom-ip-address-prefix)
- RFC 826, [An Ethernet Address Resolution Protocol](https://datatracker.ietf.org/doc/html/rfc826)
- Python, [`ipaddress`](https://docs.python.org/3/library/ipaddress.html); pandas, [`merge` and join types](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
- Nmap, [Host discovery](https://nmap.org/book/host-discovery.html)
