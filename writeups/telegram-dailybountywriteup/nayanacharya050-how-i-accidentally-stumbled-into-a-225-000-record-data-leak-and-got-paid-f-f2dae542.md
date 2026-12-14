# How I Accidentally Stumbled Into a 225,000-Record Data Leak (And Got Paid For It)

- **Source URL:** https://medium.com/@nayanacharya050/how-i-accidentally-stumbled-into-a-225-000-record-data-leak-and-got-paid-for-it-751e6f3ad1fd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260706072655/https://medium.com/@nayanacharya050/how-i-accidentally-stumbled-into-a-225-000-record-data-leak-and-got-paid-for-it-751e6f3ad1fd
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14387 (id 14387)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Accidentally Stumbled Into a 225,000-Record Data Leak (And Got Paid For It)

“The best bugs aren’t found. They find you — usually at 2 AM when you’re half-asleep and the coffee has gone cold.”


I didn’t plan to pop open a company’s entire internal database on a random Friday afternoon. I was just bored, curious, and had Burp Suite open. Thirty minutes later, I was staring at 225,000+ company records — VIP lists, HubSpot CRM links, internal sales territories, employee UUIDs — all sitting wide open, no authentication, no rate limits that mattered, no warnings.

This is that story.

## Act I: The Invitation (Enter the Bug Bounty)

It started like every good recon session does — a scope. The company had a public bug bounty program. I’m not going to name them here (responsible disclosure, you know the drill ), but they were a large Southeast Asian tech platform with a multi-sided product: a public-facing app AND a separate employer-side portal.

Most hunters focus on the user-facing app. Too many eyes, too many dupes.

Me? I always go for the **employer/business portal**. It’s where the real data lives — internal tooling, admin APIs, CRM integrations. Companies build these fast, ship them faster, and security review them… slowest.

First rule of bug bounty hunting: **go where nobody else is looking.**

## Act II: Recon Like a Maniac

My recon stack for this engagement was lean:

- **Burp Suite Pro** — my main proxy, intercepting everything
- **ffuf** — directory and endpoint fuzzing
- **Google Dorks** — because free recon never dies
- **JS scraping** — pulling endpoints from bundled frontend JavaScript
- **Wayback Machine** — historical endpoints that devs forget to deprecate

I fired up the employer portal in the browser with Burp running silently in the background. Every click, every page load, every API call — all being captured and logged.

The first thing I do on any new target is just *use the app normally*. Create an account, click around, browse the UI. I’m not hacking yet — I’m building a mental map of the application. What features exist? What data does the app request? What endpoints show up in the proxy history?

This is called **passive recon**, and most beginners skip it. Big mistake. You can’t find abnormal behavior if you don’t know what normal looks like.

After about 20 minutes of just browsing, I had a juicy list of API endpoints in my Burp history. And one of them immediately caught my eye:

`GET /api/companies?limit=5`
## Act III: The Endpoint That Shouldn’t Exist (Like That)

On the surface, `/api/companies` makes total sense for an employer portal. You need to look up companies, right? Maybe for a search feature, maybe for an autocomplete dropdown.

But something felt off.

I right-clicked it in Burp, sent it to Repeater, and did what every hacker should do first:

**I removed the Authorization header.**

```
GET /api/companies?limit=5 HTTP/1.1
Host: employers.[REDACTED].com
```
No cookies. No bearer token. Nothing.

I clicked Send.

```
HTTP/1.1 200 OK
Content-Type: application/json
```
```
{
  "count": 225053,
  "data": [
    {
      "name": "[COMPANY NAME REDACTED]",
      "EmployerServiceRepId": "f0aa489e-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "isVIP": false,
      "isApprovedToTalentHunt": false,
      "acquiredByTeam": null,
      "hubspotLink": null,
      "verificationTier": {
        "type": null,
        "userName": null
      },
      "freeSubscriptionPlanGroupId": null,
      ...
    }
  ]
}
```
My jaw dropped.

`count: 225053`.

**Two. Hundred. And. Twenty-Five. Thousand. Records.**

No auth. No session. No nothing. Just a raw `GET` request to a public hostname and the entire company database is sitting in the response.

*bro.*

## Act IV: Wait, It Gets Worse (It Always Gets Worse)

At this point I’m thinking: okay, maybe the data is sanitized? Maybe these are just public-facing company profiles? Maybe the internal fields are stripped for unauthenticated callers?

I paged through more records. Changed the `offset` parameter.

`GET /api/companies?limit=200&offset=5000`
And there it was. The fields that should NEVER be in a public API response:

## `EmployerServiceRepId`

A UUID identifying a specific internal employee — the account manager assigned to each company. Not just a generic ID — a **staff enumeration vector**. Across 101 randomly sampled records, I found **19 distinct UUIDs**. This means you can map out which internal employees are managing which accounts. That’s a direct line to targeted phishing and social engineering attacks.

## `hubspotLink`

Live, clickable URLs to the company’s internal HubSpot CRM. We’re talking direct links to active deal records and contact pages inside their private CRM portal.

`"hubspotLink": "https://app.hubspot.com/contacts/[PORTAL_ID]/deal/[DEAL_ID]/"`
This exposes *active sales relationships*. Deal values. Pipeline stages. Which companies are in active negotiations. From a competitive intelligence standpoint, this is devastating.

## `isVIP` / `isApprovedToTalentHunt` / `freeSubscriptionPlanGroupId`

Internal subscription tier classifications. In my 101-record sample alone: **19 VIP companies** identified. A competitor could trivially pull this to map out the platform’s highest-value customers.

## `acquiredByTeam`

Internal sales territory attribution strings. Things like `"JABODETABEK"`, `"CENTRAL_JAVA"`. Exposes the company's internal sales org structure and regional breakdown.

## `verificationTier`

Internal verification type AND the username of the Glints employee who performed the verification.

This isn’t a data leak. **This is a full internal org chart and CRM dump, served unauthenticated, paginated, at scale.**

## Act V: Proving the Depth (The 220,000 Offset Test)

At this point I needed to establish *how bad* the pagination was. Could I actually enumerate the whole database, or was there a hard cutoff somewhere?

`GET /api/companies?limit=5&offset=220000`
Response: `HTTP 200`. Six records returned. Real company names. Real internal fields.

So yes — even at offset `220,000`, the API keeps serving data. The entire database is enumerable. A malicious actor with a basic Python script could have downloaded all 225,000+ records overnight without triggering any authentication challenge.

```
# What an attacker script might look like (conceptual illustration only)
import requests, time
```
base\_url = "https://employers.\[REDACTED\].com/api/companies"

offset = 0

limit = 101

all\_records = \[\]while True:

r = requests.get(base\_url, params={"limit": limit, "offset": offset})

data = r.json().get("data", \[\])

if not data:

break

all\_records.extend(data)

offset += limit

time.sleep(0.5) # be polite lol

No auth. No rate limiting that would stop a determined scraper. No CAPTCHA. Just… vibes.

## Act VI: The Cosmetic Fix (Don’t Be Fooled)

Here’s where it gets interesting from a security engineering perspective.

At some point after the initial discovery, the `count` field in the response changed:

`"count": 0  // was previously 225053`
Aha. Someone noticed *something* and deployed a quick fix. They suppressed the total record count. Maybe to prevent easy enumeration of the database size. Maybe to hide the scope of the exposure.

But here’s the thing — and this is a critical lesson for developers reading this:

**Hiding metadata is NOT a security control.**

The data is still there. The endpoint is still unauthenticated. The `offset` parameter still works. The internal fields are still in every response. Returning `count: 0` is the API equivalent of covering your eyes and thinking you're invisible.

This is a cosmetic patch, not a remediation. And it’s a pattern I see constantly — teams under pressure make a visible change to “fix” something, but the underlying vulnerability remains untouched.

*The CVSS score doesn’t care about your count field.*

## Act VII: The Full Vulnerability Chain (Business Logic Break)

Let me put on my CVSS hat for a second and explain why this matters beyond just “oops, the data is public.”

The attack chain here is:

```
Unauthenticated Actor
        │
        ▼
GET /api/companies?limit=101&offset=N
(No auth required)
        │
        ▼
Receives: EmployerServiceRepId (staff UUIDs)
          hubspotLink (live CRM URLs)
          isVIP (premium customer flag)
          acquiredByTeam (sales territory)
          verificationTier.userName (employee username)
        │
        ├──► Staff Enumeration → Spear phishing internal employees
        │
        ├──► CRM Exposure → Competitive intelligence on active deals
        │
        ├──► VIP List → Targeted attacks on highest-value accounts
        │
        └──► Full DB Dump → 225k records scraped overnight
```
This isn’t just information disclosure. It’s an unauthenticated read on a highly sensitive internal data model that bridges public company profiles with private CRM and HR infrastructure.

**CWE-200: Exposure of Sensitive Information to an Unauthorized Actor.** Classic. Textbook. Embarrassingly preventable.

## Act VIII: The Other Findings (The Rabbit Hole Goes Deeper)

The companies endpoint was just one of four findings from this engagement. While I was poking around:

**Finding 1 — BOLA on Resume Objects (Critical)** A Broken Object Level Authorization vulnerability where an authenticated user could access, download, and potentially modify another user’s resume data — just by changing a candidate ID in the request. CVSS Critical. This is the kind of bug that gets you a P1 payout and a very anxious email from the security team.

**Finding 2 — Shadow Profile Injection (Medium)** The account creation endpoint allowed unauthenticated callers to pre-create “ghost” profiles — candidate records that exist in the system before the actual user signs up. Depending on how the signup flow reconciles these, it opens doors for profile hijacking or data poisoning.

**Finding 3 — No Re-auth on Credential Changes (High)** Changing your password or email address didn’t require entering your current password. So if an attacker gets access to an active session (XSS, session fixation, borrowed device), they can permanently take over the account without knowing the original credentials. Classic account takeover escalation vector.

Each of these deserved their own report. I triaged them, documented them, and submitted them separately with clear reproduction steps and impact assessments.

## Act IX: Writing the Report (This Part Matters More Than You Think)

A lot of hunters find great bugs and write mediocre reports. Then they wonder why they got a Low payout on a High-severity finding.

Here’s my report structure for the API leak:

```
Title: Unauthenticated /api/companies Endpoint Exposes 225k+ Records 
       Including Internal CRM Data and Staff UUIDs
```
Severity: Low (CVSS 5.3) — upgraded to Medium for business impactDescription:

- Clear explanation of the vulnerability

- Why it's a problem beyond just "data is visible"

- Business impact: staff enumeration, CRM exposure, competitive intelProof of Concept:

- Step-by-step reproduction (curl commands, not just screenshots)

- Multiple test cases (unauthenticated access, HubSpot links, offset depth)

- Date and time of each test

- HTTP request/response pairs (sanitized of real data)Validation Results:

- Table of test cases with pass/fail verdicts

- Specific field counts (19 VIP companies, 4 HubSpot links, etc.)Impact Assessment:

- Staff enumeration → social engineering

- CRM link exposure → competitive intelligence

- Full pagination → bulk data scraping riskRemediation:

- Strip internal fields from unauthenticated responses

- Apply field-level authorization (role-based field visibility)

- Require authentication for full company data access

- Monitor for bulk pagination patterns (offset abuse)

Clear. Organized. Actionable. No fluff, no filler.

The security team should be able to read your report, understand the issue, reproduce it, fix it, and verify the fix — without having to ask you a single follow-up question.

*Your report is your product. Write it like one.*

## Act X: The Patch (What Good Remediation Looks Like)

For a finding like this, the proper fix isn’t complicated — it’s just boring, and boring is good in security:

**1. Field-level authorization on the API response** Before serializing the company object, check the caller’s role. Unauthenticated or low-privilege callers get a stripped response:

```
// Public response (unauthenticated)
{
  "name": "Acme Corp",
  "industry": "Technology",
  "size": "50-100"
}
```
```
// Authenticated internal response
{
  "name": "Acme Corp",
  "industry": "Technology",
  "size": "50-100",
  "EmployerServiceRepId": "...",
  "isVIP": true,
  "hubspotLink": "...",
  ...
}
```
**2. Authentication gate for the endpoint** If the endpoint’s only legitimate unauthenticated use case is a public company directory, limit the endpoint to *exactly* that use case — with a separate internal endpoint for full data access.

**3. Pagination abuse monitoring** Flag any unauthenticated caller making requests with incrementing `offset` values across multiple calls. That's a scraper pattern, and it should trigger a rate limit or CAPTCHA challenge.

## Lessons Learned (The Part You Actually Remember)

## For hunters:

- **The employer/business portal is almost always less hardened** than the consumer app. Start there.
- **Always test unauthenticated.** Remove your auth token and replay every interesting request. You’d be shocked how often it still works.
- **Parameter tampering is underrated.** `offset`, `limit`, `page`, `cursor` — these pagination parameters are your best friends for testing data access boundaries.
- **Cosmetic fixes are not fixes.** If you see a quick patch that suppresses a field but doesn’t add auth, re-test the endpoint. The vulnerability is almost certainly still present.
- **Write your reports like a senior dev will read them** — because they will, and they’ll judge the severity partly by how well you articulated the impact.

## For developers:

- **Never trust the frontend to hide sensitive data.** If a field is in the API response, it’s accessible. Period.
- **Field-level authorization is not optional.** Row-level access control is great, but you also need to control *which fields* each caller can see within each row.
- **Authentication ≠ Authorization.** Adding a login wall doesn’t mean the data is protected — you still need to check what each authenticated user is allowed to see.
- **Suppressing metadata is not security.** `count: 0` doesn't prevent pagination enumeration. Attackers can tell the database is there by the fact that records keep coming back.

## Epilogue: The Disclosure

I reported all findings through the program’s official channel with full documentation, PoCs, and suggested remediation steps. Response was professional and timely. Findings were triaged, acknowledged, and passed to the engineering team.

This is how bug bounty is supposed to work. Hunters find bugs, disclose responsibly, companies fix them, users stay safe. Everyone goes home happy (and ideally, someone goes home with a bounty payment ).

The internet is full of these kinds of bugs. APIs built for internal tooling, exposed on public subdomains, never audited for what data they’re actually returning to unauthenticated callers. It’s one of the most common vulnerability classes in modern web applications, and it’s almost always low-hanging fruit for anyone willing to slow down and actually *look* at what the API is sending back.

The best bug you’ll ever find isn’t behind a complex exploit chain. It’s behind the headers tab in Burp Suite, where someone forgot to check if removing the Authorization header still returns HTTP 200.

*Stay curious. Stay ethical. Break things responsibly.*

*— Happy hunting*

**Tags:** `#BugBounty` `#APISecuirty` `#PenTest` `#BOLA` `#IDOR` `#InfoSec` `#HackerLife` `#ResponsibleDisclosure` `#WebSecurity` `#CyberSecurity` `#BugBountyTips` `#RedTeam` `#Recon` `#DataLeakage` `#CWE200`

*If you found this useful, drop a clap (or 50, they’re free). Follow for more writeups — I drop these whenever I find something interesting.*

*All findings in this writeup were disclosed responsibly through official bug bounty channels. Company names, specific URLs, CRM data, employee identifiers, and all other sensitive information have been redacted. Never test systems without explicit authorization.*
