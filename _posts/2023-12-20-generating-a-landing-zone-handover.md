---
layout: post
title: What belongs in a generated Azure landing zone handover?
date: 2023-12-20 12:00
author: har-singh
comments: true
categories: [azure]
---

Once a landing zone exists, the application team needs a few very specific answers. Which subscription do I use? Which group gives me access? Where do I deploy?

Much of this information already exists in the configuration and Terraform outputs. Copying it into an email by hand gives me another opportunity to pick the wrong environment.

I worked on generating a Markdown handover with Python and Jinja. A small example of the split:

```text
Common template     Subscription, environment and support
Workload section    Network and deployment details
Sandbox section     Sandbox-specific instructions
```

The generator can select the relevant section instead of leaving the recipient to decide which half of a generic document applies.

## The second run is the awkward one

If someone adds a useful note to the generated file, should the next run replace it? If the generator skips existing files, how will a changed group name get into the handover?

I'd decide this before adding more fields. A handover sent on a particular day is a record of that day. A document people are expected to consult next month needs a way to stay current. They can start with the same template and still need different treatment.
