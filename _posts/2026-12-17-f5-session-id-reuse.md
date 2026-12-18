---
layout: post
title: Why I stopped using the F5 session ID as a database key
date: 2026-12-17 12:00
author: har-singh
comments: true
categories: [f5]
---

In November I was quite sure a session ID was unique. A VPN session could span several rotated log files, so using that ID to bring the records together in SQLite seemed perfectly reasonable.

In December I asked a different question. If I see a session being deleted twice, what happened in between?

Across eight logs, nine identifiers had two deletion events. Seven also had two distinct starts. In three cases both deletions were on the same day. Adding the date to the key wasn't going to be enough.

## Two different jobs for an ID

Here's a simplified example:

```text
08:00  ID A  start
08:20  ID A  deleted
13:00  ID A  start
13:05  ID A  deleted
```

Taking the earliest start and latest end gives five hours and five minutes. The two sessions actually lasted 25 minutes in total.

I now distinguish the identifier printed by the appliance from the database key for an individual session. The parser keeps fragments from the source files and uses lifecycle events to group them. A repeated deletion is a reason to investigate; on its own it doesn't tell me where to split the records.

Changing the primary key was the easy part. An old row containing only the earliest start, latest end and a yes/no deletion flag can't tell me what happened at 13:00. For that I need the source events.
