---
title: 'The Invitation You Cannot Decline'
titleHtml: 'The Invitation You <em>Cannot Decline</em>'
summary: "Anyone could add co-researcher invitations to another account, and the recipient had no way to delete them. Enough invitations broke the page they needed to accept or decline."
standfirst: 'Anyone could add to your invitation list. You had to load the whole thing every time you logged in.'
date: '2026-12-15'
tag: 'WRITEUP'
readingMinutes: 15
status: 'DISCLOSED'
chip: 'WRITEUP'
---

## 01_THE_PLATFORM

The target was a self-hosted bug bounty platform. When several researchers work on a finding, the person submitting it can name the others as co-researchers. Each gets credit on the public report and an equal share of the bounty, paid separately.

That credit affects your account. Reports earn points based on severity, and those points determine your rank: Recruit, Operator, Hunter, Elite, Legend. Some rewards are one-offs, such as first blood on a target. Missing one cannot always be sorted out later.

The invitation explains that you receive no credit, public acknowledgement, or payment until you confirm. A comment in the client source even calls an unanswered invitation a blocker. Accepting it is part of getting paid.

## 02_NAMING_A_COLLABORATOR

A report is submitted in one JSON POST. The field I was interested in was `collaborators`.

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

`collaborators` takes comma-separated handles, with a maximum of three per report. Try a fourth and the server returns an error explaining the limit.

The response contains a reference:

```json:RESPONSE
{"ref":"XX-2026117-aaaaaa-bbbbbbbbbb"}
```

Naming a collaborator immediately creates a database row in that account's collaborations list. The recipient doesn't have to agree first, and the row has no expiry. One report naming three handles adds an invitation to each of three accounts, even if the submitter has never worked with any of them.

Those invitations are fetched on the recipient's next login:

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

Three of the eight fields, `title`, `severity` and `target`, come from the submitter's form and appear in the recipient's panel.

## 03_WHAT_DECIDING_MEANS

Accepting or declining an invitation takes a second request:

```http:DECIDE
POST /api/aarme/account/collaborations/decide HTTP/2
Host: REDACTED
Content-Type: application/json
Cookie: session=REDACTED

{"ref":"XX-2026117-aaaaaa-bbbbbbbbbb","decision":"accept"}
```

The request takes two fields. The endpoint's three error codes were `identity_required`, `report_already_decided`, and `sanctioned`.

Until you accept, your contribution doesn't appear on the report, your public profile, the Hall of Fame, or the points table. You aren't eligible for payment either. Only the invited researcher can confirm their participation.

Declining matters too. Someone might name you by mistake, or you might want no association with their report. Declining was the only control you had over invitations other people sent you.

`report_already_decided` means you can confirm only while the report is under review. It limits when you can act on an invitation, but places no limit on how many invitations your account can hold.

Through the interface, both accepting and declining require you to reach a button in the invitations panel.

## 04_FOUR_PROPERTIES

I started with the usual checks: access control on the decide endpoint, IDOR on the references, and mass assignment on the profile. I found no authorization issues.

Then I looked at how the list worked. Four details stood out:

- **Anyone could append to it.** Three rows per submission, written into accounts that never agreed to anything.
- **It was unpaginated.** `?limit=1`, `?page=1&per_page=1`, and `?offset=1` all returned a byte-identical response. No `LIMIT` reached the query.
- **Invitations never expired.** No TTL field, no expiry logic, nothing time-based anywhere in the decide endpoint's error vocabulary.
- **Declining did not delete.** It recorded a decision and left the row exactly where it was.

I confirmed the last point by accident. An invitation one of my accounts had declined on 12 October was still in the response on 17 November, 36 days later, with `status: "declined"`.

The client also hid part of the problem. It fetched the entire list, then kept only pending invitations and accepted ones with a reward share. Declined rows were filtered out in the browser, after the server had fetched and serialised them. A tidy-looking panel could still have a growing response behind it.

Other people could keep adding rows to your account. You couldn't remove them, and every page load fetched them all.

## 05_FINGERPRINTING_BEFORE_I_COULD_BUILD_ANYTHING

I had enough to suspect a denial of service, but testing it on the live platform would have meant filling the triage queue with junk. I built a local replica instead.

First I needed to establish as much of the stack as I could, so the replica would be useful evidence.

The static tier was easy to identify. A directory request with `autoindex off` returned an nginx error page, complete with its signature:

```text:FINGERPRINT
GET /_astro/   ->  403 Forbidden, 146 bytes
                   ... <hr><center>nginx</center> ...
```

The ETags provided another clue. nginx uses `hex(mtime)-hex(size)`. The API's file responses matched Werkzeug's `send_file` format, with a decimal modification time, file size, and path checksum:

```text:ETAGS
nginx, static tier
  ETag: W/"6abaac63-2325"
  0x6abaac63 = 1790618723 = Mon 28 Sep 2026 18:05:23
               ... which is the Last-Modified header
  0x2325     = 8997 = the Content-Length header

Werkzeug, API tier
  ETag: "1791251804.7001626-735-535760373"
         mtime            size  path checksum
```

Both parts of the static ETag matched the headers in the same response. The 404 page also returned `Content-Type: text/html` without a charset, consistent with nginx serving it. Together, these observations pointed to an nginx static tier and a Flask/Werkzeug API.

The path checksum is worth being careful about. [Werkzeug's implementation](https://github.com/pallets/werkzeug/blob/3.1.3/src/werkzeug/utils.py) derives it from the file path, so it doesn't expose an inode number or establish what kind of storage sits behind the application.

Account activation mail supplied another clue. It relayed through authenticated Google Workspace SMTP, and a `Received:` header exposed both a private address in Docker's default bridge range and a public address in Hetzner's Helsinki range. That suggested a containerised deployment and a possible origin address behind the edge.

I couldn't establish which WSGI server ran Flask or how many workers it had. For the replica, I chose Gunicorn sync workers in a container with a hard memory cap. That choice affects the failure thresholds below, so those numbers need to be read as replica measurements.

I calibrated what I could. A two-row response from the replica was **664 bytes, matching the live route**. The replica fetched all rows, built a list of dictionaries, and serialised the whole list into a buffer before sending it.

## 06_THE_BROWSER_GOES_FIRST

The browser failed at lower submission counts than the server.

The client concatenated every pending row into one HTML string, assigned it to `innerHTML`, and attached two event listeners per row.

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

In my first draft, I predicted that a large list would hang or kill the tab based on the markup size per row. I hadn't measured it yet. When I did, the browser held up much longer than I expected.

I rebuilt the rendering path in a harness and timed it, using **686 bytes and 7 DOM nodes per row**:

```text:MEASURED
  rows      render    the account page is
   25,000    1.18 s   sluggish
   50,000    2.64 s   clearly broken
  100,000    4.83 s   unusable, on every login
  150,000    7.46 s   frozen
  600,000   39.87 s   frozen, and still alive
```

At 600,000 rows, the tab was still alive. It took about forty seconds to handle 412 MB of HTML, 4.2 million DOM nodes and 626 MB of heap. The panel stopped growing at 33,554,432 pixels, Chromium's layout ceiling.

At about **782,610 rows**, concatenation exceeded V8's maximum string length and threw `RangeError: Invalid string length`. The exception became an unhandled promise rejection, and the panel never appeared. At still higher counts, the row strings consumed gigabytes of memory and Chrome killed the renderer.

Those counts looked impractical for an attacker. But I'd tested only ordinary-sized rows. I hadn't checked how long a title could be.

During a separate investigation, I found that **`title` had no length limit**. Only the 5 MB cap on the entire request bounded it. A title of roughly 4.9 MB could be accepted, and all of it ended up in the HTML string the browser had to build.

With titles that large, the tab was killed for running out of memory at **2,041 submissions**.

That made the attack much more plausible for a single account. The recipient only had to log in. Their page would try to render the invitations, including the buttons they needed to decline them, and fail.

## 07_AND_THEN_THE_WORKER

The server had a similar problem when reading the stored rows.

The replica fetched the whole result set, built a list of dictionaries, and serialised everything before sending a byte. With narrow rows, peak resident memory grew by roughly **1.7 KB per row**. Row overhead mattered: 4,000 moderately wide rows and 125,000 narrow ones produced similar response sizes, but only the latter killed the worker.

I took that to mean row count mattered much more than field length, and initially argued that a title cap wouldn't help much. I'd generalised too far from my tests. At 4.9 MB per title, the strings themselves dominate the cost.

With a deliberately small **256 MiB budget**, my replica's worker ran out of memory at 150,000 narrow rows. That threshold depended on the memory budget and test data. More memory would raise it; very long titles would lower it, as they had in the browser.

The worker was OOM-killed while building the response. The connection closed before a status line or error body arrived. In the client, the fetch rejected and the invitations panel never rendered. To the recipient, it looked much like the `RangeError` case: the rest of the account page loaded, but the invitations were missing.

Because the rows persisted, the attacker didn't need to keep sending traffic. A replacement worker read the same data and died the same way:

```text:PERSISTENCE
150,000 rows | 256 MiB | 4 workers
6 plain sequential reads, no attack traffic

  route      0/6 succeeded
  /health    200 before and after every read
  container  never left "running"
```

All six ordinary reads failed while the health check continued returning 200. The recipient's own page loads triggered the failure. Clearing the stored data would have helped, but the recipient had no way to delete it.

I submitted the report. Triage confirmed the worker could be OOM-killed and supplied their own threshold: **around 4,000 submissions**.

Against my browser result of roughly two thousand submissions, that put the browser failure first. The two thresholds came from different environments, but the client impact was already enough to make the panel unusable.

The platform itself stayed up. Its orchestration replaced dead workers, although a fresh read of the affected account's list could kill the replacement too. I suspected Kubernetes, but couldn't confirm that.

I'd spent most of my effort measuring the component that could recover automatically. The recipient's broken account page was harder to dismiss.

## 08_THE_VICTIM_CANNOT_LOOK_AWAY

Where the panel appeared made the browser impact worse.

The invitations list loaded on the account overview, the first view after login. I watched the full sequence without clicking anything:

```text:TRACE
20:26:46   POST /account/login          200
20:26:47   GET  /account/session        200
20:26:47   GET  /account/me             200
20:26:49   GET  /account/collaborations 200  <- no click
```

The list was fetched three seconds after signing in. Every login incurred that cost.

The client rendered the panel for accounts with a handle, which was also the requirement for receiving an invitation. Every account that could be targeted would load the panel. There was no setting to disable it.

That left the recipient stuck: the accept and decline buttons were inside the panel that couldn't load.

They received no email or notification when invited. There wasn't even a visible invitation count. The client computed the pending total twice, but used it only as a boolean.

A collaborator might tell you they'd named you on a report. In fact, that's how I would have known to check. But with the panel missing, the application gave you no way to confirm whether the invitation existed. You couldn't distinguish a submission that hadn't named you from an invitation you couldn't see.

## 09_WHERE_I_LOST_POINTS

The decide endpoint takes only `{ref, decision}`. If you know the reference, you can accept or decline with curl without loading the panel. Triage treated that as a workaround, which affected the severity.

Looking back, I would have spent more time on how the recipient was supposed to obtain that reference.

For the invited researcher, it appeared only in the listing response. If that request failed on the server, they couldn't retrieve it. If only the rendering failed, they might still recover it from the response using developer tools or curl.

The sender's dashboard didn't show the reference either. The submission response did include it, as shown earlier, so a sender who saved that response could pass it on. Otherwise, the dashboard offered no way to recover it later.

**The report was rated medium.** I understand the workaround argument, but it depended on having a reference that the interface no longer exposed. That was a practical limitation worth making clearer in the report.

## 10_THE_FIX

The fix made three changes:

**The listing is paginated.** Each response contains a bounded number of rows, limiting the work done by the server and browser on any one read.

**Invitation creation is rate limited by account.** This limits how quickly a sender can fill someone else's list.

**Invitations now trigger notifications.** This is the change I was happiest about. Recipients can learn that they've been named without relying entirely on the invitations panel.

Other people can still send invitations, but they can no longer force your browser to load the entire history at once. You also get told when a new invitation arrives.

## 11_WHAT_I_TOOK_AWAY

This was an ordinary feature with an overlooked consequence. Someone could add rows to another account, those rows stayed there, and the application loaded all of them every time the recipient logged in.

Finding it meant following the invitation through its lifetime and asking who controlled each step. Once I wrote that down, the problem looked obvious. Getting there took longer.

I also struggled to get the AI to investigate the hunch. It kept testing XXE, XSS, SQL injection, and other familiar classes. When I finally described the denial-of-service path, it understood immediately, but by then I'd done the part I needed help with.

In this investigation, the useful question was what an invitation allowed one user to do to another user's account. The model didn't ask that on its own. I'm spending more time hunting logic bugs and giving my agents more explicit instructions to look at workflows, ownership, and accumulated state.

For now, following that hunch is still something I do better myself. I give that advantage another six months. ;)

I found a similar bug in a newsroom shortly afterwards. [The follow-up post](/writing/the-invitation-you-cannot-decline-too/) covers what changed when the recipient's list was already paginated.
