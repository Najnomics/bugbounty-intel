# How I Earned $50 for a Session Bug That Never Got Properly Killed

- **Source URL:** https://medium.com/@sangpalisha/how-i-earned-50-for-a-session-bug-that-never-got-properly-killed-899d04b30aa5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251028020149/https://medium.com/@sangpalisha/how-i-earned-50-for-a-session-bug-that-never-got-properly-killed-899d04b30aa5
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11391 (id 11391)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Earned $50 for a Session Bug That Never Got Properly Killed

It’s funny how we tell users to “log out and all sessions will end” — and then casually fail to do it ourselves. So yes, I found what I’ll call a *session zombie* bug at a coffee chain’s website, I reported it, and… I ended up with $50. Let’s walk through this.

## “All sessions will be invalidated on password change” — or so they say

The stage: I logged into an account at target.com. Then I opened two browser containers—let’s call them Container A and Container B—for the *exact same account*.

In Container A I changed the password (expected outcome: container B dies, session ends).

In Container B… nothing. I refreshed pages—saw orders, payment methods, addresses—all worked. I even updated payment information in B, then in A re-logged in to find those updates were reflected. That’s when I raised an eyebrow:

*If the session was supposed to be dead, why does it keep editing things?*


This highlights a common weakness: password change should mean “bye-bye old session”. Instead, Container B happily carried on like nothing changed.

## Why this matters

Session persistence after password reset is more than a minor annoyance.

- If someone stole your session cookie (yes, they can), they shouldn’t still have full control after you’ve changed your password.
- Payment methods and addresses are exposed — this isn’t low-impact drama, this is *account takeover* risk.
- The cognitive dissonance: users are told “change your password if you suspect something” — yet the system doesn’t enforce “other old sessions, get out”.

This aligns with Bugcrowd’s taxonomy: **Failure to Invalidate Session on Password Change** is listed under P4. But if it leads directly to account takeover… we might be looking squarely at **P2** territory.

## The head office’s reply

When Target’s security team finally responded, their tone was cordial. They wrote:

*“…we believe the answer posted at* [https://www.target.com/responsible-disclosure/#session-invalidation](https://www.target.com/responsible-disclosure/#session-invalidation) *remains valid.” They cited caching: the* 

*payment-methods* *endpoint is “third-party cached”, so there’s a five-minute window in which the stale session persists. They concluded that it’s a* ***P5-severity*** *issue.*

Translation: “Yes, you found something — but we’re treating it as very low impact.”

But here’s the thing: I wasn’t just *viewing* data in the zombie session — I was *modifying* it. I changed payment details, addresses, personal data. I even triggered a password reset from the stale session. That crosses the threshold from “session leftover” to “session exploited”.

## The $50 outcome

Yes — $50. Because apparently, *finding something that may-or-may-not be high severity earns you gratitude at minimal cost*.

To be fair: I appreciate that Caribou acknowledged my submission, offered a reward, and kept a polite tone. But the larger conversation remains: how do we define severity? And when will companies treat password-change session invalidation as the redline it truly is?

## What they should fix

I recommended:

1. Immediately invalidate *all active sessions* on password change.
2. Apply per-session tokens / revocation lists so that cookies from old sessions simply refuse.
3. Ensure sensitive endpoints (payment, orders, addresses) require fresh authentication if session age > X minutes.
4. Rate-limit, monitoring, logging.
5. Avoid relying on “third-party caching windows” as a security justification.

## My takeaway

- Bugs that are **technically valid** can still be rated as “low severity” by the vendor. That’s fine — severity is often context-driven.
- Don’t aim for the “biggest bug ever” — aim for **clear, reproducible, user-impacting issues**.
- Write the report as if the reader is your older cousin who isn’t tech-savvy. Keep the tone human, explain the impact, and show evidence.
- $50 is nice. But the real win is **defining better behaviour in systems** — and mentally logging “old session after password change = seatbelt not buckled”.

Feel free to connect with me here: [https://www.linkedin.com/in/isha-sangpal-133593225/](https://www.linkedin.com/in/isha-sangpal-133593225/)
