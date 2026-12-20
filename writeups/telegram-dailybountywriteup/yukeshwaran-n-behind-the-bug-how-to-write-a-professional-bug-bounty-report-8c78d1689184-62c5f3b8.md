# Behind the Bug

- **Source URL:** https://medium.com/@Yukeshwaran-N/behind-the-bug-how-to-write-a-professional-bug-bounty-report-8c78d1689184?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250917084150/https://medium.com/@Yukeshwaran-N/behind-the-bug-how-to-write-a-professional-bug-bounty-report-8c78d1689184
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10285 (id 10285)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Behind the Bug: How to Write a Professional Bug Bounty Report**

*Write a Bug Report That Doesn’t Get Ignored 😤💻*

“Found a bug? Cool. But if your report looks like a cryptic scroll from 2003, no one’s reading it.”

— Literally every triager ever

## Yo, what’s this about?

So you finally found a real bug—maybe it’s a session fixation, auth bypass, or something juicy like a pre-account takeover.

**Now what?** Time to write the bug report that gets you triaged (or paid 👀).

The problem?

Too many beginners fumble this part. They:

- Write like they’re texting a friend,
- Forget key steps,
- Or paste Burp logs with zero context

This article is your **Gen Z-friendly, bug bounty-ready** guide to writing bug reports that are

✅ Clear

✅ Reproducible

✅ Professional (but not boring)

## Your Go-To Template (The One I Actually Use)

Here’s my real bug report format. Clean, simple, and dev-friendly.

```
## Title:
[Bug type] on [domain] leading to [impact]
## Summary:
Quick summary of what the bug is, how it works, and what the impact could be.
## Steps To Reproduce:
1. [Step 1 – what you clicked/did]
2. [Step 2 – where the bug triggered]
3. [Step 3 – what you observed]
## Supporting Material/References:
- [Attach screenshot / BurpSuite request / video link]
## IP Address:
[Your public IP for identification]
## Timestamp:
[Date and time you tested it]
```
## Real Example (From My Adidas Bug)

Let me show you how I filled this for a real bug I found:

### Title:

**Session Fixation on adidas.com leading to Unauthorized Access Post Password Change**

### Summary:

A user logs in from two browsers. If they change their password in one browser, the session in the other browser remains active—meaning the attacker still has access to the account after the password change.

### Steps to Reproduce:

1. Log into the same account in **Browser A** and **Browser B**
2. In Browser A, change the password from account settings
3. In Browser B, refresh the page
4. You’re still logged in and can perform all actions (change DOB, add to cart, etc.)

### Supporting Material:

- \[Session fixation PoC video attached\]
- \[BurpSuite request logs\]
- \[Screenshot showing two browsers logged in\]

### IP Address:

192.0.2.101

### Timestamp:

Dec 30, 2024–11:45 PM IST

## Why This Format Slaps:

- Devs can **copy-paste steps** and reproduce it instantly
- Attachments give **visual proof**
- Summary gives **context** (no guesswork needed)
- Timestamps/IP show **transparency**

## 🚩 Don’t Do This:

- ❌ “Bug found pls fix”
- ❌ Dumping 5 screenshots with no explanation
- ❌ Writing a 2-page essay—nobody’s reading it
- ❌ Using slang without structure

## ✅ Do This Instead:

- ✅ Use headers
- ✅ Be chill, but clear
- ✅ Attach PoC
- ✅ Show impact (“this lets attacker access X”)
- ✅ Always number your steps

## Final Tips for Fellow Bug Hunters:

- The more **dev-friendly** your report is, the faster it gets triaged
- Use your template like a checklist
- Focus on **impact + reproducibility**
- Don’t assume—explain everything
- Always be professional—even if the bug is obvious
