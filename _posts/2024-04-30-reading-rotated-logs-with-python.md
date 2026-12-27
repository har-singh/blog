---
layout: post
title: "Reading plain and gzip-compressed rotated logs in one Python parser"
date: 2024-04-30 12:00
comments: true
categories: [linux]
---

A daily report built from rotated logs had to read two files: yesterday's log, still plain text, and the one before it, already compressed with gzip. The first version opened exactly those two names and kept only "yesterday's" rows. Rewriting it to take any list of files, detect compression from each file's content, and split the results by the date in each log line made it able to catch up on missed days and reprocess archives with the same code.

## The situation

The report counts VPN users per day from F5 BIG-IP Access Policy Manager (APM) logs: how many distinct users connected, from which kinds of network and through which listener. A scheduled job copied the logs from the appliance, parsed them and appended one row per day to a CSV file that fed a small web page of charts.

The appliance rotates its logs daily. The most recent rotated file, `apm.1`, stays plain text, and older ones are compressed: `apm.2.gz`, `apm.3.gz` and so on. Leaving the newest rotation uncompressed is what logrotate's `delaycompress` option does, so the pattern is common on Linux systems. A VPN session can start late one evening and end the next morning, so a day's sessions are not confined to one file.

## What the first version assumed

The first parser opened `apm.1` with `open()` and `apm.2.gz` with `gzip.open()`, joined the lines, parsed them and then filtered to yesterday:

```python
df_conn = df_conn[df_conn["timestamp"].dt.day == yesterday.day]
```

That worked while the job ran every day. It built in three assumptions:

- **The file names fixed the format.** Only those two names were read, each with its own opener.
- **The run date fixed the report date.** Rows from any other day were discarded, so a missed run lost a day of data, and reprocessing an old archive produced nothing.
- **`dt.day` is the day of the month.** Comparing it with `yesterday.day` matches the 29th of any month, not one date.

## One reader for both formats

The rewrite takes file names as arguments and decides how to open each one from its content rather than its name. A gzip file begins with the two bytes `1f 8b`, the magic number defined in RFC 1952. My script asked `libmagic` (through the `python-magic` package) for the file type and checked for "compressed"; reading the two bytes directly needs only the standard library:

```python
import gzip

def is_gzip(path):
    with open(path, "rb") as stream:
        return stream.read(2) == b"\x1f\x8b"

def read_lines(paths):
    lines = []
    for path in paths:
        opener = gzip.open if is_gzip(path) else open
        with opener(path, "rt", errors="replace") as stream:
            lines += stream.read().splitlines()
    return lines
```

The `t` in `"rt"` matters. `gzip.open()` defaults to binary mode and returns `bytes`; regular expressions written for the plain file's `str` lines would then fail on the first compressed file. In text mode both openers yield strings, and the parser downstream cannot tell which kind of file a line came from. Content detection also copes with a compressed file that has lost its `.gz` suffix, or a plain file that someone named `.gz`.

All lines go to the parser together. It groups them by APM session ID, so a session that starts in one file and ends in the next is assembled from both.

## Letting the data choose the dates

Instead of filtering to yesterday, the rewrite takes every date present in the parsed data and writes one report per date:

```python
for day in sorted(df_conn["timestamp"].dt.date.unique()):
    day_rows = df_conn[df_conn["timestamp"].dt.date == day]
    day_rows.to_csv(f"apm_user_analysis_{day:%Y-%m-%d}.csv", index=False)
    # ... and append that day's distinct-user counts to the chart data
```

Given `apm.1` and `apm.2.gz` it produces the usual two days; given a week of archives it produces a week. After parsing, each compressed file is renamed by date, from its modification time less one day, to `apm.YYYYMMDD.gz` and moved to an archive directory, so it is not picked up again under its rotating name.

## Caveats

- **Order matters for multi-file sessions.** The parser takes a session's start time from the first line it sees for that session ID. Files should be passed oldest first. Rotation numbers run the other way (`apm.1` is newer than `apm.2.gz`), and a directory listing has no guaranteed order; sorting by modification time is the safest choice.
- **Edge dates are partial.** The oldest and newest dates in a batch may be only partly covered by the files given. A report for such a date should be regenerated once the neighbouring file is available, or omitted.
- **Appending is not idempotent.** Processing the same file twice appends the same day's counts twice to the chart data. The rename into the archive prevents that for the scheduled run, not for a manual rerun.

## References

- IETF, [RFC 1952: GZIP file format specification version 4.3](https://www.rfc-editor.org/rfc/rfc1952.html), section 2.3.1 on the `ID1`/`ID2` bytes
- Python, [`gzip.open`](https://docs.python.org/3/library/gzip.html#gzip.open) and text mode
- logrotate, [manual page](https://man7.org/linux/man-pages/man8/logrotate.8.html), `compress` and `delaycompress`
- [`python-magic`](https://pypi.org/project/python-magic/), a Python interface to `libmagic`
