---
layout: post
title: "F5 APM logs: joining a username to its client IP by session ID"
date: 2021-11-09 12:00
author: har-singh
comments: true
categories: [f5]
---

The request sounds trivial: a CSV listing, for each VPN login, the username and the client IP address it came from. F5 BIG-IP Access Policy Manager (APM), the module that authenticates remote-access users, records both. It does not record them on the same line. The address appears when a session starts, and the username appears a few messages later, once the user has typed it. In between, dozens of other sessions log their own lines. The log is **interleaved**: many conversations written in turn to one file.

## The join key hiding in every line

Each APM message names the access profile and an eight-hex-digit session ID. With documentation addresses, the relevant lines look like this:

```text
/Common/vpn_ap:Common:0ecfb3e6: New session from client IP 203.0.113.7 (ST=London/CC=GB/C=EU) at VIP 192.0.2.10 Listener /Common/vpn_vs (Reputation=Unknown)
/Common/vpn_ap:Common:3c9c3026: New session from client IP 198.51.100.24 (ST=Birmingham/CC=GB/C=EU) at VIP 192.0.2.10 Listener /Common/vpn_vs (Reputation=Unknown)
/Common/vpn_ap:Common:3c9c3026: Username 'bob'
/Common/vpn_ap:Common:0ecfb3e6: Username 'alice'
```

Pairing lines by position would match 203.0.113.7 with `bob`. The result is plausible, tidy and wrong. The session ID is the *join key*, the field shared by related records, and the whole task reduces to grouping by it.

## Shell to sift, Python to assemble

The work splits naturally between the two tools. `grep` and `sed` are unbeatable at discarding the irrelevant majority of a large log and trimming each survivor to `session_id: message`:

```bash
grep -E "New session from client IP|Username '" apm \
  | sed -E 's/.*:Common:([0-9a-f]{8}): /\1: /' > apm.log
```

Python then builds one dictionary per session, filling in fields as their lines arrive, in whatever order they arrive:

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

Writing the CSV is then a loop over `sessions.items()`, with the session ID kept as the first column:

```text
session_id,client_ip,username
0ecfb3e6,203.0.113.7,alice
3c9c3026,198.51.100.24,bob
```

## Small decisions that keep the output truthful

- **Keep the key.** The session ID in the CSV is the fastest route back to the raw lines behind any row. Without it, a surprising result cannot be checked.
- **Blank, never borrowed.** A session that ends before the user types a name gets an empty `username` cell. Filling it from a neighbouring line is exactly the positional error the dictionary exists to prevent.
- **A username is a claim, not a login.** The `Username` line records what was typed at the logon page, not whether authentication succeeded. A report of *successful* logins needs the session's outcome as well, from the line that records the access policy result.
- **Mind the key's lifetime.** Eight hex digits, about four billion values, are ample within one day's log. Joining across weeks of rotated logs, a repeated ID is worth checking before it is trusted as unique.

The pattern is older than F5: whenever records about one entity arrive scattered and interleaved, find the identifier they share, group by it, and keep it in the output.

## References

- F5, [BIG-IP Access Policy Manager](https://www.f5.com/products/big-ip-services/access-policy-manager)
- Python, [`dict.setdefault`](https://docs.python.org/3/library/stdtypes.html#dict.setdefault), [`re`](https://docs.python.org/3/library/re.html) and [`csv`](https://docs.python.org/3/library/csv.html)
