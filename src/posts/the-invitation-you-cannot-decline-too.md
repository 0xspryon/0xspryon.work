---
title: 'The Invitation You Cannot Decline: Part Two'
titleHtml: 'The Invitation You Cannot Decline: <em>Part Two</em>'
summary: "A newsroom had protected recipients from oversized invitation lists, but the sender could request their entire history at once. That was enough to exhaust the server's workers."
standfirst: 'The incoming list had a page-size limit. The outgoing list let me choose my own.'
date: '2026-12-16'
tag: 'WRITEUP'
readingMinutes: 8
status: 'DISCLOSED'
chip: 'WRITEUP'
---

## 01_THE_SAME_NEWSROOM

This is another finding at the digital news publisher from [One GET, One Read](/writing/one-get-one-read/).

It followed the same pattern as [The Invitation You Cannot Decline](/writing/the-invitation-you-cannot-decline/): collaboration requests accumulated in a list, and reading too many at once exhausted memory. That post covers the memory measurements. Here, the interesting part was finding a different route to the same failure.

I'd just spent a fortnight investigating co-researcher invitations on the other platform. When I returned to the newsroom, a feature I'd passed over months earlier caught my attention.

## 02_THE_PULL_REQUEST_IN_A_NEWSROOM

The workflow involved three roles. **Field agents** reported from the scene and drafted articles. **Desk agents** edited the drafts into publishable copy. The **chief editor** approved publication.

An article moved through them like this:

```text:FLOW
field agent -> drafts the article
      |
      +-- invite --> desk agent
      |              (must accept before editing)
      |                    |
      |                    +-- invite --> chief editor
      |                                   (must accept)
      |                                   approve = published
      |
      +-- invite -------------------------> chief editor
            (field agents may also go direct)
```

It reminded me of a pull request: finish a draft, ask someone to review it, and publish once it's approved. The newsroom added an access step. Each recipient had to accept the invitation before they could work on the article.

Invitations were therefore a required part of the editorial process. Blocking them could stop an article from reaching publication.

## 03_THE_DEAD_END

I first tried the idea from the previous platform: could enough incoming invitations break the recipient's list and stop them working?

The incoming list was already paginated on the server, with a default of one hundred entries per page. The server bounded the result set before returning it, so a growing queue didn't force the recipient to load everything.

That ruled out the path I'd used before. I left it alone for a while, then came back to a detail that still bothered me: I could keep creating invitations. They were stored somewhere, and the recipient wasn't the only person who could read them.

## 04_THE_OTHER_LIST

I had overlooked the sender's view.

Senders could list every collaboration request they'd issued and see whether it was pending, accepted, or declined. A field agent used that view to see which drafts the desk had picked up and which still needed attention.

That list also used pagination:

```text:PAGING
GET /collaborations/sent?page=1&page_size=20
    (the UI sends 20; nothing on the server caps it)
```

But the server accepted `page_size` without an upper bound. The interface requested 20 rows; a direct request could ask for as many as I wanted.

I didn't need to make the recipient load an oversized list. I could create the rows and then request them through my own account.

## 05_SET_THE_PAGE_SIZE_TO_A_MILLION

A large collection of outgoing invitations was enough. They could be addressed to different recipients and still appear together in the sender's history. Requesting that full history looked like this:

```text:KILL
GET  /collaborations/sent?page=1&page_size=1000000
```

Reading the oversized result set exhausted a worker's memory.

The important difference from the bug bounty platform was recovery. There, dead workers were replaced automatically and the service stayed up. **Here, workers weren't automatically restarted.**

Triage later told me there were ten workers, with the reverse proxy distributing requests across them. That made the potential impact much wider:

```text:ARITHMETIC
  10 workers, round-robin at the proxy
   1 oversized request  ->  1 worker gone
  10 oversized requests ->  no workers left
                        ->  nobody can use the application
```

Once enough rows existed, ten oversized reads could exhaust the pool. It didn't require a sustained flood of traffic.

I didn't test the ten-worker failure myself. The worker count and lack of automatic restarts came from triage after submission. My initial report was based on the unbounded `page_size` and the memory cost of reading the accumulated rows.

## 06_THE_RATE_LIMIT_THAT_WAS_NOT

Accumulating those rows should have been the difficult part. The application had a rate limit, but it wasn't designed around this workflow.

The limit covered application requests generally, rather than invitation creation specifically. A field agent's address received an allowance of 200 requests per 24 hours, regardless of the cost of each operation.

Office staff used the company VPN, which had a much higher allowance. The limits seemed intended to control outside traffic, with little protection against a legitimate account accumulating a huge number of invitations.

The more useful flaw was how requests were counted: **each exact IP address had a separate allowance**, using `/32` for IPv4 and `/128` for IPv6.

An IPv6 `/64` contains roughly eighteen quintillion addresses, and getting one is easy. Most VPS providers assign a whole `/64` to each server by default, often at no extra cost, because `/64` is the standard size for a single IPv6 subnet. Renting a cheap VPS is usually enough to have one. For someone with access to such a prefix, changing the source address meant getting a fresh allowance. The limiter didn't group addresses by prefix or tie the allowance to the account creating the invitations.

The nominal 200-request daily limit therefore did little to constrain invitation creation across multiple IPv6 addresses.

The AI found this part. Once I showed it the rate-limiting scheme, it quickly identified the IPv6 issue. That was useful help, and quite different from my experience getting it to investigate the invitation workflow.

## 07_WHAT_IT_WAS_WORTH

The report was rated **high** and paid accordingly.

The team didn't rate it critical because alerts would fire as workers died, giving staff a chance to intervene before the pool emptied. I didn't push back. I had no evidence about their alerting or response times that would support a higher rating.

## 08_THE_SHAPE_WORTH_HUNTING

Finding this twice in unrelated applications within a month changed what I look for.

I now ask: **can one user keep adding work to a list another user has to read?**

Collaboration and review requests are good places to start. Other features worth examining include:

- **Calendar invitations.** An invitation may add an event the recipient's client has to fetch.
- **Approval queues.** Expense reports, leave requests, and purchase orders accumulate in a manager's view.
- **Abuse and moderation reports.** Many users can submit work to a small moderation team.
- **"Shared with me."** Sharing a document may add an entry to another account's list without its owner's consent.

For each one, I want to know who can create entries, how many they can create, and which views eventually read them.

Then I check where the cost lands:

**The server.** Can a read exhaust a worker? Does the worker restart, and what happens to requests while it recovers? On the bug bounty platform, automatic replacement limited the wider outage. In the newsroom, the lack of restarts made the same failure more serious.

**The client.** Can the recipient's browser load and render the list? The bug bounty platform returned everything, which broke the account page. The newsroom bounded the incoming list and avoided that problem.

**Other readers of the same data.** What can the sender, an administrator, or an export endpoint request? The recipient's view may have a sensible limit while another route exposes the entire collection.

The stored rows made each oversized read expensive. Creating them took work once, but the application paid the cost of reading them on every request. That separation between creating data and triggering work on it was what I'd missed when I first looked at the feature.

Protecting the recipient's list was a good fix for that view. The sender's endpoint needed its own enforced page-size limit.

## 09_WHAT_I_TOOK_AWAY

For the second time in a month, I couldn't get the AI to find the workflow bug.

It explored the application and tested familiar injection classes, but didn't connect invitation creation to the cost of reading the list. I eventually described most of the vulnerability before it followed the reasoning. By then, its agreement wasn't much help.

The IPv6 rate-limit flaw was a different experience. It recognised a known weakness quickly and saved me time.

My impression is that recognising the rate-limit pattern came more easily than reasoning about the application as a whole. The invitation bug required following who could create state, who could read it, and what happened as it accumulated. In these two investigations, I had to do that work myself.

I don't know how far that observation generalises. It does tell me where my agents currently need more direction.

For now, I'm spending more time on application-level denial of service through logic abuse. I've found useful bugs there that my agents passed over, and I want to get better at spotting them.

I gave that advantage six months in the previous post. We'll see how that prediction ages.
