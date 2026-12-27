---
layout: post
title: "FastAPI: an empty form field is not a missing integer"
date: 2026-05-29 10:00
comments: true
categories: [blog]
---

A query parameter declared as `Optional[int] = None` in FastAPI accepts a request that leaves the parameter out, but rejects one that sends it empty. An HTML form sends `?yearGroup=` when its "All" option is selected, so the page's own filter returned HTTP 422. The fix is to decide, before validation, what an empty value means, and to keep that decision separate from what a malformed value means.

## The page

The page was an exercise library in a small FastAPI and Jinja application that prints learning exercises for children. A filter form above the list submits by `GET` to the same page:

```html
<form method="GET" action="/library">
  <select name="yearGroup">
    <option value="">All Year Groups</option>
    <option value="1">Year 1</option>
    <option value="7">Year 7</option>
  </select>
  <select name="subject">
    <option value="">All Subjects</option>
    <option value="Maths">Maths</option>
  </select>
  <button>Filter</button>
</form>
```

Opening `/library` directly listed every exercise. Choosing a subject and leaving the year on "All" produced this instead:

```text
GET /library?yearGroup=&subject=Maths&difficulty=

{"detail":[{"type":"int_parsing","loc":["query","yearGroup"],
  "msg":"Input should be a valid integer, unable to parse string as an integer",
  "input":""}]}
```

## Missing is not empty

A browser submitting a form includes every named control, and a selected option with `value=""` produces `yearGroup=` in the query string. The two URLs below look the same to someone who has not chosen a year, but they reach the application differently:

| URL | `yearGroup` received |
|---|---|
| `/library` | absent |
| `/library?yearGroup=` | present, the empty string |

FastAPI applies a parameter's default only when the parameter is absent. A present value goes to Pydantic for validation, and the empty string is not an integer. `Optional[int]` does not help: it allows the value `None`, which comes from the default, not from the request. The first attempted fix, adding an explicit `Optional[int]` annotation, failed for this reason.

The other two filters, `subject` and `difficulty`, were declared as `str`. They accepted the empty string, and the handler's `if subject:` test treated it as "no filter", so only the integer parameter failed.

## The fix and its side effect

The change accepted `yearGroup` as a string and converted it in the handler, on both the HTML page and the JSON API:

```python
@router.get("/library", response_class=HTMLResponse)
async def library(request: Request, yearGroup: Optional[str] = None, ...):
    year = int(yearGroup) if yearGroup and yearGroup.isdigit() else None
    query = {}
    if year:
        query["yearGroup"] = year
    ...
```

The form now works. But the same expression treats `yearGroup=seven` exactly like a blank: the filter is dropped and every year group is returned. A client that sends a malformed value gets more results than it asked for, with no sign that its filter was ignored.

## Four inputs, three outcomes

Writing out the cases side by side separates the two decisions:

| Input | Intended result |
|---|---|
| absent | All year groups |
| empty | All year groups |
| `7` | Only Year 7 |
| `seven` | 422, explaining that a whole number is required |

A handler that keeps the last row as an error:

```python
@app.get("/library")
def library(yearGroup: Optional[str] = None):
    if yearGroup is None or yearGroup == "":
        year = None
    elif yearGroup.isdigit():
        year = int(yearGroup)
    else:
        raise HTTPException(422, "yearGroup must be a whole number")
    ...
```

The same table can be met declaratively: a Pydantic `BeforeValidator` maps `""` to `None` before integer validation runs.

```python
from typing import Annotated
from fastapi import Query
from pydantic import BeforeValidator

EmptyAsNone = BeforeValidator(lambda v: None if v == "" else v)

@app.get("/library")
def library(yearGroup: Annotated[int | None, EmptyAsNone, Query()] = None):
    ...
```

Against a small test application with FastAPI 0.136 and Pydantic 2.13, both versions give the four results in the table. The validator version keeps the parameter an integer in the generated OpenAPI schema, and `seven` still fails with Pydantic's `int_parsing` error.

The browser could also avoid sending the empty value, for example by disabling empty controls in a submit handler, since disabled controls are not submitted. That fixes the form but not other clients of the JSON API, so the server has to make the distinction anyway.

## References

- FastAPI, [Query parameters: optional parameters](https://fastapi.tiangolo.com/tutorial/query-params/#optional-parameters)
- FastAPI, [Handling errors: `HTTPException`](https://fastapi.tiangolo.com/tutorial/handling-errors/)
- Pydantic, [Validators: before validators](https://docs.pydantic.dev/latest/concepts/validators/#field-before-validator)
- WHATWG, [HTML Standard: constructing the form data set](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#constructing-the-form-data-set)
- MDN, [422 Unprocessable Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/422)
