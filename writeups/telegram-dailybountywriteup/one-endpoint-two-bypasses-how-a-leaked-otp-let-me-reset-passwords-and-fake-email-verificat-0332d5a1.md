# One Endpoint, Two Bypasses

- **Source URL:** https://mohammedtayyarat.medium.com/one-endpoint-two-bypasses-how-a-leaked-otp-let-me-reset-passwords-and-fake-email-verification-f347f37b5716
- **Fetched from:** https://mohammedtayyarat.medium.com/feed
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15056 (id 15056)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How a single leaked OTP in a user-profile API broke two authentication controls at once — and why “boring” endpoints are where the real bugs hide.*

Hey hunters! 👋

Every bug hunter has that moment: you fire a boring request at a boring endpoint and the response surprises you.

That is exactly what happened on this engagement. I was testing an authenticated API endpoint on redacted.com. It was supposed to return profile data. Instead, it handed me an authentication secret in plain text — the account's **active One-Time Password**. Not a hash. Not a masked value. The real, working, email-grade OTP, sitting in a JSON response like it belonged there. 🚨

That single field turned into **two separate security bypasses**, a High severity report, and one very satisfying “Resolved” status — plus some swag. 🎁

Grab a coffee ☕ and let’s dive in.

### ⚡ TL;DR

- GET /api/user returned the account's active OTP in plaintext JSON.
- The same OTP powered password recovery and email verification.
- Result: password change without the current password + email verification without owning the mailbox.
- Reported to Sony on HackerOne (#4190110) → Triaged → Fixed → Resolved → Swag. 🏆

### 🎯 The Target

- **Scope:** redacted.com (Sony program on HackerOne)
- **Endpoint:** GET /api/user
- **Auth:** Bearer token (any logged-in session)
- **Bug class:** Sensitive OTP disclosure to weak password recovery mechanism
- **Severity:** High (8.3) 🔥

The endpoint was a general-purpose profile fetcher. Nothing exotic about it. Every authenticated user can call it. **That** is what made it dangerous.

### 🕵️ Discovery: A Secret Hiding in Profile JSON

I authenticated, grabbed my Bearer token, and asked the API who I was:

GET /api/user HTTP/2

Host: redacted.com

Authorization: Bearer \<AUTHENTICATED\_BEARER\_TOKEN>

Accept: application/json

The server answered with 200 OK — and among the normal profile fields were these:

```
{
  "email": "<REGISTERED_EMAIL>",
  "otp": "<ACTIVE_OTP>",
  "otp_expires_at": "<EXPIRATION_TIMESTAMP>"
}
```
There it was: otp and otp\_expires\_at. The verification code and its expiry, exposed to any authenticated caller. 😳

One question followed immediately: *where else does the app use this exact OTP?*

Answer: **password recovery** and **email verification**. Two workflows, one leaked secret. 🎯

### 💥 Impact 1 — Bypassing Current Password Verification

The application’s “Change Password” screen requires your **current password**. That is a deliberate control: if someone steals a session token, they still cannot silently change your password and lock you out.

But there is another path to change a password — the recovery flow. And the recovery flow trusts the OTP.

Since the OTP was readable from GET /api/user, I never needed the current password. I only needed a valid session. 🔓

### 🧪 The attack, step by step

1. Log in and grab the Bearer token.
2. Call GET /api/user and read the active otp.
3. Open a clean, unauthenticated (incognito) session.
4. Start password recovery for the same email.
5. Pull the freshly generated OTP from the authenticated GET /api/user response — it matches the email code.
6. Enter that OTP in the recovery flow and set a new password.
7. Log in with the new password. It works. No old password required.

*The current-password requirement exists for a reason. Bypassing it means a hijacked session is not a temporary problem — it becomes a* ***permanent account takeover****. 💀*

The full PoC was captured on video: authenticated request, exposed OTP, recovery email with the same code, separate incognito session, successful password reset. End-to-end, no gaps. 🎥

### 📧 Impact 2 — Faking Email Ownership Verification

I found the second impact later, and it was arguably cleaner.

When you register a new account, the app issues you a Bearer token **before your email is verified**. At that moment email\_verified\_at is still null. That unverified token was enough to call GET /api/user and read the active email-verification OTP.

### 🧪 The attack, step by step

1. Register a new account. Keep the issued Bearer token.
2. Confirm email\_verified\_at is null.
3. Call GET /api/user with the unverified token and read otp.
4. Submit it to POST /api/user/verify-email.
5. The server replies:

```
{
  "status": true,
  "status_code": 200,
  "message": "Email successfully verified",
  "total_assigned": 50,
  "total_revoked": 0
}
```
The OTP used was identical to the one delivered to the registered mailbox.

*Email verification is supposed to prove you control the mailbox. Here, the “proof” was handed to the attacker by the API itself. 🤯*

Any feature that trusts “verified email” — trust signals, rewards, downstream permissions — is now standing on a false assumption.

### 🧠 Root Cause

One root cause, two broken controls:

*The active OTP was serialized into the GET /api/user response.*

Treating an authentication secret as ordinary profile data means every caller of that endpoint receives a key. The password-recovery flow and the email-verification flow then independently trust that same key. Fix the leak once, and both bypasses collapse. 🧩

### 🕒 How It Went Down

- **Nov 10, 2026** — Submitted the original report (#4190110) covering the current-password bypass, with video PoC. Passed preliminary review.
- **Nov 11, 2026** — Added the exact request sequence. Filed the email-verification bypass separately (#4192257) with its own video PoC. Requested consolidation, since both share one root cause, and asked for the title to reflect both impacts.
- **Nov 16, 2026** — Triaged by HackerOne, validated, and forwarded to the remediation team. ✅
- **Retest** — Vendor shipped a fix. The retest could not reproduce: GET /api/user now returns **404**. 🛠️
- **Outcome** — Report closed as **Resolved**, severity **High (8.3)**, and Sony rewarded it with **swag**. 🏆🎁

### 🛠️ Remediation

- Remove otp and otp\_expires\_at from GET /api/user.
- Audit the user serializer for any other auth-related fields.
- Never return OTPs from general-purpose API responses — keep them server-side.
- Invalidate previously exposed OTPs and review auth logs.

### 📚 Lessons for Hunters

1. **Read every field in every response.** The boring endpoint is where secrets hide. A profile API leaking otp is not a minor bug — it is a skeleton key. 🗝️
2. **Trace the value, not the field.** Once I saw the OTP, the question was not “is this a leak?” It was “what else trusts this exact code?” That question found the second bypass.
3. **One root cause can carry multiple impacts.** Report the strongest, document the rest, and ask for consolidation rather than splitting duplicates.
4. **A leak is not a finding until you use it.** Reflection is a hint. A working reset flow with a video is a report.
5. **Test your own accounts, stay in scope, stay non-destructive.** Every step here was against my own test account on authorized scope.

### 🎬 Closing

The bug was not flashy. No RCE, no memory corruption, no film-worthy chain. Just one endpoint that forgot an OTP is a secret.

But that single oversight turned a session token into a permanent account takeover and made email verification meaningless. **Sometimes the strongest bugs are the quietest ones** — the ones hiding in the JSON you almost did not read. 🕵️

*Thanks to the Sony security team and HackerOne triage for the clean validation and fast fix. Scope and sensitive values are redacted. 🔐*
