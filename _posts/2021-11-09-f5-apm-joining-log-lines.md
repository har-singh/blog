---
layout: post
title: Getting a username and client IP onto the same row from F5 APM logs
date: 2021-11-09 12:00
author: har-singh
comments: true
categories: [f5]
---

I wanted a simple CSV with a username and client IP. The two values were in different log messages, interleaved with messages from other sessions.

Here's a made-up example of the problem after stripping out the surrounding text:

```text
A  client_ip  192.0.2.1
B  client_ip  192.0.2.2
B  username   example-two
A  username   example-one
```

Pairing the first address with the first username would produce two plausible but incorrect rows.

I used the shell to narrow down the messages and a Python dictionary to bring the fields together. For a short extract containing one occurrence of each session, the essential bit looks like this:

```python
sessions = {}
for session_id, field, value in events:
    row = sessions.setdefault(session_id, {})
    row[field] = value
```

I kept the session ID in the CSV as well. It's the quickest route back to the lines behind a result.

If a username is missing, I'd rather leave that cell blank than borrow the next one in the log. And a username appearing in a message doesn't necessarily mean the login succeeded. For a successful-login report I need evidence of the outcome too.
