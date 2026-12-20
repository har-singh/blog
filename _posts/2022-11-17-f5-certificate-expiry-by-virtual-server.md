---
layout: post
title: "F5 BIG-IP: Which service is using the expiring certificate?"
date: 2022-11-17 12:00
author: har-singh
comments: true
categories: [f5]
---

In 2022 I looked after a set of F5 BIG-IP load balancers with many virtual servers. Many of them terminated TLS, so the BIG-IP held the public certificates. Each month, some certificates were due to expire. This post explains how I turned "certificate X expires on the 30th" into "these services, on these addresses and ports, need a new certificate". It also covers why I built the report from the virtual servers rather than from the certificate list.

## The problem

BIG-IP lists its certificates under *System › Certificate Management*. Each entry gives a name, subject and expiry date. That tells you **what** is expiring, but not **where** it is used. A certificate reaches traffic only through a chain of references:

```text
virtual server  →  client SSL profile  →  certificate (and key, chain)
```

Certificate names are chosen by people, so they drift: `www_2021`, `wildcard-new`, `copy_of_shop`. Renewal also needs one more fact. We were moving renewals to Sectigo's ACME service, and its configuration needed the **port** of each service as well as the host name. A certificate inventory does not contain either.

## What I did

I wrote a Python script against the BIG-IP iControl REST API. It walks the chain from the virtual-server end, so every row in the report is a certificate **in use**.

1. **Read every virtual server once, with its profiles expanded.** One call returns all virtual servers with their attached profiles inline, so the script does not make a request for each server:

   ```text
   GET /mgmt/tm/ltm/virtual?expandSubcollections=true
   ```

   Each item includes `name`, `partition`, `destination` (for example `/Common/192.0.2.10:443`) and `profilesReference.items`.

2. **Keep only the client SSL profiles.** These profiles hold the certificate that clients see. The script reads the list of client SSL profiles once, from `/mgmt/tm/ltm/profile/client-ssl`. It then keeps each virtual server's profiles whose names appear in that list.

3. **Follow the certificate reference.** Each client SSL profile has a `certReference.link`. The script follows that link to read the certificate's subject, expiry date and subject alternative names (SANs). The link contains the host name the API used internally, so the script keeps only the path and requests it from the same device:

   ```python
   from urllib.parse import urlparse

   cert_path = urlparse(profile["certReference"]["link"]).path
   cert = session.get(f"https://{mgmt_host}{cert_path}").json()
   ```

4. **Write one row for each virtual server, profile and certificate**, then filter by expiry date. In `--email` mode, the script keeps certificates that expire in the coming month. The number of days is a command-line option. It then sends the rows as a CSV attachment.

The report looks like this (example values):

| Virtual server | Destination | Profile | Subject CN | SANs | Expires |
|---|---|---|---|---|---|
| shop_https | 192.0.2.10:443 | shop_clientssl | *.example.com | *.example.com example.com | 30-Nov-2022 |
| admin_https | 192.0.2.10:8443 | admin_clientssl | *.example.com | *.example.com example.com | 30-Nov-2022 |
| api_https | 192.0.2.20:443 | api_clientssl | api.example.com | api.example.com | 28-Nov-2022 |

The first two rows use the **same certificate**. If I had removed duplicate certificates from the table, I would have lost the second listener. Port 8443 is exactly the kind of service that someone forgets until it breaks. That is why the destination column exists: it was requested in the issue tracker because the ACME configuration needed the port.

## What I learnt

- **Start from what serves traffic.** An inventory answers "what do we have?". An outage needs the answer to "what will break?". Starting at the virtual servers answers the second question directly.
- **Keep the inventory too.** Starting at the virtual servers cannot find a certificate that nothing uses. I added a separate check that compares every certificate on the device with those referenced by client SSL profiles. It lists the unused certificates, which are candidates for clean-up.
- **The configuration tells you what to expect, not what clients receive.** The configuration can reference a certificate that an iRule or another device overrides. For important services, it is worth connecting with the right server name, then comparing:
  `openssl s_client -connect 192.0.2.10:8443 -servername shop.example.com </dev/null | openssl x509 -noout -subject -enddate`
- **Build it in small steps.** The tool grew over a month in small pull requests. First, I added SANs to the export. Then I added a device list in a configuration file, the monthly email, a clear subject line, a progress counter, a configurable number of days, the destination address, and finally the port in the email. Each change came from a question someone asked about the previous report.

## References

- F5, [iControl REST API user guide](https://clouddocs.f5.com/api/icontrol-rest/), including `expandSubcollections` and resource references
- F5, [iControl REST reference: `ltm profile client-ssl`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_ltm_profile_client-ssl.html)
- Sectigo, [What is the ACME protocol?](https://www.sectigo.com/resource-library/what-is-acme-protocol); RFC 8555, [ACME](https://datatracker.ietf.org/doc/html/rfc8555)
- RFC 5280, [Subject Alternative Name](https://datatracker.ietf.org/doc/html/rfc5280#section-4.2.1.6)
