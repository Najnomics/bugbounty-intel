# A Sales Login and Five Ways In

- **Source URL:** https://medium.com/@vigneshkumaroffsec/a-sales-login-and-five-ways-in-breaking-auth-on-a-lending-platform-23acc1e74c0b?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@vigneshkumaroffsec
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15016 (id 15016)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*I started with the lowest-privileged account the app had — a Sales user. By the end I could change any user’s password and log in as them, read employee records that weren’t mine, and walk past a forced password change. Five findings, one disease: the server trusted the client. Everything here is anonymized, from an authorized bug bounty test.*

By Vignesh Kumar | Security Researcher

Lending platforms are a good place to look, because they run on roles. Sales, employees, managers, admins, each supposed to see and do only their slice. The whole security model rests on one question being answered correctly on every request: *is this user allowed to do this, to this object?*

I tested one with the weakest account they’d give me, a Sales/employee login. Over the assessment I found five authentication and authorization bugs. One of them, on its own, was full account takeover of any user including admins. The rest ranged from annoying to serious. What ties them together is the lesson, so I’ll walk each one and then name the single root cause they share.

All details are anonymized. Hosts, tokens, tenant names and real IDs are removed. This was an authorized test; treat everything here as something to check in systems **you own or are authorized to assess.**

### The five at a glance

\# Finding Class Severity 1 Change any user’s password via user\_id IDOR / BOLA **High** 2 Read other employees' records via employee\_id IDOR / BOLA **High** 3 Forced password change skipped with a client cookie Client-side enforcement Medium 4 Rate limit bypassed by pacing requests Resource throttling Medium 5 Forced logout of any user Logout CSRF Low

Let’s take the worst one first.

### 1. Change anyone’s password (IDOR / BOLA — High)

This is the one that turns a Sales login into a master key.

The password-change API looked normal:

POST /v1/auth/change-password

Authorization: Bearer \<my own valid Sales JWT>

Content-Type: application/json

{ "user\_id": "\<my-user-id>", "password": "\<new-password>" }

The request carries a user\_id in the body. The obvious test: keep **my** token, change the user\_id to **someone else's**.

`{ "user_id": "<another-user-id>", "password": "Attacker123!" }`
The server accepted it and changed that account’s password. No check that my token was allowed to act on that user. I was authenticated, so the server assumed I was authorized, which is a different question entirely.

The impact writes itself: pick any user\_id, set a password you know, log in as them. If an admin's user\_id can be targeted, you set the admin's password and become admin. That's **account takeover of arbitrary users** from the lowest-privileged seat in the building. This is **Broken Object Level Authorization (BOLA)**, the number-one API risk for a reason (CWE-639).

**The fix:** authorization is a function of three things, not one, authenticated user **+** required permission **+** the specific target object. On every call the server must check: is *this* user allowed to change the password of *this* user\_id? A Sales user changing their own password is fine; a Sales user targeting anyone else gets 403 Forbidden. Put it in shared middleware for every account-management endpoint, log who changed whose password, and require extra verification (MFA/step-up) for privileged resets. Never derive authorization from a value in the request body.

### 2. Read other employees’ records (IDOR / BOLA — High)

Same disease, different endpoint. The employee lookup took the object ID straight from the path:

GET /v1/employee/178905

Authorization: Bearer \<my own valid Sales JWT>

Change the trailing number:

GET /v1/employee/178906

…and it returned a different employee’s record, one I had no business seeing. The IDs were sequential, so this isn’t a one-off peek, it’s a door to **every** employee record by counting up: names, contact details, roles, organizational data. A horizontal authorization bypass that scales to the whole directory.

**The fix:** the same object-level check, on every read. Does this user’s role permit access to *this* employee object, in *this* tenant? Enforce tenant isolation on the server, not from a client-supplied header. Unpredictable IDs (UUIDs) raise the bar for enumeration but are **not** a substitute for the authorization check, they just make a missing check harder to exploit, not safe.

### 3. The forced password change you can skip with a cookie (Client-side enforcement — Medium)

When a password hit its retention age, the app did the right thing on screen: it redirected to a mandatory “change your password” page, current password, new, confirm. Good policy.

Then I looked at the cookies:

password\_changed=true

The app was deciding whether the user still owed a password change by reading a cookie the user controls. I changed it:

password\_changed=true   ->   false

Refreshed, and the app concluded I’d already changed my password and let me straight through. The mandatory control was mandatory only if you didn’t open DevTools.

**The fix:** the “must change password” decision belongs to server-side account state (last\_password\_changed\_at, password\_expiry\_at, password\_change\_required), checked on every protected request, not a cookie or any client value. A client flag is fine for *rendering* the right screen, as long as flipping it changes nothing, because the server still blocks every other endpoint until the change is recorded. This is CWE-602, client-side enforcement of server-side security, and it's the signature bug of fast-shipped, vibe-coded apps: the screens look production-ready, but the backend never enforced what the UI was pretending to.

### 4. Rate limiting that a two-second pause defeats (Resource throttling — Medium)

The API advertised a rate limit and even returned the headers:

X-RateLimit-Limit: 1000

X-RateLimit-Remaining: 992

X-RateLimit-Reset: 32

Hammer it in a burst and you got 429 Too Many Requests, so throttling existed. But put a \~2-second pause between requests and the 429 never came. I sent 100 sequential requests, paced, and every one was processed. The limiter stopped bursts but not sustained, patient traffic.

On its own, medium. Combined with finding #2, it’s the fuel: slow, steady enumeration of sequential employee\_ids stays under the burst threshold and quietly walks the whole directory. Weak throttling doesn't cause the IDOR, it removes the last practical brake on abusing it.

**The fix:** define the real policy (requests per window) and enforce it per user and per token, not just per IP and not just against bursts. A correctly configured sliding-window or token-bucket limiter should reject sustained overage with 429 and an honest Retry-After. Make the advertised headers match the real limiter, apply stricter limits to sensitive endpoints, and confirm the limit holds across load-balanced instances.

### 5. Log anyone out with a link (Logout CSRF — Low)

The smallest one, but a clean example. Logout was a plain GET:

GET /logout

Any page the victim visits can make their browser fire a GET (an image tag, a link, a redirect). So a link, or an embedded resource, pointed at /logout terminates the victim's session using their own browser's auth context, no credentials, no token needed. It's not account takeover, the impact is forced logout and disruption, but during a time-sensitive workflow in a lending back office, repeated forced logouts are more than a nuisance.

**The fix:** state-changing actions don’t belong on GET. Make logout a POST with a CSRF token, validate Origin/Referer, set SameSite cookies as defense in depth, and make sure logout only ever ends the requesting user's own session. The rule is old and still broken everywhere: **GET must not change state.**

### The one root cause

Five findings, one sentence underneath all of them: **the server trusted the client to be honest about identity, authorization, or state.**

- Password change and employee read trusted a client-supplied **object id** (user\_id, employee\_id) instead of checking permission against it.
- The forced password change trusted a client **cookie** instead of server-side account state.
- Logout trusted a cross-site **GET** instead of a verified intentional request.
- The rate limiter trusted that abuse would always look like a **burst**.

A valid JWT answers “who are you,” and the app kept treating that as if it also answered “and what are you allowed to do to this specific thing.” Those are two different questions, and the second one has to be asked on the server, on every request, against the actual target object. Authentication is the ticket in the door; authorization is checking the ticket at every room. This app checked it once at the entrance and left the rooms open.

### A quick checklist

- Every object-level action (/user/{id}, /employee/{id}, body user\_id) checks that *this* user may act on *this* object, server-side, every time.
- Authorization is user **+** permission **+** target object, never just “has a valid token.”
- Mandatory steps (password change, MFA, KYC) are enforced from server state; flipping a cookie or flag changes nothing.
- Rate limits are enforced per user and per token, against sustained traffic, not only bursts.
- State-changing operations use POST with CSRF protection; GET never changes state.
- Tenant isolation is enforced server-side, not from a client header.
- Sensitive IDs are unpredictable, as a complement to authorization, not a replacement.

### Final thoughts

None of these bugs were clever. There was no exotic payload, no memory corruption, no race. Each was a missing if on the server, the check that should have asked "is this allowed?" and didn't. That's what makes broken authorization the most common serious finding in modern apps, and the most preventable: it isn't hard to write, it's just easy to forget, because the happy path works perfectly without it.

If you build or test an API, do one thing this week: take your lowest-privileged account, keep its token, and change one id in a request, in the URL, in the body, in a cookie. If the server gives you something that account shouldn’t have, you’ve found the same bug I did, five times.

### About me

I’m Vignesh Kumar, a security researcher working across application security, DevSecOps, cloud security, and vulnerability research.

I share practical findings from security assessments and responsible disclosures to help improve the security of real-world systems.

*This write-up is fully anonymized — no target, host, token or real identifier is included — and describes testing performed under authorization. The techniques are shared for defending and testing systems you own or are authorized to assess.*
