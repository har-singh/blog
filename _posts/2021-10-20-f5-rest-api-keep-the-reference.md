---
layout: post
title: "Following F5 iControl REST links with kind and selfLink"
date: 2021-10-20 12:00
comments: true
categories: [f5]
---

Every object that F5 BIG-IP's iControl REST API returns carries two fields beside its configuration: `kind`, which names the object's type, and `selfLink`, which is the URL of the object itself. Sub-collections, such as the profiles attached to a virtual server, are reachable through a `...Reference.link` field. I had been extracting names and throwing the rest away; once I needed to walk from a virtual server to its client SSL profile, the links were the only reliable way back. Keep them, and reuse their *path* against the device rather than the URL as written, because the host in every link is `localhost`.

## The task

Certificates on the BIG-IP load balancer were renewed by hand. An earlier Python script already listed virtual servers with the expiry date of their certificates; the next step was to find, for each virtual server, the **client SSL profile**, the profile that terminates TLS from the client and names the certificate and key. From there the script could generate a certificate signing request (CSR) on the device.

The chain runs virtual server → attached profiles → client SSL profile → certificate. iControl REST exposes each step as a separate resource, so the script has to follow references from one response to the next.

## What a response carries

A virtual server, trimmed to the fields that matter here (synthetic names, BIG-IP 14.1):

```json
{
  "kind": "tm:ltm:virtual:virtualstate",
  "name": "app_vs",
  "partition": "Common",
  "fullPath": "/Common/app_vs",
  "selfLink": "https://localhost/mgmt/tm/ltm/virtual/~Common~app_vs?ver=14.1.4",
  "profilesReference": {
    "isSubcollection": true,
    "link": "https://localhost/mgmt/tm/ltm/virtual/~Common~app_vs/profiles?ver=14.1.4"
  }
}
```

| Field | What it gives |
|---|---|
| `kind` | The object's type. A virtual server is `tm:ltm:virtual:virtualstate`; a collection ends in `collectionstate`. Useful when a function receives JSON and must check what it was given. |
| `selfLink` | The canonical URL of this object, with the partition already encoded. |
| `profilesReference.link` | The URL of the sub-collection of profiles attached to this virtual server. |
| `fullPath` | The name qualified by partition; unique where `name` is not. |

Two details in the links save work. The partition path `/Common/app_vs` appears as `~Common~app_vs`, because iControl REST replaces `/` with `~` in object names within a URI; building that string by hand from `name` and `partition` is a small, avoidable source of 404s. And the host is `localhost`, the API's view of itself, not the address the script connected to.

## Reusing a link

Taking only the path from a link and prepending the device address handles the `localhost` problem. `urlsplit` separates the parts without string slicing:

```python
from urllib.parse import urlsplit

link = "https://localhost/mgmt/tm/ltm/virtual/~Common~app_vs/profiles?ver=14.1.4"
parts = urlsplit(link)
print(parts.path)   # /mgmt/tm/ltm/virtual/~Common~app_vs/profiles
print(parts.query)  # ver=14.1.4

url = f"https://192.0.2.10{parts.path}"
```

The path omits the query string. The `ver` parameter records the software version that produced the link; the script dropped it, but one that must behave identically across software versions should carry `parts.query` along too. (The script was Python 2, where the same function lives in the `urlparse` module.)

## From virtual server to client SSL profile

The profiles sub-collection lists every profile attached to the virtual server, HTTP, TCP and client SSL alike, each with a `name`, `fullPath`, `context` and its own `selfLink`, but no field saying which kind of profile it is. The script therefore fetches all client SSL profiles once, indexes them in a dictionary, and checks each attached profile against it:

```python
client_ssl = {p["fullPath"]: p for p in get("/mgmt/tm/ltm/profile/client-ssl")["items"]}

for vs in get("/mgmt/tm/ltm/virtual")["items"]:
    profiles_path = urlsplit(vs["profilesReference"]["link"]).path
    for attached in get(profiles_path)["items"]:
        profile = client_ssl.get(attached["fullPath"])
        if profile:
            rows.append({
                "vs_name": vs["name"],
                "vs_selfLink": vs["selfLink"],
                "profile_name": profile["name"],
                "profile_selfLink": profile["selfLink"],
            })
```

One request per virtual server plus one for the whole client SSL collection, instead of one request per attached profile. Keying the dictionary by `fullPath` rather than `name` avoids a clash when two partitions hold profiles with the same short name; my script keyed by `name`, which is safe only while every short name is unique.

The report rows keep `vs_name` and `profile_name` for people to read and the `selfLink` columns for the next script to use. A report that held only short names would force the next step to search for each object again and guess its partition.

## The CSR end of the chain

Creating a CSR on the device is a `POST` to `/mgmt/tm/sys/crypto/csr` with a name, common name, key and optional subject alternative names. The response is the same shape as everything else, with its own `kind` (`tm:sys:crypto:csr:csrstate`) and `selfLink`. Two details matter:

- If `country` is omitted, the CSR is created with `US`.
- The response describes the CSR but does not contain the PEM text. The script retrieved it by running `tmsh list sys crypto csr <name>` through the `/mgmt/tm/util/bash` endpoint, which needs an account allowed to use that endpoint.

## References

- F5, [iControl REST home and API reference](https://clouddocs.f5.com/api/icontrol-rest/)
- F5, API reference for [`ltm virtual`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_ltm_virtual.html), [`ltm virtual profiles`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_ltm_virtual_profiles.html), [`ltm profile client-ssl`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_ltm_profile_client-ssl.html), [`sys crypto csr`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_sys_crypto_csr.html) and [`util bash`](https://clouddocs.f5.com/api/icontrol-rest/APIRef_tm_util_bash.html)
- F5 DevCentral, [iControl REST Cookbook: Virtual Server Profile](https://community.f5.com/t/icontrol-rest-cookbook-virtual-server-profile-ltm-virtual-profiles/68232), with sample `selfLink` and `profilesReference` output
- Python, [`urllib.parse.urlsplit`](https://docs.python.org/3/library/urllib.parse.html#urllib.parse.urlsplit)
