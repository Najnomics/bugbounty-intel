# Turning a Known Issue into €100 Bounty

- **Source URL:** https://medium.com/@anmolv77654/turning-a-known-issue-into-a-100-bounty-my-bug-bounty-breakthrough-3bd89c281ea9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241218234252/https://medium.com/@anmolv77654/turning-a-known-issue-into-a-100-bounty-my-bug-bounty-breakthrough-3bd89c281ea9
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8220 (id 8220)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Turning a Known Issue into €100 Bounty: My Bug Bounty Breakthrough✨

When we think of **Known Issues** in a bug bounty program, most of us assume they’re dead ends. Programs explicitly mention these issues, so reporting them almost always leads to an “**Out-of-scope**” status.

But what if I told you that **twisting the perspective** of a known issue can get you a bounty?

Let me share how I earned a **€100 reward** for a bug marked as a Known Issue — and how you can learn from it.

# The Vulnerability: Email Verification Bypass

The target program explicitly listed **Email Verification Bypass** under their Known Issues. But instead of ignoring it, I decided to reproduce the bug anyway and look for ways to expand its impact.

Here’s what I did:

1. **Account Creation with a Victim’s Email**:

- I used a victim’s email (unregistered on the platform) to sign up.
- The verification link was sent to the victim’s email.

**2. Bypassing Email Verification**:

- During login, I captured the request using **Burp Suite** and manipulated the response.
- This allowed me to bypass the verification and access the account without the victim’s consent.

At this point, I knew the vulnerability matched the Known Issue. But I didn’t stop there. Instead, I asked myself: **What else can I do?**


## The Twist: 2FA Activation & Permanent Account Lockout

Once inside the account, I explored the **Security Settings** and noticed I could enable **Two-Factor Authentication (2FA)**. Surprisingly:

- The platform **allowed me to activate 2FA without verifying the email** — a clear security flaw.
- Once 2FA was turned on, the victim’s account was **permanently locked out** since they had no access to the 2FA device.

At this point, the vulnerability **impact had shifted entirely:**

1. **2FA Activation Without Email Verification**: This oversight exposed a critical gap in the security flow.
2. **Permanent Account Lockout**: The victim could no longer recover their account.

## From Out-of-Scope to a €100 Bounty

Here’s where the interesting part comes in (refer to the image below):

At first, the triager marked my report as **Out-of-scope**, dismissing it as just another **Known Issue**. But the way I had structured my report made all the difference.

Instead of focusing on the **email verification bypass** (which the company already knew about), I highlighted a **bigger impact**: the ability to **enable 2FA without email verification**. This led to a **permanent account lockout** for the victim, turning the known issue into a bigger security concern.

The clarity and emphasis in my report made the company **reopen it**, and what initially looked like a dead end ended up earning me **€100 in bounty**.

## Key Learnings

1. **Don’t Ignore Known Issues**: They can often be entry points for more impactful exploits.
2. **Think Beyond the Obvious**: Explore what else you can do with a vulnerability, even if it’s documented.

# Bonus: Breaking Business Logic with Race Conditions

My second reported vulnerability involved breaking business logic using a race condition. This bug wouldn’t have been possible without a technique I learned from a YouTube video. If you’re interested in leveling up your bug-hunting game, I highly recommend watching it: **Watch Here.**

Sometimes, inspiration for your first bounty comes from unexpected places.

With this article, I hope I’ve inspired you to revisit those Known Issues on your targets and dig deeper. Who knows? Your next bounty could be hiding in plain sight.

Thankyou for reading it till here💌🤗

Incase you want to ask anything, 

Here is my X profile for you: **AnmolSecSavvy**
