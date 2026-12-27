---
layout: post
title: "Expanding nested firewall address groups at ingest time"
date: 2026-08-27 12:00
comments: true
categories: [networking]
---

A firewall rule rarely names the address you search for. It names a group, which contains objects and other groups, and the address sits in one of those objects as a host, subnet or range. A search tool can resolve that nesting on every query, or once when it loads the configuration. Resolving once, at ingest, turns every search into a single range comparison, provided ingest also handles cycles, missing members and the path back to each object.

## Why a plain text search misses rules

On a FortiGate, a policy's source and destination are address objects or address groups, and a group may contain other groups. Searching the configuration for `192.0.2.10` finds nothing when the policy names `GRP-WEB` and the address is in `NET-WEB-A`, a /28 two levels down. To answer "which rules match this address?", the tool must resolve every group to the ranges it ultimately contains.

## Two places to resolve groups

**At query time.** Store the group tree as it is and walk it on each search, for example with a recursive common table expression (`WITH RECURSIVE` in SQLite). The stored data stays close to the configuration, but every search pays for the recursion and every query must handle cycles and missing members.

**At ingest time.** Walk the tree once when loading the configuration and store each rule's leaf ranges as rows: a materialised view of the groups. Searches become flat lookups; the cost moves to ingest, along with the duty to report anything that cannot be resolved.

I chose ingest. The rule was that matching must never need a recursive query: one search, against many single-range rows.

## A worked example

With invented objects, a policy allows `GRP-WEB` to reach `H-DB-01` on TCP 5432:

```text
GRP-WEB
├── NET-WEB-A      192.0.2.0/28
└── GRP-WEB-B
    ├── NET-WEB-B  192.0.2.32/28
    └── H-WEB-09   198.51.100.9/32
H-DB-01            10.20.30.5/32
```

Ingest stores one row per resolved range, with addresses as inclusive integer bounds and the path that led to each range:

| Policy | Side | `ip_start` | `ip_end` | Range | Path |
|---|---|---|---|---|---|
| 412 | src | 3221225984 | 3221225999 | 192.0.2.0–15 | GRP-WEB › NET-WEB-A |
| 412 | src | 3221226016 | 3221226031 | 192.0.2.32–47 | GRP-WEB › GRP-WEB-B › NET-WEB-B |
| 412 | src | 3325256713 | 3325256713 | 198.51.100.9 | GRP-WEB › GRP-WEB-B › H-WEB-09 |
| 412 | dst | 169090565 | 169090565 | 10.20.30.5 | H-DB-01 |

A search for `192.0.2.10` converts the address to an integer and runs one comparison, `value BETWEEN ip_start AND ip_end`, on the source side. It returns policy 412 and shows the path, so a reviewer can see that the match came through `NET-WEB-A` inside `GRP-WEB`.

Sources and destinations are stored separately, not as pairs. A rule with four source ranges and ten destination ranges becomes 14 rows, not 40; a pair search joins the two sides on the policy. In an earlier version, a policy whose source group held 20 objects became 20 source rows; storing pairs would have multiplied that by every destination.

## What ingest must now own

Moving the work to ingest moves its failure modes there too:

- **Cycles.** A group that contains itself, directly or through another group, must stop the walk and raise a warning.
- **Missing members.** A group may name an object that does not exist. Ingest reports it rather than dropping it quietly.
- **Size.** A limit on expansion (10,000 ranges here) stops one pathological group from filling the database, and is reported as an error.
- **Unresolved values.** A value that cannot be resolved is stored as *unresolved*. It is never converted to "any", which would make the rule match everything.
- **Lineage.** Each row keeps the object and group path, as in the table above. Without it the search can say *that* a rule matches but not *why*.

Silent failures are the real risk. In an earlier version, 78 range objects (FortiGate `iprange` type) were stored with empty bounds. No search reported an error; those objects simply never matched, which looked exactly like "no rule covers this address".

## Freshness

A materialised copy can go stale. Here the database is rebuilt from configuration fetched at the start of each run and kept only for that run, inside one transaction that rolls back on failure. That suits a tool run on demand; a long-lived service would need a rebuild trigger or a check of the configuration's age.

For read-heavy search over nested groups, expand once, record every path, and make ingest loud about anything it could not resolve.

## References

- Fortinet, [FortiGate administration guide: address objects](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/214805/address-objects)
- Fortinet, [FortiGate administration guide: address group](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/930266/address-group)
- Fortinet, [Allow empty address groups](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/128474/allow-empty-address-groups)
- Microsoft, [IP Groups in Azure Firewall](https://learn.microsoft.com/en-us/azure/firewall/ip-groups)
- SQLite, [The WITH clause](https://www.sqlite.org/lang_with.html)
- Wikipedia, [Materialized view](https://en.wikipedia.org/wiki/Materialized_view)
- RFC 5737, [IPv4 address blocks reserved for documentation](https://www.rfc-editor.org/rfc/rfc5737.html)
