---
layout: post
title: Finding a link I remember from a newsletter
date: 2024-08-16 12:00
author: har-singh
comments: true
categories: [blog]
---

I can often remember what an article was about and even which section of a newsletter it appeared in. Remembering the issue number is another matter.

I experimented with parsing saved HTML newsletters into SQLite. The useful decision was the size of a row.

One row per newsletter gives me the entire issue when I search. One row per URL loses the paragraph explaining why the link was interesting. I settled on storing the content of an item with its section, issue, date, source filename and links.

```sql
SELECT number, section, substr(content, 1, 120) AS preview,
       links, filename
FROM content
WHERE content LIKE '%certificate%'
ORDER BY date DESC;
```

This is a perfectly adequate starting point for a small collection. It also gives me a way to check the parser: pick an item with two links and compare the row with the saved HTML.

If a layout change causes the parser to miss half an issue, a faster search engine won't help. Being able to open the original file and see what was missed will.
