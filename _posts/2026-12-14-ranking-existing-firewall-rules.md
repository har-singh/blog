---
layout: post
title: "Ranking existing firewall rules by closeness to a request"
date: 2026-12-14 12:00
comments: true
categories: [networking]
---

When a firewall request arrives, the first useful question is which existing rule comes closest to it: one that already allows the flow, or one that could be extended. A search that returns every rule matching the destination and port answers a different question, and in rule-ID order the closest rule can sit twentieth. Filtering candidates first and then sorting them by a fixed lexicographic key, with the source's closeness high in the key, put the right rule first in a live test.

## The problem with a search ladder

A planning tool for FortiGate changes used a **ladder**: 19 searches across five tiers, from the most specific (source, destination and port all match) to the broadest. Each step returned its matches sorted only by the fields that step compared.

On a policy of 3,695 rules, the destination-and-port step matched 72. That step ignored the source, so its 72 rules stayed in rule-ID order. The next stage kept the top five per combination: five unrelated rules. The rule a person would have read first allowed the same destination and port from the neighbouring /28 (`.192/28` beside the requested `.208/28`), and it ranked twentieth or lower. The plan built on the wrong five rules and left the ingress interface blank.

## Filter, then rank

The replacement is the usual shape of a search engine: select candidates, then order them.

**Filter.** Search the destination and port first, accepting rules whose destination equals the request or covers it narrowly (at most 256 addresses), and exclude catch-alls. If nothing matches, search the destination alone; if still nothing, the source and port.

**Rank.** Sort the candidates by a tuple, compared field by field. No weights are involved, so there is nothing to tune:

1. Number of fields (source, destination, port) that match exactly or are covered, most first.
2. Source relation: *covers*, then *exact*, then *nearest*, then *unrelated*.
3. For *nearest*, the longest prefix shared with the requested source.
4. Narrowest destination.
5. Narrowest port range.
6. Enabled before disabled.
7. Rule identity, so the order is stable.

In Python, that is one key function and `sorted()`:

```python
SOURCE_ORDER = {"covers": 0, "exact": 1, "nearest": 2, "unrelated": 3}

key = (
    -matched_fields,
    SOURCE_ORDER[source_relation],
    -shared_prefix if source_relation == "nearest" else 0,
    destination_width,
    port_width,
    0 if enabled else 1,
    rule_id,
)
```

A source that covers the request, including `all`, ranks first because it answers "is this already allowed?". The enabled flag is reported with each rule, so a covering rule that is disabled is visible as such. Covering sources are common: 638 of the 3,695 rules had source `all` with a specific destination.

## A worked example

With invented values, the request is `10.20.40.208/28` to `192.0.2.50` on TCP 443. The filter returns three rules:

| Rule | Source | Destination | Port | Matched | Source relation | Shared prefix | New rank | ID order |
|---|---|---|---|---|---|---|---|---|
| 47 | 198.51.100.0/24 | 192.0.2.50/32 | tcp/443 | 2 | nearest | 0 | 3 | 1 |
| 105 | 10.20.40.192/28 | 192.0.2.50/32 | tcp/443 | 2 | nearest | 27 | **1** | 2 |
| 112 | 10.20.0.0/24 | 192.0.2.48/28 | tcp/443 | 2 | nearest | 18 | 2 | 3 |

All three match the destination and port, so step 2 is a tie and the shared prefix decides. The requested `.208` and rule 105's `.192` share 27 leading bits (`11010000` and `11000000` agree in their first three bits after the first 24), so rule 105 comes first; rule 47's source shares none. In ID order the unrelated rule would have been read first.

## Result and limits

In the live test, the right rule ranked first, the plan proposed extending it, and the ingress interface came from the neighbouring rules. Planning took 27,011 input tokens over two model calls.

Three cautions:

- **Proximity is not suitability.** The top candidate served a different application in the neighbouring subnet. For production, a new rule was a reasonable plan. The ranking chooses what to read first, not what to change.
- **One example.** One request on one policy is a demonstration, not an evaluation.
- **Review order is not evaluation order.** A FortiGate evaluates policies top-down and applies the first match; Azure Firewall processes rules by priority and collection type. The ranking ignores both, so a rule ranked first may never be reached for that traffic. Check the device's own order before trusting a match.

One bug surfaced during the change: negated sources (FortiGate's `srcaddr-negate`) were initially compared as if they were ordinary ranges. They now rank as *unrelated*.

A ranked list of five beats an unranked list of 72 only if the sort key encodes what a reviewer would compare first. Here that was the source.

## References

- Python, [Sorting techniques: key functions](https://docs.python.org/3/howto/sorting.html)
- Wikipedia, [Lexicographic order](https://en.wikipedia.org/wiki/Lexicographic_order)
- RFC 4632, [Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632.html)
- Fortinet, [FortiGate administration guide: policies](https://docs.fortinet.com/document/fortigate/7.4.0/administration-guide/656084/policies)
- Microsoft, [Azure Firewall rule processing logic](https://learn.microsoft.com/en-us/azure/firewall/rule-processing)
- RFC 5737, [IPv4 address blocks reserved for documentation](https://www.rfc-editor.org/rfc/rfc5737.html)
