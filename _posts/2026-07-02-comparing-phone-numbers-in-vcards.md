---
layout: post
title: "Comparing phone numbers across vCard exports with E.164"
date: 2026-07-02 12:00
comments: true
categories: [blog]
---

Matching contacts between an Android export and an iPhone export means matching phone numbers written in different ways: `07700 900123` in one file, `+44 7700 900123` in the other. Stripping punctuation leaves two different strings. Parsing each number with a phone-number library and storing its E.164 form alongside the original text gave a reliable comparison key, and made explicit the one assumption the conversion needs: which country a number without a country code belongs to.

## The comparison

I exported my contacts from Google Contacts and from iCloud as vCard files and loaded both into MongoDB, 615 contacts from one and 814 from the other. A comparison page puts the two sides next to each other: contacts matched across both, contacts only on Android and contacts only on the iPhone. Matching tries phone numbers first and falls back to the formatted name.

A vCard holds each number in a `TEL` property. vCard 4.0 recommends a `tel:` URI as the value, but the exports were older vCard versions, where the value is free text typed by whoever created the contact:

```text
BEGIN:VCARD
VERSION:3.0
FN:Alex Example
TEL;TYPE=CELL:07700 900123
END:VCARD
```

## Why stripping is not enough

Removing everything except digits turns the two forms into `07700900123` and `447700900123`. The first comparison used the last ten digits of each, which happens to work for UK mobile numbers but encodes an assumption about number length and ignores the country code altogether.

**E.164** is the ITU-T format for international numbers: a `+`, the country calling code and the national significant number, with no trunk prefix (the leading `0` used inside the UK) and at most 15 digits. Both forms above become `+447700900123`. Converting national forms needs the numbering rules for each country, which is what Google's libphonenumber library holds; its Python port is `phonenumbers`.

## Two fields per number

At import, each number keeps the original text for display and gains the E.164 form for comparison, with a validity flag:

```python
import phonenumbers

DEFAULT_REGION = "GB"

def phone_entry(raw):
    entry = {"value": raw}
    try:
        parsed = phonenumbers.parse(raw, DEFAULT_REGION)
        entry["e164"] = phonenumbers.format_number(
            parsed, phonenumbers.PhoneNumberFormat.E164)
        entry["valid"] = phonenumbers.is_valid_number(parsed)
    except phonenumbers.NumberParseException:
        entry["e164"] = None
        entry["valid"] = False
    return entry
```

Applied to a few inputs:

| Input | `e164` | `valid` |
|---|---|---|
| `07700 900123` | `+447700900123` | false |
| `+44 7700 900123` | `+447700900123` | false |
| `(07700) 900-123` | `+447700900123` | false |
| `045 800 4706` | `+44458004706` | false |
| `*123#` | none | false |

The first three show the point: three spellings, one key. They are reported invalid because Ofcom reserves the 07700 900xxx range for drama and documentation, and libphonenumber does not treat a reserved range as a real mobile number. That is a useful reminder that parsing and validation are separate results, and that the stored key is still usable for matching when the flag is false.

## The default region

A number with a `+` carries its country code. A national number does not, and the parser has to be told which country to assume. I used Great Britain, since most contacts are UK numbers. The fourth row shows the cost: `045 800 4706` is an Italian landline written without `+39`, and with a GB default it becomes a non-existent UK number. Parsed with region `IT`, it becomes `+390458004706` and is valid. A default region is an assumption about the whole address book, and the validity flag is the cheapest way to find where it does not hold.

Across both exports, 1,955 of 1,968 numbers converted to E.164. The 13 that did not were not phone numbers: service codes such as `*123#`, a bare `+39`, and email addresses typed into a phone field. Keeping the original text means each can be inspected, corrected at source or reparsed with a different region, without re-exporting anything.

## A match is evidence, not identity

The comparison page highlights contacts whose numbers match; it does not merge them. Two people can share a home landline, and several colleagues can list the same switchboard. A shared E.164 number says two records refer to the same line, and leaves the decision about whether they are the same person to whoever is reading the page.

## References

- ITU-T, [Recommendation E.164: The international public telecommunication numbering plan](https://www.itu.int/rec/T-REC-E.164)
- Google, [libphonenumber](https://github.com/google/libphonenumber)
- David Drysdale, [`phonenumbers` Python library](https://github.com/daviddrysdale/python-phonenumbers)
- IETF, [RFC 6350: vCard Format Specification, section 6.4.1 (TEL)](https://www.rfc-editor.org/rfc/rfc6350.html#section-6.4.1)
- Ofcom, [Telephone numbers for drama and documentation](https://www.ofcom.org.uk/phones-and-broadband/phone-numbers/numbers-for-drama)
