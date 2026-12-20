---
layout: post
title: Comparing phone numbers from two vCard exports
date: 2026-07-02 12:00
author: har-singh
comments: true
categories: [blog]
---

I wanted to compare contacts from Android and iOS exports. The same phone number could appear in national format in one file and international format in the other.

Removing spaces and brackets doesn't solve that problem. For example, using a UK number reserved for illustration:

```text
07700 900123
+44 7700 900123
```

Even after stripping everything except digits, the two strings differ.

I used a phone-number library at import time and kept two fields: the original value for display and an E.164 representation for comparison. In this example the comparison value is `+447700900123`.

## What about the country?

An international number carries its country calling code. A national number needs context. I used Great Britain as the default region for my imports. That choice wouldn't suit every address book.

If a value can't be parsed, keeping the original means I can inspect it or try again with better information.

I also wouldn't merge contacts just because the normalised numbers match. Two people can share a home number, or several colleagues can list the same switchboard. A match is useful evidence for a comparison screen, not proof of identity.
