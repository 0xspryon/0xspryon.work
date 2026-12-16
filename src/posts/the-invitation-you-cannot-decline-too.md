---
title: 'The Invitation You Cannot Decline too'
titleHtml: 'The Invitation You Cannot Decline <em>too</em>'
summary: "The same queue-saturation bug as last time, in a newsroom's editorial workflow. The victim's list was paginated, so I stopped attacking the victim and attacked my own list instead."
standfirst: 'They paginated the list the victim reads. They forgot the one the attacker reads.'
date: '2026-12-16'
tag: 'WRITEUP'
readingMinutes: 12
status: 'DISCLOSED'
chip: 'WRITEUP'
---

## 01_THE_SAME_NEWSROOM

This is the digital news publisher from [One GET, One Read](/writing/one-get-one-read/). Different bug, same building.

It is also the same bug as [The Invitation You Cannot Decline](/writing/the-invitation-you-cannot-decline/), wearing different clothes, which is why this post is thin on the mechanics. The memory arithmetic, the per-row costs, why an unbounded list is a loaded weapon pointed at whoever reads it — all of that is in the other one and I am not going to repeat it. What is worth writing down is the part that was different, because the difference is where the interesting thinking had to happen.

I went looking for this *because* of the other one. Having just spent a fortnight on a co-researcher invite list that anybody could append to, I had the shape in my head, and a feature I had walked past months earlier suddenly looked like the same animal.

## 02_THE_PULL_REQUEST_IN_A_NEWSROOM

Three kinds of user. **Field agents** go to where the thing happened. **Desk agents** sit in the office and turn what came back into publishable copy. The **chief editor** approves.

An article moves through them in one direction.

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

If you write software, you already know this flow. It is a pull request. You finish your work, you open a PR at a reviewer, the reviewer gets access through that PR, and when they are satisfied they approve and it merges. The newsroom version has three tiers instead of two and the artefact is an article instead of a diff, but the mechanic is identical: **a request for collaboration is how work and the right to touch that work move from one person to the next.**

Which means an invitation here is not a courtesy. It is the transport. Nothing moves without one, and nothing moves until the recipient accepts it.

## 03_THE_DEAD_END

The obvious attack is the one from last time. Flood somebody's incoming invitations until the page that lists them cannot be rendered or cannot be served, and the article stops moving.

That did not work, and it did not work for the right reason. **The incoming list was paginated, server-side, defaulting to a hundred entries per page.** Not a client-side slice of a full result set — the real thing, with a bound the server actually applied. Whatever I wrote into a desk agent's queue, they were only ever going to fetch a hundred rows of it.

Which is the correct fix, shipped before anybody reported anything. The victim-facing surface was closed.

So I sat with it for a while, because the underlying property had not gone anywhere: I could still create an unbounded number of these things. The rows still existed. Somebody still had to be able to read them.

Just not the victim.

## 04_THE_OTHER_LIST

Every one of these invitations has two ends, and I had been staring at the wrong one.

The platform gives the **sender** a view of every collaboration request they have issued, with its current state — pending, accepted, declined. Useful, obviously. A field agent who has filed six drafts this week wants to know which ones the desk has picked up and which are sitting untouched, and a declined one usually means the draft did not clear the bar for a first pass.

That list was paginated too. Same component, same look, same two parameters.

```text:PAGING
GET /collaborations/sent?page=1&page_size=20
    (the UI sends 20; nothing on the server caps it)
```

**The difference was that nothing on the server enforced it.** `page_size` was read, used, and never bounded. The UI asked for 20 because the UI was written to ask for 20. There was no ceiling behind it.

So the question stopped being *how do I make the victim read something enormous* and became *how do I make myself read something enormous*. Which is a much easier question, because I control both halves of it: I decide how many rows exist, and I decide how many of them to ask for.

## 05_SET_THE_PAGE_SIZE_TO_A_MILLION

Create a very large number of collaboration requests. They do not need to go to one person — they can be sprayed across every recipient the platform will accept, which also makes them look less like an attack and more like a prolific colleague. Then ask for all of them at once.

```text:KILL
GET  /collaborations/sent?page=1&page_size=1000000
```

One request. One dead worker.

This is where it diverged from the other platform in the way that mattered. **There was no respawn.** On the bug bounty platform the orchestration simply scheduled a replacement worker and the service stayed up, which is what cost that report its severity. Here the worker died and stayed dead.

There were ten of them, with the reverse proxy distributing requests across the pool. So the arithmetic is not subtle:

```text:ARITHMETIC
  10 workers, round-robin at the proxy
   1 oversized request  ->  1 worker gone
  10 oversized requests ->  no workers left
                        ->  nobody can use the application
```

Ten requests. Not ten thousand, not a sustained flood, not anything that looks like volumetric traffic. Ten well-formed, authenticated, individually reasonable-looking GETs against an endpoint the application published for exactly this purpose.

I should be honest about how much of that I knew at the time. **I did not establish the worker count or the respawn behaviour by testing it — I was told afterwards, when the report came back.** What I had was one endpoint that would accept any `page_size` I gave it and a reason to believe that was bad. The rest of the picture arrived with the triage.

## 06_THE_RATE_LIMIT_THAT_WAS_NOT

None of the above works if you cannot create the rows, and they did have a control for that. It was simply the wrong control, in two separate ways.

**It was global rather than per-resource.** The limit was on requests to the application, not on creation of any particular thing, so it was not sized around the cost of what it was gating. A field agent got 200 requests per 24 hours from their address.

**And office staff were effectively exempt**, because they came in over the company VPN, which carried a far higher allowance. The restriction was shaped around the threat model "someone is hammering us from outside" rather than "someone with a legitimate account is creating a million of something".

Then the keying, which is where it came apart. The limit bucketed on the **exact address**: `/32` for IPv4, `/128` for IPv6. One address, one bucket, one allowance of two hundred.

That is a perfectly reasonable rule right up to the moment somebody has more than one address. A `/64` is the standard minimum a provider hands an end site, so renting the cheapest VPS from anyone who does IPv6 properly puts something on the order of eighteen quintillion addresses in your hands. Because the bucket is the address and not the prefix they sit behind, every one of them arrives with its own untouched allowance.

Two hundred requests a day became as many as I cared to make, from an address space that costs a few euros a month.

Credit where it is due: **this half, the AI found.** Point a model at a rate-limiting scheme and ask it where the keying goes wrong and it will tell you, quickly and correctly, because that is a pattern-matching problem over a well-documented space. Hold that thought for section 08.

## 07_WHAT_IT_WAS_WORTH

It triaged as a **high** and paid accordingly.

Not a critical, and their reasoning was that they have alerting which would fire as workers started dying, so somebody would be looking at it well before the pool emptied. I did not push back. I had no instrumentation on their side, no evidence about response times, and nothing to argue with except my own preference for a bigger number. Arguing a severity you cannot evidence is how you spend credibility you will want later.

## 08_THE_SHAPE_WORTH_HUNTING

This is the part I actually want to write down, because the bug is not interesting on its own. The *shape* is, and I have now found it twice in two unrelated applications inside a month.

The question I ask now is: **is there a feature here that lets me put things into a queue somebody else has to read?**

Collaboration requests. Pull requests. Those are the two I have in hand, but the pattern is not rare once you know its outline, and it tends to show up wherever one user's action creates work in another user's inbox:

- **Calendar invitations.** Anybody who knows your address can write an event into your calendar. Your client then fetches a date range.
- **Approval queues.** Expense reports, leave requests, purchase orders. A subordinate enqueues, a manager's view aggregates, and the manager cannot refuse delivery.
- **Abuse and moderation reports.** Any user can enqueue, and the people who must drain the queue are a small, fixed set.
- **"Shared with me."** Any account can share a document at any account, and the recipient's listing grows without their consent.

In each of those, the write is cheap, the write is somebody else's, and the read is unavoidable.

Then I grade it on who actually suffers, because this is where most instances of the pattern die:

**One, the server.** A worker goes down. At any company with a competent deployment pipeline this is close to a non-event — something notices and replaces it, and all you have is a slow endpoint. That is what happened on the other platform and it is why that report was a medium.

**Two, the client.** Can I make the queue so large that the recipient's browser chokes on rendering it? This one is increasingly rare, because anything built with care paginates a list that can grow. The previous target had not, which is the only reason that bug had teeth.

**Three, and this is the real lesson: is there an endpoint where one request of mine multiplies the work the application must do later, by a factor I choose?**

That third framing is the one that generalises. The million rows I created were not the attack. They were *ammunition*, loaded once, cheaply, in advance. The attack was the single request afterwards that asked the application to pick all of it up at once — and the critical property is that the cost of my write and the cost of the resulting read are not related to each other at all. I pay once. The application pays every time anybody asks for the result.

Pagination on the victim's side protects the victim. It does nothing about an endpoint that hands the attacker the same multiplier and lets them aim it at the server.

## 09_WHAT_I_TOOK_AWAY

Second time in a month, same experience: **I could not get the AI to find this.**

Not for want of trying, and not because it was lazy. It explored, it was fast, it was thorough, and it was thorough in entirely the wrong place — working through injection classes and the familiar top-ten rotation against a feature whose defect had nothing to do with any of them. In the end I described the vulnerability almost completely and it agreed with me, which is worth approximately nothing.

But note what it *was* good for, because the contrast is the useful part. The IPv6 keying flaw in section 06 it found more or less instantly. That is a known weakness in a known mechanism with thousands of public writeups behind it, and the model behaved exactly as you would hope.

The difference is not difficulty. The rate-limit bypass is arguably the more technical of the two. The difference is that one of them is a *recognition* problem and the other is a *modelling* problem. You cannot pattern-match your way to "a request for collaboration is a write primitive aimed at a stranger's queue, and there is a second endpoint that lets me detonate it myself". You have to build a model of what the application is for, notice which of its features let one user create obligations for another, and then ask what happens when that is done a million times.

Current models do the first thing superbly and the second thing poorly. I do not have a satisfying explanation for why.

What I do have is a conclusion I am acting on. Application-level denial of service through logic abuse is a category where human expertise still carries the work, and categories like that have a short shelf life. So I am specialising in it now, while the edge is there to be had.

Six months, I said last time. The clock is still running.
