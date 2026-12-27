---
layout: post
title: "F5 BIG-IP: finding which services use an expiring certificate"
date: 2022-11-17 12:00
comments: true
categories: [f5]
---

A BIG-IP's certificate list shows when each certificate expires, but not which services present it. Those services, with their addresses and ports, decide who must be warned before a renewal. A small iControl REST script answers that by starting from the virtual servers and following their references to the certificate, then emails a monthly CSV of service, port and expiry date.

## Certificates are reached through references

BIG-IP stores a certificate as a standalone object. Traffic reaches it only through a chain of references:

```text
virtual server  →  client SSL profile  →  certificate, key and chain
```

The *virtual server* is the listener, an address and port such as `192.0.2.10:443`. The *client SSL profile* is the bundle of TLS settings that the listener presents to browsers, and it names the certificate. A certificate list starts at the wrong end of this chain: it shows what exists, not what is in use. Certificate names are chosen by people, so they drift too: `www_2021`, `wildcard-new`, `copy_of_shop`.

Renewal adds a further need. When renewals move to an ACME service, which issues and renews certificates automatically, each request needs the service's host name **and port**. Neither is stored in the certificate object.

## Walking the chain from the listener

The script walks the chain in the direction traffic flows, so every row it produces describes a certificate in use.

One request returns every virtual server with its profiles expanded inline, rather than one request per server:

```text
GET /mgmt/tm/ltm/virtual?expandSubcollections=true
```

Each item carries `name`, `partition`, `destination` (for example `/Common/192.0.2.10:443`) and `profilesReference.items`. One call to `/mgmt/tm/ltm/profile/client-ssl` lists all client SSL profiles; intersecting that list with each server's profiles keeps only the TLS settings presented to clients. Each profile's `certReference.link` then leads to the certificate's subject, subject alternative names (SANs) and expiry date. The link embeds the host name the API uses internally, so the script keeps only the path and asks the same device:

```python
from urllib.parse import urlparse

cert_path = urlparse(profile["certReference"]["link"]).path
cert = session.get(f"https://{mgmt_host}{cert_path}").json()
```

Filtering on expiry produces the monthly email: a CSV with one row for each listener, profile and certificate. The look-ahead window is a command-line option. With example values:

| Virtual server | Destination | Profile | Subject CN | SANs | Expires |
|---|---|---|---|---|---|
| shop_https | 192.0.2.10:443 | shop_clientssl | *.example.com | *.example.com example.com | 30-Nov-2022 |
| admin_https | 192.0.2.10:8443 | admin_clientssl | *.example.com | *.example.com example.com | 30-Nov-2022 |
| api_https | 192.0.2.20:443 | api_clientssl | api.example.com | api.example.com | 28-Nov-2022 |

The first two rows show the **same** wildcard certificate. Deduplicating by certificate would hide the second listener, and a management port such as 8443 is the kind of service that is forgotten until it breaks. That row is why the destination, with its port, has a column.

## What the report misses

Starting from the listener has the opposite blind spot: an **orphaned** certificate, attached to nothing, never appears. A companion check takes the certificates on the device, subtracts every certificate and chain referenced by a client SSL profile, and lists the rest as clean-up candidates.

Configuration also states intent, not what clients receive. An iRule can switch the profile, and another device can sit in front. For services that matter, a handshake with the right server name settles it:

```bash
openssl s_client -connect 192.0.2.10:8443 -servername shop.example.com </dev/null \
  | openssl x509 -noout -subject -enddate
```

Together, the listener-first report and the orphan check list both the services affected by an expiry and the certificates nothing uses.

## References

- F5, [iControl REST API user guide](https://clouddocs.f5.com/api/icontrol-rest/), including `expandSubcollections` and resource references
- F5, [iControl REST reference: `ltm profile client-ssl`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_ltm_profile_client-ssl.html)
- Sectigo, [What is the ACME protocol?](https://www.sectigo.com/resource-library/what-is-acme-protocol); RFC 8555, [ACME](https://datatracker.ietf.org/doc/html/rfc8555)
- RFC 5280, [Subject alternative name](https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.6)
