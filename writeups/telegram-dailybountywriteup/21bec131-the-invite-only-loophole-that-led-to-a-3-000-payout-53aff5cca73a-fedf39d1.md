# The “Invite Only” Loophole That Led to a $3,000 Payout

- **Source URL:** https://medium.com/@21bec131/the-invite-only-loophole-that-led-to-a-3-000-payout-53aff5cca73a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260503050645/https://medium.com/@21bec131/the-invite-only-loophole-that-led-to-a-3-000-payout-53aff5cca73a
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13456 (id 13456)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The “Invite Only” Loophole That Led to a $3,000 Payout

There is a specific kind of adrenaline that hits when you find a bug in a system that’s supposed to be “Invite Only.” It feels like finding a master key under the doormat of a high-security vault.

Last summer, I was invited to a private bug bounty program for a high-end SaaS platform. They handle sensitive corporate data, so their security posture was tight. No public registration, no open APIs just a clean, white-labeled login page.

Here’s how a simple logic flaw in their invitation system turned into a **$3,000 bounty.**

## The Strategy: Hunting the Invisible

Since I couldn’t sign up for an account, I had to wait for the program to give me a test login. Once inside, most hunters immediately go for the “juicy” stuff: data exports, billing, or user permissions.

I decided to look at the **“Invite Team Member”** feature.

When you invite a colleague, the app sends an email with a unique token. The URL looks something like this:

[https://app.target-saas.com/join?token=abc123xyz&org\_id=99](https://app.target-saas.com/join?token=abc123xyz&org_id=99)

I noticed two things immediately:

1. The `token` looked like a complex hash (hard to guess).
2. The `org_id` was a simple integer.

## The “What If” Moment

I wondered: *What happens if I use a valid token meant for Organization A, but change the org\_id to Organization B?*

I created two test accounts (Org A and Org B). I sent an invite from Org A to my secondary email. Instead of clicking the link, I intercepted the request and changed `org_id=99` (Org A) to `org_id=100` (Org B).

**The Result:** The system gave me an error. “Token does not match Organization.”

Good. They were validating the relationship between the token and the ID.

**But then I tried a “Null Byte” injection.** I sent the request again, but this time I tried to confuse the backend database. I passed a secondary `org_id` in the parameters, effectively asking the server: "Check this token for Org A, but actually log me into Org B."

The request looked like this:

`POST /api/v1/accept-invite`

`{"token": "VALID_TOKEN_ORG_A", "org_id": "100", "target_org": "1"}`

The `target_org` was the kicker. I set it to `1`—usually the ID for the platform’s own internal "Global Admin" organization.

## The Breach: Total Account Takeover

The screen flickered, the loading spinner whirled for a second longer than usual, and then… **Welcome, Admin.**

I wasn’t in Org A. I wasn’t even in Org B. I was logged into the **Master Admin Panel** of the entire platform. I had full view of every customer, every document, and every decrypted API key in their database.

It was an **Insecure Direct Object Reference (IDOR)** combined with a logic flaw. The server validated the token for *my* organization but failed to verify if I had the right to join the *target* organization I appended to the request.

## The Payday

I shut down my browser immediately. In the world of bug hunting, once you prove you have access, you stop. Exploring further without permission is the fastest way to turn a bounty into a legal headache.

**Milestone Timeframe Report Submitted —** 2:00 PM

**Status: “Triaged — Critical” —** 2:45 PM

**Fix Deployed —** 6:00 PM

**Total Bounty — $3,000**

The security team was stunned. They had focused so much on encrypting the tokens that they forgot to verify the destination of the user once the token was “validated.”

𝒯𝒶𝓃𝓋𝒾 ♡
