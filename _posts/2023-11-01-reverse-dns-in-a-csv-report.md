---
layout: post
title: "Adding reverse DNS names to a CSV report of DNS clients"
date: 2023-11-01 12:00
comments: true
categories: [networking]
---

After a DNS service moves to new servers, the old resolver address keeps receiving queries from whatever was never reconfigured. A count of queries per client IP address shows how much traffic is left; a reverse DNS lookup on each address turns the list into names that someone can act on. The lookup belongs in a column *beside* the address, never in place of it: some addresses have no name, and a name found today describes today's owner of the address, not necessarily the client that sent the queries.

## The situation

The organisation's DNS had moved from Active Directory DNS servers to a dedicated DNS platform. The old resolver address was a virtual server on an F5 BIG-IP load balancer, so clients still pointed at it continued to work, and a colleague responsible for DNS wanted to know who they were before retiring it.

An iRule, a Tcl script that BIG-IP runs on traffic passing through a virtual server, was already logging one line per query with the client's address. That gave the raw material: a log of who asked, but only as IP addresses.

## Counting queries per client

A synthetic log line, with the client at the end:

```text
Nov  1 09:14:02 lb1 info tmm1[11590]: Rule /Common/dns_query_logger <CLIENT_DATA>: client=198.51.100.23:51824
```

Splitting on `:` and `=` makes the client address the second-to-last field. `awk` counts lines per address and prints `count,address`; `sort -Vr` puts the busiest clients first:

```bash
grep dns_query_logger /var/log/ltm \
  | awk -F '[:=]' 'BEGIN{OFS=","} {n[$(NF-1)]++} END {for (ip in n) print n[ip], ip}' \
  | sort -Vr > dns_clients.csv
```

```text
1874,198.51.100.23
412,192.0.2.41
9,203.0.113.200
```

## Adding the name

Reverse DNS maps an address back to a name through a PTR record in the `in-addr.arpa` zone. Python's `socket.gethostbyaddr()` performs that lookup and returns a tuple of the primary name, aliases and addresses; the report needs only the first. The script ran on the BIG-IP itself, which ships with Python 2, so it uses nothing outside the standard library:

```python
import csv
import socket

def add_reverse_names(rows):
    for row in rows:
        try:
            row.append(socket.gethostbyaddr(row[1])[0])
        except socket.herror:
            row.append("not_found")
    return rows

with open("dns_clients.csv") as source:
    rows = add_reverse_names(list(csv.reader(source)))

with open("dns_clients_named.csv", "wb") as target:   # "wb" for the csv module in Python 2
    writer = csv.writer(target)
    writer.writerow(["No. queries", "Client IP", "Reverse lookup"])
    writer.writerows(rows)
```

The result:

| No. queries | Client IP | Reverse lookup |
|---:|---|---|
| 1874 | 198.51.100.23 | build-agent-03.example.com |
| 412 | 192.0.2.41 | not_found |
| 9 | 203.0.113.200 | laptop-0412.dhcp.example.com |

The address stays in every row. A `not_found` row is still a client to chase, and the address is the key for the next lookup, in a DHCP lease table, an IP address management system or a firewall log.

## What the name does and does not prove

**The lookup is made now, not when the query was sent.** A PTR record describes whoever holds the address at lookup time. For servers with static addresses that is usually the same machine; on a DHCP range the address may have been reassigned since the queries in the log. For an inventory of stragglers, the name is a good lead. For an investigation, the event time and the lookup time are separate facts, and the assignment at the event time needs its own source, such as the DHCP server's lease history.

**A PTR record is a claim by whoever controls the reverse zone.** Nothing forces it to match the forward record. Looking the returned name up again and checking that it resolves back to the same address, known as *forward-confirmed reverse DNS*, raises confidence when it matters.

**`not_found` hides the reason.** The script catches `socket.herror`, raised when no name is found. It does not catch `socket.gaierror`, raised when the value is not an address and does not resolve as a name either, so a stray header or malformed row stops the run; and it records no difference between "no PTR record" and "resolver timed out". Keeping the error text in its own column would make the two distinguishable.

**Lookups run one at a time.** Each failed lookup can wait for the resolver's timeout, so a report with many unnamed addresses takes noticeably longer than one with few.

## References

- IETF, [RFC 1035: Domain Names – Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035.html), section 3.5 on `IN-ADDR.ARPA` and PTR records
- Python, [`socket.gethostbyaddr`](https://docs.python.org/3/library/socket.html#socket.gethostbyaddr) and [`csv`](https://docs.python.org/3/library/csv.html)
- F5, [iRules reference](https://clouddocs.f5.com/api/irules/), including the [`log`](https://clouddocs.f5.com/api/irules/log.html) command
