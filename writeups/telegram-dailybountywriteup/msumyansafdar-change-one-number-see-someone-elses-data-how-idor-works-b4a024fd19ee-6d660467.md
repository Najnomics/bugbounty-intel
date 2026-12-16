# Change One Number, See Someone Else’s Data

- **Source URL:** https://medium.com/@Msumyansafdar/change-one-number-see-someone-elses-data-how-idor-works-b4a024fd19ee
- **Fetched from:** https://medium.com/feed/@Msumyansafdar
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15050 (id 15050)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
IDOR is still OWASP’s #1 risk. One changed number can expose someone else’s data — here’s how it works, how finders test it safely, and the server-side fix.

### The order that was not mine

I was looking at my own order on a shopping website. The page address ended in /orders/123 — my order, my name, my address. Then I did the thing every web security student eventually does: I changed the number.

I wrote this article in my own words, as a cybersecurity student learning web security and bug bounty hunting. I used AI only to check the editing and the structure. The ideas, the examples and the opinions here are mine.

/orders/124.

The page loaded. Same layout, same clean design. Different name. Different address. Different order. It was not my data, and the website had handed it to me without a second thought.

What I did next matters more than the trick itself. I did not read further, download anything, or keep going down the numbers. I closed the page and reported it. The bug is embarrassingly easy to find, and the right response is just as simple — stop, and tell someone who can fix it.

### What IDOR actually is

IDOR stands for Insecure Direct Object Reference. A website lets you ask for something — an order, an invoice, a profile — by giving it a reference, usually a number or an ID. “Direct” means the website uses that ID exactly as you gave it. “Insecure” means it never checks whether that thing belongs to you.

Think of it like a hotel: you check in and get a key card with your room number — that is authentication. Now imagine every door opens with any key card, as long as you type in the room number. Nobody ever asks, “Is this your room?” That missing question is IDOR.

This is why IDOR is classified as CWE-639, Authorization Bypass Through User-Controlled Key \[1\]\[2\]. The ID comes from the user, and the application trusts it. When the application trusts a number it did not choose, and does not check ownership, the number becomes a master key.

### Authentication is not authorisation

Logging in is not the same as being allowed. That is the sentence I wish someone had explained to me on my first day learning web security.

Authentication answers one question: who are you? Authorisation answers a different one: what are you allowed to do? And the question that matters for IDOR is even more specific: is this particular record yours?

Most applications get the first question right. Then they forget the second entirely. The code, in plain words, says: “If the user is logged in, fetch the order with this ID and show it.” There is no second line: “And check that the order belongs to this user.” The check was never written, so it never runs.

That is what makes IDOR so strange. Nothing looks broken — no error, no crash. The website works perfectly, just for the wrong person as well.

### Why it keeps happening

If IDOR is this simple, why is it still around? There are four honest reasons.

First, predictable IDs. Order numbers and user IDs are often sequential: 123, 124, 125. That is how databases work by default. But a sequential ID is also a map. You do not need to guess anything. You just count.

Second, the missing ownership check. It takes an extra step on every request, and it is easy to forget on just one endpoint — an old invoice download, a page nobody has touched in two years. IDOR only needs one.

Third, trusting the API. A website is a pretty page plus an API behind it. The page might hide other people’s data beautifully, while the API underneath checks nothing. Talk to the API directly, and the pretty page cannot protect you.

Fourth, frontend-only checks. Sometimes the check exists only in the browser — the button is hidden, the link is not shown. That is decoration, not security. Anyone can change a number in a request and ask the server

directly.

### How a finder tests it safely

Finding IDOR is easy. Finding it responsibly is the actual skill. The method I use is the two-account test. It needs nothing more than two accounts you own, on a program that allows testing.

Create two accounts — A and B, both yours. Log in as A and create something private: an order, a note, a document. Note its ID. Now log in as B, and try to open that same thing using its ID.

If B sees A’s private thing, you have found an IDOR. Stop there — do not open more records, try other people’s data, or download anything. Screenshot the one test, write down the steps, and report it. If B gets an error or is sent back to its own dashboard, the check works, and you move on.

Only test on programs that invite testing: bug bounty programs, vulnerability disclosure programs, or your own test application. Never test on a live website that has not invited you, and never automate guessing hundreds of IDs. Proving it once, cleanly, is worth more than proving it a thousand times.

### BOLA: the same bug, in APIs

Move from websites to APIs, and IDOR gets a new name: BOLA, Broken Object Level Authorization — API1 in the OWASP API Security Top 10:2023, the number one API risk \[3\]. Same missing check, different clothes.

In an API, there is no page at all. Mobile apps and smart home apps send requests like “give me user 482” behind the scenes. If the API does not check ownership, changing the ID does exactly what changing the number in the address bar did. The fix is identical: on the server, on every request, for every object.

### It is still happening — December 2026

I am not writing about a historical bug. In December 2026, this exact flaw was still showing up in real products.

On 7 December 2026, a HackerOne report disclosed an IDOR in Essity’s online store (HackerOne #4205414, rated High, 7.1). A logged-in customer could read any other customer’s order — name, email, address, phone, products and total — simply by changing the sequential order number in the URL. Essity fixed it the same day \[4\]. That is almost exactly the hook I opened with, except it happened to a real company, to real customers, this month.

In November 2026, Microsoft disclosed CVE-2026–113824, an authorization bypass through a user-controlled key in Microsoft Clarity, rated Critical at CVSS 9.1 and mapped to CWE-639. Reports described a bypass in the recordings API, where manipulating project IDs could expose other projects’ recordings \[5\].

And in the same month, DreameHome’s cloud API had an IDOR, CVE-2026–49965 (CVSS 7.1, CWE-639), in its camera-binding endpoint. Before the 19 November 2026 fix, an authenticated attacker who knew a camera’s identifiers could reassign another person’s camera to their own account and remove it from the real owner’s device list \[6\]. This one stayed with me, because it is not a document or an order. It is a camera in someone’s home.

Three different products — a shop, an analytics service, a smart camera. One missing check.

### The fix: check ownership, every time, on the server

IDOR has a fix, and it is not complicated. It is just a habit that has to be built into every endpoint.

The rule: on every request, on the server, check that the person asking owns the object they asked for. Not in the browser, not in the app — on the server, where the attacker cannot change the code, and before the data is loaded. If the check fails, refuse with the same plain “not found” given for a record that does not exist.

“Deny by default” is the principle: start from “no, you cannot see this,” and grant access only when the ownership check passes.

One thing that is not a fix: unpredictable IDs alone. Random UUIDs make the bug harder to find, but they do not fix it. If the ID ever leaks — in a shared link, a log file, an email — the same missing check hands the data over. They are a useful extra layer, not a substitute for the ownership check.

### A developer checklist

1. Check ownership on every object access. Every endpoint that takes an ID — orders, invoices, profiles, files, devices — must verify that the caller owns that object. No exceptions for “internal” or “old” endpoints.
2. Do the check on the server, before loading the data. Never rely on the frontend, the mobile app, or a hidden button.
3. Deny by default. Return “not found” for objects the caller may not access, and do not reveal whether the object exists.
4. Use unpredictable IDs as well — but never instead of the check. UUIDs slow down guessing. They do not replace authorisation.
5. Test with two accounts. Before every release, log in as User A, create something private, and try to open it as User B. If B can see it, do not ship.
6. Log and watch for enumeration. A sudden run of requests for sequential IDs from one account is worth alerting on.
7. Fix it at the framework level. A shared helper — “load this object only if the current user owns it” — protects every endpoint at once.

### Why this bug is still number one

OWASP keeps Broken Access Control at number one in its Top 10:2025, as A01:2025, and IDOR sits underneath it \[1\]. It is not number one because it is clever. It is number one because it is common, easy to miss, and direct: someone else’s data, in plain sight, with a normal-looking request.

There is also a human reason. IDOR does not feel like hacking — just a number changed by one. That ordinariness is what makes it dangerous: developers do not guard against it because it does not look like an attack, and users do not notice it because the page looks exactly the same. Yet the result is the same as any other breach: private data, in the wrong hands.

That is why I wanted to write about it. Not because it is new — it is one of the oldest bugs on the web — but because it is still here, still number one, and still fixable with one habit: ask, on the server, every single time, “Is this yours?” If you are learning web security, start here: create two accounts, test one endpoint, and learn to report it properly. The bug that looks too simple to matter is the one that matters most.

### Sources

\[1\] OWASP Top 10:2025, A01:2025 — Broken Access Control. IDOR (CWE-639) sits under A01:2025, which OWASP keeps at #1. [https://owasp.org/Top10/](https://owasp.org/Top10/)

\[2\] MITRE CWE-639: Authorization Bypass Through User-Controlled Key. [https://cwe.mitre.org/data/definitions/639.html](https://cwe.mitre.org/data/definitions/639.html)

\[3\] OWASP API Security Top 10:2023, API1:2023 — Broken Object Level Authorization (BOLA). [https://owasp.org/API-Security/editions/2023/en/0x11-t10/](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)

\[4\] Essity — customers’ PII leak from sequential IDOR (HackerOne #4205414, High 7.1). Disclosed 7 December 2026. [https://hackerone.com/reports/4205414](https://hackerone.com/reports/4205414)

\[5\] Microsoft Clarity — CVE-2026–113824 (CWE-639), CVSS 9.1 Critical. Published 23 November 2026. [https://msrc.microsoft.com/update-](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-113824)

[guide/vulnerability/CVE-2026-113824](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-113824)

\[6\] DreameHome cloud API — CVE-2026–49965 (CWE-639), CVSS 7.1 High. Published 23 November 2026. [https://nvd.nist.gov/vuln/detail/cve-2026-49965](https://nvd.nist.gov/vuln/detail/cve-2026-49965)
