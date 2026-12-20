---
layout: post
title: "F5 BIG-IP: Which service is using the expiring certificate?"
date: 2022-11-17 12:00
author: har-singh
comments: true
categories: [f5]
---

An email tells me a certificate expires next month. My first question is usually which service uses it. The certificate name on BIG-IP doesn't always help.

I started with an export of the certificates and added the subject alternative names (SANs). These tell me which names a certificate covers. They still don't tell me where it's in use.

## Start at the virtual server

For client-side TLS, I can follow the configuration in the other direction:

1. Read the virtual server's name, partition and destination, including the port.
2. Find the client SSL profiles attached to it.
3. Follow the certificate references in each profile and add the subject, SANs and expiry date.

Here's why I want the port in the email. These are example values:

| Destination | Profile | Certificate |
|---|---|---|
| 192.0.2.10:443 | shop | wildcard |
| 192.0.2.10:8443 | admin | wildcard |

One renewal, two listeners to check. Removing duplicate certificates from this table would lose half the useful information.

I still want a separate certificate inventory. Starting at the virtual server won't find an unattached certificate. And the configuration tells me what to expect; a TLS connection with the right server name tells me what the client actually gets.
