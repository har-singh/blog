---
layout: post
title: "Indexing saved newsletters in SQLite, one row per item"
date: 2024-08-16 12:00
comments: true
categories: [blog]
---

I often remember what a newsletter item was about, and roughly where in the issue it sat, but not which issue it was in. Parsing a few years of saved issues into SQLite made them searchable with a single query. The decision that mattered was the size of a row: one row per content block, carrying its issue number, date, section, links and source filename. The parser's warnings turned out to be as useful as the search.

## The collection

The newsletter is a weekly digest of security and AI links with a short comment on each. Every issue is published as a web page, so I downloaded the archive with `curl`, pausing ten seconds between requests, and kept the HTML files as they were. The result was 212 issues from May 2020 to August 2024.

Each page keeps the issue body in one container, `<div id="content-blocks">`. Each direct child of that container is a *block*: a heading, a paragraph of commentary, or an item with one or more links. The header holds the publication date as text such as `June 17, 2024`.

## Choosing the row

Data modellers call the question "what does one row represent?" the **grain** of a table. Three grains were plausible here:

| One row per | Search result | Problem |
|---|---|---|
| Issue | The whole issue | I still have to read it to find the item |
| Link | A bare URL | The comment explaining why the link mattered is lost |
| Block | One item with its comment and links | None for this use |

A block is the unit I remember, so it became the row:

```sql
CREATE TABLE content (
    id       TEXT,  -- the section's anchor, e.g. "discovery"
    section  TEXT,  -- the block's position, e.g. "Section 73"
    content  TEXT,  -- the block's text
    filename TEXT,  -- the saved HTML file
    links    TEXT,  -- JSON array of {"text", "href"}
    date     TEXT,  -- ISO 8601 date from the header
    number   TEXT   -- issue number from the filename
);
```

The parser, written in Python with Beautiful Soup, walks the container's direct children in order. Section headings are blocks too, and newer issues give them an `id` such as `discovery`. The parser remembers the last `id` it saw and stamps it on each following block, so an item inherits the section it appears under.

## A worked example

Given a fragment of a saved issue (synthetic content):

```html
<div id="content-blocks">
  <div id="security"><h2>SECURITY</h2></div>
  <div><p>A walkthrough of certificate pinning failures.
     <a href="https://example.com/pinning">Example Blog</a></p></div>
  <div><p>Two tools for testing TLS configurations:
     <a href="https://example.org/a">tool A</a> and
     <a href="https://example.net/b">tool B</a>.</p></div>
</div>
```

the parser produces three rows, all with `security` as the section:

| id | content | links |
|---|---|---|
| security | SECURITY | `[]` |
| security | A walkthrough of certificate pinning failures. Example Blog | one link |
| security | Two tools for testing TLS configurations: tool A and tool B. | two links |

Finding the item again is a substring search, newest first:

```sql
SELECT substr(content, 1, 80) AS preview, number, date, filename
FROM content
WHERE content LIKE '%pinning%'
ORDER BY number DESC;
```

The second item shows why the link list stays with the text: a row per URL would split it into two rows, neither of which says that the two tools were offered together.

## What the warnings showed

The parser prints a warning when a file lacks the expected header, date or container, and carries on. The full run over 212 files produced 9,141 rows and these gaps:

- 16 files had a header but no date in the expected `Month D, YYYY` form; their 400 rows have no date.
- One file, from an older layout, had neither the header nor the container and produced no rows.
- 88 rows have no issue number, because the number is taken from three consecutive digits in the filename and one file was named differently.
- 1,813 rows are empty: spacer and layout blocks with no text.
- Only 33 issues, all from 2024, have `id` attributes on their headings. More than two thirds of rows therefore have no section.

None of these stops the search from working, but each limits a different query: filtering by date silently drops 16 issues, and filtering by section only works for the most recent layout. Keeping `filename` on every row makes each gap checkable: open the original file and compare it with its rows.

## Limits

`LIKE '%term%'` scans every row and matches substrings, so `pin` also finds `pinning` and `spinning`. For about 9,000 rows the scan is instant. SQLite's FTS5 extension would add word-based matching and ranking if the collection or the queries outgrow it.

The `links` column holds JSON text, which SQLite's `json_each` can expand when I want to search by domain rather than by comment.

A faster search engine would not recover the items a layout change hid from the parser. The warnings, and the source filename on every row, are what show which issues need a different parsing rule.

## References

- SQLite, [The LIKE, GLOB, REGEXP, MATCH and extract operators](https://www.sqlite.org/lang_expr.html#like)
- SQLite, [FTS5 extension](https://www.sqlite.org/fts5.html)
- SQLite, [JSON functions: `json_each`](https://www.sqlite.org/json1.html#jeach)
- Beautiful Soup, [Documentation](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- Kimball Group, [Declare the grain](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/)
