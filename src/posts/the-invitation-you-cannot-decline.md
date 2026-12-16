---
title: 'The Invitation You Cannot Decline'
titleHtml: 'The Invitation You <em>Cannot Decline</em>'
summary: "A co-researcher invite list that anyone could append to, nobody could prune, and the victim could not avoid loading. The browser went first. The worker followed."
standfirst: 'Three handles in a form field, persisted forever, rendered on the first screen after login.'
date: '2026-12-15'
tag: 'WRITEUP'
readingMinutes: 21
status: 'DISCLOSED'
chip: 'WRITEUP'
---

## 01_THE_PLATFORM

The target was a self-hosted bug bounty platform. Researchers file reports, and when more than one person worked a finding, the submitter names the others as co-researchers. Named researchers get credit, a place on the public report, and an equal share of the bounty, paid out to each of them separately.

Credit is not a courtesy here, it is platform state. Severity pays into a points table, those points drive a rank ladder that runs Recruit, Operator, Hunter, Elite, Legend, and some of what hangs off a report cannot be re-awarded later by anybody: first blood on a target happens once, ever.

So the platform is careful to tell an invited researcher what is actually at stake, in its own words, on the invitation itself: nothing is credited to you, shown publicly, or paid until you confirm. Three separate things, all waiting on one click. A developer comment in the client puts it harder than the interface does, calling an unanswered invitation not a notification but a blocker.

## 02_NAMING_A_COLLABORATOR

A report is one JSON POST. Most of the body is what you would expect, and one field is not.

```http:SUBMIT
POST /api/aarme/report HTTP/2
Host: REDACTED
Content-Type: application/json
Cookie: session=REDACTED

{"name":"...","email":"...","target":"https://REDACTED/",
 "category":"Autre","severity":"low",
 "title":"[TEST SUBMISSION - please disregard]",
 "description":"...","steps":"...","impact":"","proof":"",
 "attachment_ref":"REDACTED",
 "collaborators":"0xspryon",
 "lang":"en","hp":""}
```

`collaborators` is comma-separated handles, three per report at most, and the server names the cap at you if you try for a fourth.

The response is one key.

```json:RESPONSE
{"ref":"XX-2026117-aaaaaa-bbbbbbbbbb"}
```

**And this is the part that matters for everything below: naming a collaborator writes a row to the database.** Not a queued notification, not an email, not a transient. A persisted row in each named account's collaborations table, created at submission time, with no consent step in front of it and no expiry behind it. One report naming three handles writes three rows into three strangers' accounts. The submitter decides how many rows exist. The recipients find out by looking.

Which they do on their next login, because the row comes straight back out:

```http:LISTING
GET /api/aarme/account/collaborations HTTP/2
Host: REDACTED
Cookie: session=REDACTED

HTTP/2 200
{"collaborations":[{
  "ref":"XX-2026117-aaaaaa-bbbbbbbbbb",
  "invited_at":"2026-11-17T19:48:34.090139+00:00",
  "decided_at":"", "report_status":null,
  "severity":"low", "status":"pending",
  "target":"https://REDACTED/",
  "title":"[TEST SUBMISSION - please disregard] ..."}]}
```

Eight keys, and three of them, `title`, `severity` and `target`, are whatever the submitter typed into their own form. The recipient's panel renders them as given.

## 03_WHAT_DECIDING_MEANS

Acting on a row is a second request, and it is the hinge the whole report turns on.

```http:DECIDE
POST /api/aarme/account/collaborations/decide HTTP/2
Host: REDACTED
Content-Type: application/json
Cookie: session=REDACTED

{"ref":"XX-2026117-aaaaaa-bbbbbbbbbb","decision":"accept"}
```

Two fields, and exactly three failures: `identity_required`, `report_already_decided`, and `sanctioned`.

Accepting is what converts a name in somebody else's form into your own credit. Until it happens you are not on the report, not on the public profile, not on the Hall of Fame page, not in the points table, and not payable. The invitation is not an announcement that you have been credited. It is the gate in front of being credited, and the gate only opens from the inside.

Declining is the other half, and it matters more than it sounds. A legitimate researcher who was named by mistake, or by someone they do not want to be associated with, declines. That is the whole of their control over what other people attach to their account.

`report_already_decided` is the only thing in the flow resembling a limit, and it is a state gate rather than a clock: you can confirm while the report is still under review, and not after. It bounds **when** a row can be acted on. It bounds nothing whatsoever about **how many** rows there are.

So both outcomes, accept and decline, require the victim to reach a button. Hold that thought.

## 04_FOUR_PROPERTIES

I did the usual pass first. Access control on the decide endpoint, IDOR on the refs, mass assignment on the profile. The authorization was solid.

So I went and read what the list did instead, and found four things that were individually boring.

- **Anyone could append to it.** Three rows per submission, written into accounts that never agreed to anything.
- **It was unpaginated.** `?limit=1`, `?page=1&per_page=1`, and `?offset=1` all returned a byte-identical response. No `LIMIT` reached the query.
- **Invitations never expired.** No TTL field, no expiry logic, nothing time-based anywhere in the decide endpoint's error vocabulary.
- **Declining did not delete.** It recorded a decision and left the row exactly where it was.

That last one I confirmed by accident. An invitation one of my accounts had declined on 12 October was still being returned on 17 November, 36 days later, sitting in the response body with `status: "declined"`.

There was a fifth thing, and it is the one that made the other four hard to notice. The client fetched the entire list and then filtered it in the browser, keeping the pending rows and the accepted ones that carried a reward share, discarding the declined ones *after* they had already crossed the wire. **The server paid for every row. The victim was shown a subset.** The rows costing them memory were mostly rows they would never see.

Net: from the recipient's side this list was append-only, written by third parties, unbounded, and unprunable. **The number of rows in your account was a number other people set.**

## 05_FINGERPRINTING_BEFORE_I_COULD_BUILD_ANYTHING

At this point I knew the shape of the bug and had no intention of proving it where it lived. Reaching the row counts involved means filling somebody's triage queue with junk, and that is the behaviour that gets a researcher removed from a platform rather than paid by one.

So: a replica. But a replica is only evidence if it is the same shape as the thing it stands in for, and that meant establishing what the thing actually was rather than what I assumed it was.

The static tier names itself, which is the easiest win anybody gets all year. A directory request with `autoindex off` returns nginx's own generated error page, with nginx's own signature in it.

```text:FINGERPRINT
GET /_astro/   ->  403 Forbidden, 146 bytes
                   ... <hr><center>nginx</center> ...
```

I did not want to rest on a string in an error page, so the ETags corroborate it independently. nginx emits `hex(mtime)-hex(size)`. Werkzeug's `send_file` emits decimal `mtime.usec-size-inode`. They are not confusable, and both tiers were present on the same host:

```text:ETAGS
nginx, static tier
  ETag: W/"6abaac63-2325"
  0x6abaac63 = 1790618723 = Mon 28 Sep 2026 18:05:23
               ... which is the Last-Modified header
  0x2325     = 8997 = the Content-Length header

Werkzeug, API tier
  ETag: "1791251804.7001626-735-535760373"
         mtime.usec        size  inode
```

Both halves of the static ETag reconcile exactly against headers in the same response, so that is nginx and not a guess. The API tier is Flask behind Werkzeug. The 404 page agrees: `Content-Type: text/html` with no `charset`, which is nginx's default types map, where Werkzeug always appends `; charset=utf-8`.

A detail I got for free and enjoyed more than I should have: the third field of that Werkzeug ETag is a real `st_ino`. Object stores do not have inodes. So the avatar store is a POSIX filesystem rather than S3, and every reader is quietly handed an inode number.

The deployment shape came from somewhere else entirely. The account activation mail relays through authenticated Google Workspace SMTP, and Google stamps the submitting client's address into a `Received:` header that survives all the way to the recipient. That header carried an RFC1918 address inside Docker's default bridge pool, which is how I learned the application is containerised, and a public address in Hetzner's Helsinki range, which is the origin behind the edge.

**And here is the part I could not establish.** Nothing I could observe from outside tells you which WSGI server sits in front of Flask or how many workers it runs. The replica uses gunicorn sync workers in a container with a hard memory cap because that is the common shape for this stack, not because I proved it. That is an assumption, it is load-bearing, and the right way to handle a load-bearing assumption in a report is to write it down as one rather than let a reader mistake it for a measurement.

What I could do was calibrate. I seeded the replica and tuned it until a two-row response was **664 bytes against the live route's 664**. Same pipeline the real one uses: fetch everything, build a list of dicts, serialise the lot into a buffer, nothing streamed.

## 06_THE_BROWSER_GOES_FIRST

Everything above is setup. Here is the actual failure, and it starts in the victim's browser, because that is where the cheapest damage is.

The client built one HTML string containing every pending row by concatenation, assigned it to `innerHTML` in a single operation, and then bound **two event listeners per row**.

```text:PSEUDO
// invitations panel, on the account overview
rows    = await fetch('/account/collaborations')  // no LIMIT
pending = rows.filter(r => r.status === 'pending')

// BUG: one string over an unbounded list, then a
//      single parse, on the main thread.
host.innerHTML = header + pending.map(row => `
    <div class="...">
      <strong>TITLE</strong><span> on TARGET</span>
      <button data-collab="accept"
              data-ref="REF">Confirm</button>
      <button data-collab="decline"
              data-ref="REF">Decline</button>
    </div>`).join('')

// BUG: then two listeners for every row returned.
host.querySelectorAll('[data-collab]')
    .forEach(b => b.addEventListener('click', ...))
```

I had claimed in the first draft of the report that a large enough list would hang or kill the tab. I had worked that out from the per-row markup size, which is not the same thing as knowing it, and it turned out to be wrong in a way worth recording.

So I rebuilt that exact path in a harness and timed it. **686 bytes and 7 DOM nodes per row.**

```text:MEASURED
  rows      render    the account page is
   25,000    1.18 s   sluggish
   50,000    2.64 s   clearly broken
  100,000    4.83 s   unusable, on every login
  150,000    7.46 s   frozen
  600,000   39.87 s   frozen, and still alive
```

It does not crash there. At 600,000 rows it survived 412 MB of HTML, 4.2 million DOM nodes and 626 MB of heap, took forty seconds, and clamped the panel at exactly 33,554,432 pixels, which is Chromium's layout ceiling.

Keep going and it stops surviving, in two distinct ways. From about **782,610 rows** the concatenation exceeds V8's maximum string length and throws `RangeError: Invalid string length`. That throw lands inside a promise callback, so it surfaces as an unhandled rejection and the panel simply never appears. No rows, no error, no explanation. Push further still and the array of row strings alone runs into the gigabytes, the heap goes, and Chrome kills the renderer outright.

Large numbers, and for a while I treated them as the honest ceiling on how bad this got. They are not. Every row in that ladder was an ordinary-width row, and I had never thought to ask how wide a row was allowed to be.

The answer, established later on a separate hunt, is that **`title` had no maximum length at all.** The only thing bounding it was a middleware cap on the size of the whole request, at 5 MB. So one submission can carry a title of roughly 4.9 MB, stay inside the cap, and be accepted — and every one of those bytes is concatenated into the string the victim's browser is asked to build.

At that width the ladder collapses. The tab was OOM-killed at **2,041 submissions.**

Two thousand. Not six hundred thousand. A number a single account reaches comfortably, against a victim who did nothing but log in.

Net: long before anything server-side notices, the victim has a page that takes five seconds, then forty, then never finishes. And the buttons they need in order to decline are inside the thing that will not render.

## 07_AND_THEN_THE_WORKER

Now suppose the attacker does not stop there, and keeps writing rows.

The endpoint fetched the whole result set, built a list of dicts, then serialised the lot into a buffer before a byte went out. Nothing streamed. Each row costs roughly **1.7 KB of peak resident memory** on the way through, and that cost is paid per row regardless of how long the strings in it are. I checked that the other way round too: 4,000 moderately fat rows and 125,000 thin ones produce about the same response size, and only the thin ones killed the worker.

From which I concluded that row count was the lever and width was not, and said in the report that a title length cap would not have been much of a mitigation. That was true inside the range I had tested and wrong outside it, which is the most irritating way to be wrong. Once a single title can carry 4.9 MB, width stops being a rounding error and becomes the whole cost.

On my replica, with a deliberately small 256 MiB budget, 150,000 thin rows exhausted the worker. Treat that as an artefact of two choices rather than a threshold: the budget, and the narrow rows I was feeding it. At 1.7 KB per row it scales with whatever the real worker gets, so more memory buys more requests and not immunity — and with 4.9 MB titles in play the row count needed falls by orders of magnitude, in the same direction and for the same reason it fell in the browser.

When the server does go, it goes harshly. The kernel picks its victim by resident memory, and the worker holding a half-built response *is* the resident memory, so it is killed with the request still in flight.

**The victim does not get a slow page, and they do not get a 500.** They get nothing. The connection closes mid-response with no status line to read and no error body for the client to do anything with. Their fetch rejects, the panel never renders, and the rest of the account page carries on as though the invitations section had never been part of it. Which is, note, indistinguishable from what the `RangeError` does to them.

And then the part I actually cared about. The rows are **persisted**, so there is no hostile traffic to sustain. The respawned worker re-read the same stored set and died the same way:

```text:PERSISTENCE
150,000 rows | 256 MiB | 4 workers
6 plain sequential reads, no attack traffic

  route      0/6 succeeded
  /health    200 before and after every read
  container  never left "running"
```

Six ordinary reads, zero of them served, while the health check said everything was fine throughout. The victim's own page loads were the thing pulling the trigger, and the only way to clear it is to delete rows, which the victim cannot do.

I wrote all that up and sent it.

The triage response was the clarification that reframed it, and it came with a number of their own. Yes, the worker gets OOM-killed, and they confirmed where: **at around 4,000 submissions the worker died.**

Which settles the ordering from both sides. The tab goes at roughly two thousand, the worker at roughly four. The browser is the first thing to break, and in practice it is the only thing a victim ever sees break.

What it does not do is take the platform down. Their orchestration pipeline, which I suspect is Kubernetes, simply schedules a replacement. The victims kept visiting the page in the ordinary course of using the application, the kernel kept reaping the worker, and the platform kept standing one back up.

I had spent my best effort on the one component in the system with a supervisor attached to it.

## 08_THE_VICTIM_CANNOT_LOOK_AWAY

This was the second vector, and the one I think made the report.

The invitations list is rendered as part of the account overview, which is the default view after login. It is not behind a tab. I watched it end to end with no navigation in between:

```text:TRACE
20:26:46   POST /account/login          200
20:26:47   GET  /account/session        200
20:26:47   GET  /account/me             200
20:26:49   GET  /account/collaborations 200  <- no click
```

Three seconds after signing in, unprompted. Whatever the list costs, the victim pays it on the first screen they are shown, every single time.

And the guard on that render path, in their own source, is a comment noting that it only runs for accounts that have a handle, which is also the only way to be invited. **Every account that can be targeted is an account that renders the payload.** There is no setting to turn it off and no habit that avoids it.

Which closes the loop on section 03. Accept and decline both need a button. The button is inside the panel. The panel is the thing that breaks.

There was nothing to warn them either. No email on invitation, no notification surface, and no count rendered anywhere: the pending total was computed twice in the client and used twice as a boolean, never displayed.

One channel did exist, and it was not in the application at all. If you worked a finding with somebody and they told you afterwards that they had named you, you would know to expect an invitation. That is a real signal, and it is exactly the one I would have had myself.

It is also useless, because the app had nothing to confirm it against. You could not see that you had been named. You were not told that you had been named. You would be looking at a page that simply did not mention it, with no way to tell a submission that never credited you from a credit you were never shown. Knowing to look does not help when looking is the thing that has been taken away.

Everything else reduces to opening the account page and thinking the list looks longer than it should. And the page is the thing that breaks.

## 09_WHERE_I_LOST_POINTS

The decide endpoint takes `{ref, decision}` and nothing else. A victim who has the ref can accept or decline from curl and never load the panel at all. That is the escape hatch, it is real, and it is where the severity went.

The part I would argue harder now is where a ref was supposed to come from.

For the invited researcher there was exactly one place it had ever appeared: the body of the listing response. No email, no notification, nothing out of band. Deny the listing and the ref is unobtainable by the only person entitled to use it.

And the submitter could not supply it either. **The ref of an invitation they had created themselves was not shown anywhere in their own dashboard.** They knew they had named you. They had no way to read back the one string that would have let you act on it without the panel, so they could not pass it to you over any channel, however motivated either of you were.

So the hatch exists in the API and in nobody's hands. Filling the listing hid the ref from the invited researcher and from the researcher who invited them, simultaneously, and neither party had a route to recover it.

**It triaged as a medium.** The escape hatch is the reason, and I understand the reasoning. I think it is narrower than it looks.

## 10_THE_FIX

Three changes closed it.

**The listing is paginated.** That is the structural fix rather than a tuning one. No single response materialises the whole set any more, so neither the worker nor the renderer is ever handed a list whose length somebody else chose. The per-row costs I measured have not changed and did not need to. What changed is that nobody else picks how many rows arrive at once.

**Creating invitations is rate limited, keyed on the account.** That bounds the supply side, which is the half pagination does not touch.

**An invitation now sends a notification.** This is the one I am happiest about, and the only one of the three that answers section 09 rather than the memory. A notification is an out-of-band copy of the fact that you were named. Once it exists, burying the panel stops hiding the invitation from the person it belongs to, and whether anybody can obtain a ref no longer depends entirely on a route an attacker gets to fill.

Worth saying plainly, because the bug was never really about memory: the row count in your account is no longer a number other people set, and you are told when somebody adds to it.

## 11_WHAT_I_TOOK_AWAY

Applications are riddled with logic bugs. Not exotic ones. Ordinary ones, sitting in plain sight, inside features that work exactly as written and were simply never thought all the way through.

Finding this one needed no payload. No encoding trick, no parser confusion, nothing off the OWASP top ten. It needed street logic and the part of a computer science education that tells you what a string concatenation costs. Somebody can write a row into your account, nobody can take it out, and the page that shows it builds all of them at once. That is the whole bug. Written down, it is almost embarrassing how little cleverness is in it.

[As Keanu Reeves put it](https://www.goodreads.com/quotes/185468-the-simple-act-of-paying-attention-can-take-you-a): "The simple act of paying attention can take you a long way."

Which brings me to the part I did not expect to be writing.

I had a hunch early. From that point on, short of explaining the denial-of-service vector outright, there was nothing I could do to get the AI to arrive at it. It kept reaching for the familiar shapes — XXE, XSS, SQLi, the whole run-of-the-mill rotation — and running them at a surface that had none of them. It was tireless about it, which is exactly the problem: a very fast search of the wrong space still comes back empty. In the end I laid the hunch bare, and it understood immediately where I was going. Understanding where I was going is not the same thing as getting there.

So the conclusion I actually drew is narrower and more useful than "AI is bad at security". It is this: **unless an agent is explicitly primed to hunt logic bugs, logic bugs are the category where human expertise is still doing the work.** Models are extremely good at the classes they have seen ten thousand examples of. This was not one of those. Somebody had to notice that an invitation nobody asked for is a write primitive pointed at a stranger's account, and that somebody was not the machine.

At least for the next six months. ;)

If you enjoyed this one, read [the post that comes after it](/writing/the-invitation-you-cannot-decline-too/). Same bug, different clothes.
