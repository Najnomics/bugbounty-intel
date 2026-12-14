# Unauthenticated API Field Bypass — Leaking Internal Scores, Enterprise Data & User PII.

- **Source URL:** https://medium.com/@krithickcyber/unauthenticated-api-field-bypass-leaking-internal-scores-enterprise-data-user-pii-5b695be10897?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260425195600/https://medium.com/@krithickcyber/unauthenticated-api-field-bypass-leaking-internal-scores-enterprise-data-user-pii-5b695be10897
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13383 (id 13383)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Unauthenticated API Field Bypass — Leaking Internal Scores, Enterprise Data & User PII.

## I Asked a Public API a Question It Wasn’t Supposed to Answer — And It Told Me Everything

*How a single query parameter exposed internal moderation scores, enterprise secrets, and user data — no login required.*

There’s a special kind of joy in bug bounty hunting. It’s not the money (okay, it’s a little bit the money). It’s that moment when you send a request that *shouldn’t* work — and the server just… answers. Politely. In full detail. Like it’s been waiting for you to ask.

That’s exactly what happened when I started poking at a well-known e-learning platform’s REST API.

## The Setup — What I Was Looking At

The target runs a public REST API used internally to power the platform — course listings, user reviews, all the usual stuff. Nothing suspicious on the surface.

But APIs have a habit of being more generous than they should be. And this one had a particularly interesting query parameter: `fields[]`.

The idea behind `fields[]` is innocent enough — let the client request only the data it needs. Instead of returning a 50-field JSON blob, you ask for just the fields you want. Clean. Efficient. Sensible.

The problem? Nobody told the server which fields were *off-limits*.

## Finding 1 — Their Internal Report Card (That You Were Never Supposed to See)

I started with a simple curl request. I asked for a field called `quality_review_process` on the course endpoint:

bash

```
curl -s 'https://[target]/api-2.0/courses/[course_id]/?fields%5Bcourse%5D=quality_review_process' \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
```
The response came back instantly:

json

```
{
  "_class": "course",
  "id": "[course_id]",
  "quality_review_process": {
    "_class": "quality_review_process",
    "id": "[internal_id]",
    "status": "approved",
    "score": 85.0,
    "admin_rating": 7
  }
}
```
I stared at this for a second.

**score: 85.0**

**admin\_rating: 7**

**No authentication. No login. Nothing.**

To confirm this data wasn’t just hiding somewhere in the page source, I searched the full HTML of the course page for these fields. Zero occurrences. Not once. This data lived purely in their internal systems — and the API was handing it out like free samples at a grocery store.

I ran the same request on a few more courses, just to be sure:

CourseInternal ScoreAdmin RatingCourse A (Popular ML course)85.07Course B (Popular Python course)65.07Course C (Web Dev course)0.07

So why does this matter? Because `score` directly influences course ranking and visibility on the platform. If you're an instructor — or a competitor — knowing the internal quality scores of other courses gives you an unfair edge. You could reverse-engineer the ranking algorithm. You could game the system. You could figure out exactly why your course sits at position 47 while someone else's is at position 3.

Their internal report card. Handed out unauthenticated. Zero clicks required.

## Finding 2 — Enterprise Secrets in Plain Sight

Okay, so internal moderation scores were leaking. Cool. Let’s keep going.

Next I tried `content_collections`:

bash

```
curl -s 'https://[target]/api-2.0/courses/[course_id]/?fields%5Bcourse%5D=content_collections' \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
```
This one made me put my coffee down.

The response returned a list of internal enterprise collection names — curated content bundles sold to corporate clients. And they were… *very* descriptive:

Collection NameWhy It’s a Problem`[DO NOT USE] - Security Testing Collection`Exposes internal security testing infrastructure`Region-Only Collection`Reveals geo-restricted content strategy`Federal Collection (English)`Confirms a government contract`custom_[client]_collection`Identifies a specific enterprise customer`DECOMMISSIONED Government Collection`Reveals decommissioned infrastructure`custom_[Partnership]-JUNO`Internal partnership program name`AI Growth Test`Active A/B testing strategy

The one that got me was `[DO NOT USE] - Security Testing Collection`. Someone on the team literally named it that — presumably so *internal* people wouldn't accidentally use it. Not exactly planning for the possibility that randos on the internet could just... ask for it.

And the Federal Collection? That’s a government contract sitting right there in an unauthenticated API response. That’s not just a data leak — that’s potentially sensitive from a business confidentiality standpoint.

None of this appeared anywhere in the platform UI. I checked. Zero occurrences in the HTML source.

## Finding 3 — User PII Through the Back Door

By now I was on a roll. Let’s check the reviews endpoint:

bash

```
curl -s 'https://[target]/api-2.0/courses/[course_id]/reviews/?page=1&page_size=1&fields%5Buser%5D=surname,created,locale,permissions' \
  -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
```
This returned user data that isn’t shown anywhere in the UI:

- **Account creation date** — exact timestamp
- **Locale** (`en_US`) — not displayed publicly
- **Permissions array** — internal permission flags

The kicker? If you hit the direct user profile API endpoint, you get a 403:

bash

```
curl -s 'https://[target]/api-2.0/users/[username]/'
# → {"detail":"You do not have permission to perform this action."}
```
The front door is locked. But the window around the back — the reviews endpoint — hands you the same data without blinking.

This is the kind of thing that makes API security so interesting (and so painful). The auth check exists. It just doesn’t apply consistently.

## The Root Cause — Why Did This Happen?

Here’s the technical explanation, and it’s a classic.

The API uses presets like `@all` and `@default` to define safe field sets. The allowlist enforcement applies to these presets. But when you explicitly request an individual field by name — `fields[course]=quality_review_process` — the preset logic is bypassed entirely.

The serializer falls through to the raw model definition, which has no concept of “this field is internal.” If the field exists on the model, it gets returned.

```
fields[user]=@all          → 9 fields (safe preset, allowlist enforced)
fields[user]=permissions   → Returns permissions (allowlist NOT enforced)
```
Classic case of “we secured the common paths but forgot about the edge cases.” The allowlist was never designed to handle arbitrary field requests.

## The Bonus Round — Extra Internal Flags

While I was at it, `fields[course]=@all` returned a bunch more fields that don't appear anywhere in the UI:

FieldExample Value`is_bannedfalseis_owner_terms_bannedfalseis_marketing_boost_agreedtrueis_gen_ai_policy_opted_infalseearnings$0.00google_in_app_product_idandroid.course.consumable.5`

Course earnings. Marketing agreements. AI policy opt-ins. All sitting there, unauthenticated, in the API response.

## The Fix — What Should Have Been Done

The remediation here is pretty straightforward:

1. **Enforce a per-endpoint field allowlist** that applies to *both* presets and individual field requests — not just one.
2. **Remove sensitive fields** from public serializers entirely. If it’s not shown in the UI, it shouldn’t be in the API.
3. **Use separate serializer classes** for public vs. authenticated contexts. What an unauthenticated user can see should be defined explicitly, not inherited from a model.

The rule of thumb: if a field shouldn’t be visible in the UI, it shouldn’t be accessible in the API either — regardless of how it’s requested.

## Takeaway

This vulnerability is a textbook **OWASP API3:2023 — Broken Object Property Level Authorization**. It’s not glamorous. There’s no RCE, no account takeover. But the impact is real:

- Internal moderation data that can be used to game the ranking algorithm
- Enterprise customer identities exposed publicly
- User PII leaking through an unprotected endpoint
- Business-sensitive contracts and internal infrastructure revealed

The lesson for developers: your field allowlist needs to cover *every* way a field can be requested — not just the happy path.

The lesson for hunters: always look at what parameters an API accepts. `fields[]`, `include[]`, `expand[]` — these are gold. APIs that let clients choose what to return often forget to enforce what clients *shouldn't* be able to choose.

**Platform**: HackerOne | **Severity**: High | **Date**: April 2026

**Method**: Manual curl only | **Auth used**: None | **Data modified**: None

*If you found this useful, follow along — I write about real vulnerability findings, red team techniques, and AI-augmented security research. More writeups coming.*
