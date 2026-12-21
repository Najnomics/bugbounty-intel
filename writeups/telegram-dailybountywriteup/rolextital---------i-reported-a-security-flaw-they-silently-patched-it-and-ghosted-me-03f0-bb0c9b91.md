# ️‍♂️ I Reported a Security Flaw, They Silently Patched It… and Ghosted Me.

- **Source URL:** https://medium.com/@rolextital/%EF%B8%8F-%EF%B8%8F-i-reported-a-security-flaw-they-silently-patched-it-and-ghosted-me-03f0a02a696b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261028142142/https://medium.com/@rolextital/%EF%B8%8F-%EF%B8%8F-i-reported-a-security-flaw-they-silently-patched-it-and-ghosted-me-03f0a02a696b
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9563 (id 9563)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🕵️♂️ I Reported a Security Flaw, They Silently Patched It… and Ghosted Me.

**How I responsibly disclosed critical vulnerabilities to Temperstack — and got absolutely nothing in return.**

“Bug bounties are supposed to reward researchers. But what happens when companies quietly fix your report and leave you on ‘read’?”


Hi, I’m Rolex. Like many in cybersecurity, I enjoy poking around in applications to find vulnerabilities — not for glory, but to help make the internet a safer place (and yes, sometimes for a little bounty cash on the side).

But not every company plays fair.

Recently, I discovered **two serious vulnerabilities** in the registration and password system of [Temperstack](https://app.temperstack.com/register). I followed their Responsible Disclosure policy to the letter, submitted detailed proof-of-concept steps, even sent follow-ups…

And what did I get?

✅ Vulnerabilities fixed.

❌ No acknowledgment.

❌ No reply.

❌ No bounty.

❌ Not even a thank you.

## 📌 The Vulnerabilities

## 1. 🚨 Input Validation Bypass — Username Field

The frontend blocked usernames with special characters (as it should). But the backend? It didn’t care.

**PoC:** I intercepted the signup request using Burp Suite and changed the name field to \<u>rolex\</u>.

**Result:** Account created successfully.

**Impact:** Potential XSS or HTML injection wherever usernames are rendered.

## 2. 🧱 Password Policy Bypass — Weak Password Accepted

Initially, I thought this could be bypassed during registration, but after a closer look, I discovered it was worse:

You could **update your password to “1”** using the “Update Password” feature — even though the UI enforces complex password rules.

## Get Rolextital’s stories in your inbox

Join Medium for free to get updates from this writer.

**PoC:**

- Create an account with a strong password.
- Login → Go to Update Password.
- Intercept request, change new password to “1”, and forward.

- Done. Now you’re secured with the strength of a toothpick.

## ⏳ Timeline of Silence

- 📅 **April 20:** Reported both bugs with full PoC.
- 🕙 Few hours later: Sent a clarification update.
- 📅 April 21+: Sent a follow-up to check on the status.
- 🧊 Total silence.
- 🎯 Vulnerabilities silently patched.
- 💸 Bounty listed on the site… still ignored.

## 🤐 Responsible Disclosure… or Responsible Ignorance?

I followed their policy. I stayed ethical. I didn’t exploit or go public. I even avoided fuzzing further endpoints out of respect.

But here’s the part that stings:

*They fixed the issues and just moved on. No reply. No recognition. Nothing.*


If they no longer run a bounty, fine. If they don’t consider it in-scope, say so. But ghosting a security researcher after a good-faith report is not just unprofessional — it’s dangerous for the community.

## 🔚 Final Thoughts

Not every vulnerability report ends in a T-shirt, swag, or bounty. That’s fine.

But **every report deserves a response.**

To companies: If you encourage responsible disclosure, **live up to it**.

To fellow researchers: Protect yourself. Screenshot everything. Be transparent. And don’t be afraid to share your story.

Thanks for reading. If you’ve had a similar experience, feel free to share it below. Let’s make the infosec space better — together.

**📩 Found something similar? Want to talk disclosure ethics? Hit me up at rolextital@gmail.com**
