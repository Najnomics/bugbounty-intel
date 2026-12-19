# When “Sign in with Google” Signed Me Into Someone Else’s Account

- **Source URL:** https://medium.com/@sabna1961/when-sign-in-with-google-signed-me-into-someone-elses-account-cb29134328f3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251231084320/https://medium.com/@sabna1961/when-sign-in-with-google-signed-me-into-someone-elses-account-cb29134328f3
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12179 (id 12179)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔓 When “Sign in with Google” Signed Me Into Someone Else’s Account

## It started like any normal bug bounty session.

No brute force.

No injections.

No fancy payloads.

Just a simple **“Add email address”** feature inside account settings.

At first glance, everything worked as expected.

But a few clicks later, I realized something terrifying:

*I logged in using someone else’s Google account*

and ended up inside *my own attacker account.*


This is the story of how a **simple OAuth misconfiguration** led to a **full account takeover**.

The application supports:

- Traditional email + password login
- Google OAuth login

Multiple emails linked to a single account (primary + secondary)

At a high level, this seems harmless — but the devil is in the logic.

## 🧪 Step-by-Step Reproduction (PoC)

## ✅ Step 1: Create a normal account

Go to **Sign Up**

Register using:

- Email: `attacker@example.com`
- Password: `StrongPassword123`

Sign in using email and password

Access the account dashboard successfully

Navigate to **Account Settings → Email Management**Add a

**secondary email address**

⚠️ Use the **victim’s Google email**

Example:

- `victim@gmail.com`

❗ **No ownership verification email is sent**

❗ **No confirmation from the added email**

Log out from the attacker account completely

Click **“Sign in with Google”**

Authenticate using **victim’s Google email**:

[victim@gmail.com](mailto:victim@gmail.com)

Instead of:

- Creating a new account

👉 The application logs the user **directly into the attacker’s account**.

**The victim’s Google identity is now mapped to the attacker’s account.**

so the victim account is now controlled by someone else and 

this allows ✅ Full account takeover.

*Let’s Connect*

LinkedIn: [SabNa](https://www.linkedin.com/in/mohamed-saber01/)
