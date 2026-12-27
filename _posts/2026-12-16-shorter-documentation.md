---
layout: post
title: "Shortening a handover email without losing its reference table"
date: 2026-12-16 12:00
comments: true
categories: [blog]
---

I asked a coding assistant to make a handover email shorter, and it removed the one part a recipient would come back for: a small table of the workspace name, URLs and access groups. The table had looked like repetition of the steps below it. A handover is read twice, once to follow and later to look something up, and the lookup needs the values in one place; shortening should cut words that repeat, not data that does.

## The handover

The email goes to a team that has just been given its own workspace on a shared API gateway, a workspace in Azure API Management. Two kinds of reader receive it: **admins**, who sign in to the Azure portal to build and publish APIs, and **subscribers**, who find the published APIs in a developer portal and call them through the gateway. It has to tell both what they now have and what to do first.

I had asked whether the draft worked for someone seeing this for the first time, then asked for it to be shorter and easier to read.

## What "shorter" removed

The shortened version was about twenty lines shorter, and the steps read well. Then I looked for the gateway URL. It was still there, but only inside an example `curl` command. The workspace and group names were still there, but scattered through the instructions. The table near the top that had listed them together was gone.

The assistant had treated the table as duplication: every value in it also appeared somewhere in the steps. For a first, top-to-bottom reading, that is true. For the second visit, when a subscriber wants the gateway URL to paste into a client, or an admin wants the exact group name, the table is the only place to find it at a glance.

## The structure that worked

I asked for the table back, with about 300 words as a guide rather than a cap, and then for a rewrite with a proper opening and closing. The result has four parts:

1. One opening paragraph: what the team now has, and who owns what.
2. A reference table:

   | Item | Details |
   |---|---|
   | Workspace | **Catalogue** in **apim-example** |
   | Gateway URL | `https://api.example.com` |
   | Developer portal | `https://developer.example.com` |
   | VPN for API calls | The organisation's VPN |
   | Admin group | Catalogue admins (just-in-time activation) |
   | Subscriber group | Catalogue subscribers |

3. Separate sections for admins and subscribers, so each audience goes straight to its own steps.
4. A closing that says how to ask for help: reply with the step reached and the error seen, and leave out keys.

In documentation terms the email combines two kinds of text: **reference**, facts to look up, and a **how-to**, steps to complete a task. Merging the reference into the how-to made the email shorter and the facts harder to find.

## Where the VPN applies

One correction came from domain knowledge, not length. The draft told admins to connect to the VPN before signing in to the Azure portal. The VPN is needed only for the **data plane**, calling APIs through the gateway; the **control plane**, managing the workspace in the Azure portal, does not need it. Once the table labelled the row "VPN for API calls", a separate sentence saying "You do not need the VPN to manage the workspace" was the genuine repetition, and it could go.

## Checking a shortened document

Word count measured the first attempt as a success. A better check is to repeat a task the original document supported against the new one: find the gateway URL, find the subscriber group's name, follow the link to the portal. If any of those takes longer than before, the cut removed content, not padding.

## References

- [Diátaxis](https://diataxis.fr/), on [reference](https://diataxis.fr/reference/) and [how-to guides](https://diataxis.fr/how-to-guides/)
- Microsoft, [Workspaces in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/workspaces-overview)
- Microsoft, [Azure control plane and data plane](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/control-plane-and-data-plane)
- Microsoft, [What is Microsoft Entra Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- Mark Baker, [*Every Page Is Page One*](https://xmlpress.net/publications/eppo/)
