# OTPs Gone Wild

- **Source URL:** https://medium.com/@chorfimajd22/otps-gone-wild-when-one-time-means-multiple-times-9ae883b0cf18?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260305091704/https://medium.com/@chorfimajd22/otps-gone-wild-when-one-time-means-multiple-times-9ae883b0cf18
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10087 (id 10087)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# bugOTPs Gone Wild: When “One-Time” Means… Multiple Times? 🤔🔐💥

## 🧭 Introduction

Some bugs scream in your face. Others quietly whisper,

*“Hey… this isn’t supposed to happen, right?”*


This one? It was the whisper type. A casual evening testing an OTP login flow turned into a strange discovery: multiple valid one-time passwords (OTPs) — all generated at the same time, all working, none canceling the others out.

Let’s walk through how I found it, what it means, and why “one-time” might need a rebrand. 😅

🛠️ **Steps to Reproduce**

We’ll call the app `redact.app` for obvious reasons. Here's how the flow goes down:

1. Start logging in using the “one-time code” option (email or SMS).
2. Wait a few seconds, hit **resend code**, and intercept that request.
3. Open your toolkit of choice — I used Burp Suite — and send that same request **multiple times in parallel** (grouped in Repeater or using a turbo intruder).
4. The result? **Multiple valid OTPs** show up. Each one different. Each one accepted by the verification endpoint.

And just like that, the idea of a “one-time” password felt more like a suggestion than a rule. 🚪📩

🧠 **What’s Going On**

In a normal world:

- A new OTP cancels the old one.
- Only one valid code exists per session or time window.
- Once used, the code becomes invalid instantly.

But here:

- You can send parallel OTP generation requests.
- Each one creates a separate valid code.
- The backend happily keeps them all valid.

This opens the door for something subtle but dangerous — a window where **multiple valid keys** exist for the same lock. No revocation. No conflict.

It’s like handing out extra keys to your apartment every time someone knocks on the door too quickly. 🗝️🗝️🗝️

⚠️ **Why This Matters**

Sure, an attacker still needs access to one of the codes. But now:

- Brute-force attacks become **easier**, with multiple correct codes in circulation.
- OTP interception becomes **more forgiving** — more codes = more time.
- If combined with phishing or delivery delays (like SMS latency), it gives attackers a **much bigger window of opportunity**.
- It weakens the security of both passwordless logins and 2FA — especially where user behavior is predictable.

📚 **What I Took Away**

This bug reminded me of two important truths in security testing:

1. **Race conditions aren’t always about speed — they’re sometimes about duplication.**
2. When testing something labeled “one-time,” always test what happens if you ask for it… more than once.

Because if your system lets multiple valid codes exist at once, it’s no longer a true OTP — it’s more of a “Try-Your-Luck Token” 🎲😄

💬 **Final Thoughts**

Not every bug ends in drama or a flashy exploit. But this one? It was subtle, impactful, and quietly broke an important rule.

It’s the kind of bug that makes you look twice at login flows, wonder about edge cases, and remember:

*Sometimes, the most “normal” features hide the best surprises.*


Stay curious, stay skeptical — and next time you see “resend code,” give it a few extra taps. You never know what might show up.

*Follow me for more bug bounty stories and low-key weirdness that breaks high-stakes systems.* 🐛🧠
