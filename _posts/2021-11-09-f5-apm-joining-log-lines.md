---
layout: post
title: "Matching VPN usernames to client IPs in F5 APM logs"
date: 2021-11-09 12:00
comments: true
categories: [f5]
---

F5 BIG-IP Access Policy Manager (APM), the module that authenticates remote-access users, logs the client IP address and the username of every VPN login, but on different lines. Pairing those lines by position gives plausible, wrong answers; pairing them by **session ID** gives the right ones. A `grep`, a `sed` and a Python dictionary turn the log into a CSV of username and client IP for each login.

## Why line order misleads

The address is logged when a session starts. The username follows a few messages later, once the user has typed it. In between, other sessions log their own lines, so the log is **interleaved**: many conversations written in turn to one file. With documentation addresses:

```text
/Common/vpn_ap:Common:0ecfb3e6: New session from client IP 203.0.113.7 (ST=London/CC=GB/C=EU) at VIP 192.0.2.10 Listener /Common/vpn_vs (Reputation=Unknown)
/Common/vpn_ap:Common:3c9c3026: New session from client IP 198.51.100.24 (ST=Birmingham/CC=GB/C=EU) at VIP 192.0.2.10 Listener /Common/vpn_vs (Reputation=Unknown)
/Common/vpn_ap:Common:3c9c3026: Username 'bob'
/Common/vpn_ap:Common:0ecfb3e6: Username 'alice'
```

Pairing addresses and usernames in the order they appear would match 203.0.113.7 with `bob`. Every APM message, however, carries the access profile and an eight-hex-digit session ID. That ID is the *join key*, the field shared by related records, and the task reduces to grouping by it.

## Shell to sift, Python to assemble

`grep` and `sed` discard the irrelevant majority of a large log and trim each remaining line to `session_id: message`:

```bash
grep -E "New session from client IP|Username '" apm \
  | sed -E 's/.*:Common:([0-9a-f]{8}): /\1: /' > apm.log
```

Python then builds one dictionary per session, filling in fields in whatever order their lines arrive:

```python
import re

sessions = {}
for line in open("apm.log"):
    sid, message = line.rstrip("\n").split(":", 1)
    row = sessions.setdefault(sid, {})
    if "client IP" in message:
        row["client_ip"] = re.search(r"\d{1,3}(?:\.\d{1,3}){3}", message).group(0)
    elif (m := re.search(r"'(.*?)'", message)):
        row["username"] = m.group(1)
```

Writing the CSV is a loop over `sessions.items()`, with the session ID as the first column:

```text
session_id,client_ip,username
0ecfb3e6,203.0.113.7,alice
3c9c3026,198.51.100.24,bob
```

## Keeping the CSV truthful

- **Keep the key.** The session ID in each row leads straight back to the raw lines behind it, so a surprising result can be checked.
- **Leave gaps blank.** A session that ends before the user types a name gets an empty `username` cell. Filling it from a neighbouring line repeats the positional error the dictionary exists to prevent.
- **A username is a claim, not a login.** The `Username` line records what was typed at the logon page, not whether authentication succeeded. A report of *successful* logins also needs the line that records the access policy result.
- **Mind the key's lifetime.** Eight hex digits give about four billion values, ample within one day's log. Across weeks of rotated logs, check for repeated IDs before treating them as unique.

The same approach fits any log in which records about one entity arrive scattered: find the identifier they share, group by it, and keep it in the output.

## References

- F5, [BIG-IP Access Policy Manager](https://www.f5.com/products/big-ip-services/access-policy-manager)
- Python, [`dict.setdefault`](https://docs.python.org/3/library/stdtypes.html#dict.setdefault), [`re`](https://docs.python.org/3/library/re.html) and [`csv`](https://docs.python.org/3/library/csv.html)
