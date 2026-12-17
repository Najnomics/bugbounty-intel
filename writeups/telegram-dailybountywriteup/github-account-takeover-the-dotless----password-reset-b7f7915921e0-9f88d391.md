# GitHub Account Takeover

- **Source URL:** https://masimshahzad.medium.com/github-account-takeover-the-dotless-%C4%B1-password-reset-b7f7915921e0
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15051 (id 15051)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### John Gracey showed how Unicode case mapping let a look-alike email receive another GitHub user’s password reset link

*AI-assisted: drafted with AI help from public sources, then reviewed and edited. This is an analytical case study of a public disclosure, not my own discovery.*

*Cover: AI-generated illustration.*

This GitHub account takeover hid inside one letter. GitHub’s password reset matched accounts using a normalized version of the email you typed, then mailed the reset link to the address exactly as you typed it. With a Unicode character that normalizes into a plain Latin letter, those were two different inboxes.

***Disclaimer:*** *Educational and defensive use only. John Gracey reported this to the GitHub Security Bug Bounty in 2016, GitHub fixed it and published a summary on its bounty site, and he wrote about it publicly in December 2019. No working address pairs are given here.*

### Vulnerability Overview

- **Type:** Unicode case-mapping collision in password reset, leading to account takeover
- **CWE (analytical mapping):** CWE-640 (Weak Password Recovery Mechanism for Forgotten Password), CWE-178 (Improper Handling of Case Sensitivity), CWE-176 (Improper Handling of Unicode Encoding)
- **CVE / CVSS:** Not reported
- **Bounty:** GitHub’s bounty page lists the report at 2,500 points; no dollar figure is stated

### How the GitHub Account Takeover Worked (high level)

Case-insensitive email lookup is normal. Users type Mike@ one day and mike@ the next, so systems lowercase or uppercase both sides before comparing.

Unicode makes that harder than it looks. Several characters change into ordinary Latin letters when their case changes. The best-known is the Turkish dotless “ı”, which uppercases to a plain “I”. Others, like the German “ß” or certain ligatures, expand into two letters. Two strings that are different addresses become equal after case conversion.

GitHub’s reset flow had two steps that disagreed:

1. **Lookup** used the converted form, so a look-alike address containing a dotless “ı” matched a real user whose address had an ordinary “i”.
2. **Delivery** used the raw input, so the reset link went to the look-alike address, which the attacker controlled.

GitHub’s own summary sets the limits. It only worked if an email provider allowed Unicode in the local part of an address (before the @) and the attacker could register a colliding mailbox. GitHub’s outgoing mail server rejected Unicode domains, which ruled out look-alike domains for common providers.

The fix was a consistency check: the address stored on the account must match the one that started the reset, so the token only reaches the owner.

### Business Impact

A password reset link is the account. On GitHub that means private repositories, organization access and the ability to push code that others deploy, making a single hijacked maintainer a supply-chain problem.

### Fixing the GitHub Account Takeover Pattern (my own analysis)

**1. Send recovery mail only to the stored address,** never to user input.

**2. Normalize once, at signup,** and refuse new addresses whose normalized form collides with an existing one.

**3. Rate-limit reset requests,** counting every attempt, and answer generically.

\# Pseudocode: reset flow that never mails the submitted string

import unicodedata

def lookup\_key(email):

return unicodedata.normalize("NFKC", email).casefold()

def request\_reset(submitted, users, mailer, limiter, issue\_token):

over\_limit = not limiter.hit(lookup\_key(submitted)) # counts before any early return

user = users.get(lookup\_key(submitted))

if over\_limit or user is None:

return "If the account exists, we sent a link."

mailer.send(to=user.email, token=issue\_token(user.id)) # stored address only

return "If the account exists, we sent a link."

### Key Takeaways

- Never send a secret to an address the requester just typed.
- Compare and deliver using the same canonical value.
- Unicode case conversion is not a one-to-one mapping.

### Credit & Sources

Research by **John Gracey** (@jagracey). Primary sources: [GitHub Security Bug Bounty: John Gracey](https://bounty.github.com/researchers/jagracey.html) and his write-up [Hacking GitHub’s Auth with Unicode’s Turkish Dotless ‘I’](https://dev.to/jagracey/hacking-github-s-auth-with-unicode-s-turkish-dotless-i-460n), 17 December 2019. Facts come from those sources; analysis and code are original.

Next breakdown: another real bug bounty case. Follow @masimshahzad for daily bug bounty breakdowns.
