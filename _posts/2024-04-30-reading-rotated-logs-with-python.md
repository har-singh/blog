---
layout: post
title: Reading plain and compressed VPN logs with the same Python parser
date: 2024-04-30 12:00
author: har-singh
comments: true
categories: [linux]
---

Yesterday's log is plain text. The one before it has already been compressed. The VPN session I'm looking at started in one file and finished in the other.

I don't want two parsers, and I don't need to unpack the archive to disk.

```python
import gzip
from pathlib import Path

def log_lines(paths):
    for path in map(Path, paths):
        opener = gzip.open if path.suffix == ".gz" else open
        with opener(path, "rt", encoding="utf-8") as stream:
            for number, line in enumerate(stream, 1):
                yield path.name, number, line.rstrip("\n")
```

The important letter is `t`. Without text mode, `gzip.open()` reads bytes. A regular expression that worked against a string in the active log can then fail on the first archived file.

## File order matters

I'd pass the files in chronological order, oldest first. Alphabetical order puts `apm.10.gz` before `apm.2.gz`, and the unsuffixed file is usually the newest.

I also like keeping the filename and line number. When a report gives me an unexpected session duration, I can go back to the two events it used rather than searching the entire archive again.
