---
layout: post
title: "F5 BIG-IP: which service is using the expiring certificate?"
date: 2022-11-17 12:00
author: har-singh
comments: true
categories: [f5]
---

The monthly reminder says a certificate expires on the 30th. That is the easy half. The useful half is the **blast radius**: which services present that certificate, on which addresses and ports, and who must be warned before it is replaced. On a BIG-IP with many virtual servers, the certificate list cannot answer that. This post shows how a small iControl REST script can.

## A certificate is only reachable through references

BIG-IP stores certificates as standalone objects. Traffic reaches one only through a chain of references:

```text
virtual server  →  client SSL profile  →  certificate, key and chain
```

The *virtual server* is the listener, an address and port such as `192.0.2.10:443`. The *client SSL profile* is the bundle of TLS settings that the listener presents to browsers, and the profile names the certificate. An inventory of certificates starts at the wrong end of this chain. It shows what exists, not what is in use. Certificate names are chosen by people, so they also drift: `www_2021`, `wildcard-new`, `copy_of_shop`.

Renewal adds a further requirement. When renewals move to an ACME service, which issues and renews certificates automatically, each request needs the host name **and the port** of the service. Neither appears in the certificate object.

## Walking the chain from the listener

The script walks the chain in the direction traffic flows, so every row it produces describes a certificate in active use.

One request returns every virtual server with its profiles expanded inline. This avoids one request per server:

```text
GET /mgmt/tm/ltm/virtual?expandSubcollections=true
```

Each item carries `name`, `partition`, `destination`, for example `/Common/192.0.2.10:443`, and `profilesReference.items`. A single call to `/mgmt/tm/ltm/profile/client-ssl` gives the names of all client SSL profiles. Intersecting that list with each server's profiles keeps only the TLS settings presented to clients. Each profile's `certReference.link` then leads to the certificate's subject, subject alternative names (SANs) and expiry date. The link embeds the host name the API uses internally, so the script keeps only the path and asks the same device again:

```python
from urllib.parse import urlparse

cert_path = urlparse(profile["certReference"]["link"]).path
cert = session.get(f"https://{mgmt_host}{cert_path}").json()
```

Filtering on expiry produces the monthly email, a CSV with one row for each listener, profile and certificate. The look-ahead window is a command-line option. With example values:

| Virtual server | Destination | Profile | Subject CN | SANs | Expires |
|---|---|---|---|---|---|
| shop_https | 192.0.2.10:443 | shop_clientssl | *.example.com | *.example.com example.com | 30-Nov-2022 |
| admin_https | 192.0.2.10:8443 | admin_clientssl | *.example.com | *.example.com example.com | 30-Nov-2022 |
| api_https | 192.0.2.20:443 | api_clientssl | api.example.com | api.example.com | 28-Nov-2022 |

The first two rows show the **same** wildcard certificate. Deduplicating by certificate would hide the second listener. A management port such as 8443 is exactly the kind of service that is forgotten until it breaks. That second row is why the destination, and its port, earned a column.

## What the report does not see

Starting from the listener has a mirror-image blind spot: an **orphaned** certificate, attached to nothing, never appears. A companion check takes the set of certificates on the device, subtracts every certificate and chain referenced by a client SSL profile, and lists the remainder as clean-up candidates.

Configuration also states intent, not what clients actually receive. An iRule can switch the profile, and another device can sit in front. For services that matter, a handshake with the right server name settles it:

```bash
openssl s_client -connect 192.0.2.10:8443 -servername shop.example.com </dev/null \
  | openssl x509 -noout -subject -enddate
```

The tool grew to this shape through a run of small changes, each one a question asked of the previous report: first the SANs, then a device list in a configuration file, the email itself, a clearer subject line, a progress counter, the look-ahead window and, finally, the destination with its port. Starting from what serves traffic turns an inventory into an impact list. Keeping the inventory beside it covers the one case that view cannot see.

## References

- F5, [iControl REST API user guide](https://clouddocs.f5.com/api/icontrol-rest/), including `expandSubcollections` and resource references
- F5, [iControl REST reference: `ltm profile client-ssl`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_ltm_profile_client-ssl.html)
- Sectigo, [What is the ACME protocol?](https://www.sectigo.com/resource-library/what-is-acme-protocol); RFC 8555, [ACME](https://datatracker.ietf.org/doc/html/rfc8555)
- RFC 5280, [Subject alternative name](https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.6)
