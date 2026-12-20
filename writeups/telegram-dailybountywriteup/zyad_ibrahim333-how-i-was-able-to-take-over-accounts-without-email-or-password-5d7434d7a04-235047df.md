# How I Was Able to Take Over Accounts Without Email or Password

- **Source URL:** https://medium.com/@zyad_ibrahim333/how-i-was-able-to-take-over-accounts-without-email-or-password-5d7434d7a049?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250825045115/https://medium.com/@zyad_ibrahim333/how-i-was-able-to-take-over-accounts-without-email-or-password-5d7434d7a049
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10633 (id 10633)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Was Able to Take Over Accounts Without Email or Password

Today, I want to share a story about how I discovered a **session management flaw** in a well-known global platform that helps users build their own online stores and provides various tools to manage them. For privacy reasons, let’s call it **target.com**.

## Step 1: Creating My Store

I started by registering as a store owner and creating my own store. Then, I added multiple employees (additional accounts under my control).

This is where things got interesting. 🔥

## Step 2: The Discovery

While testing, I realized that from one of the employee accounts (**B**), I could actually take over the owner’s account (**A**) — as well as any other employee account **(C)**.

This was possible because of an **Account Takeover (ATO)** vulnerability caused by **Broken Authentication / Session Hijacking**.

## Step 3: Exploitation

Here’s exactly what I did:

1- Logged in with the owner’s account (**A**) and intercepted a request using **Burp Suite**.

2- Extracted the **Session ID** from the request.

3- Logged in with an employee account (**B**) on a different browser or in incognito mode.

4- Intercepted a request and replaced the session ID with the one obtained in Step 2.

5- Sent the request again — and suddenly, I was inside the **owner’s account** without needing an email or password.

## Why Did This Work?

This vulnerability was possible due to several missing security controls:

1- **No session regeneration** after login.

2- **No expiration mechanism** for inactive sessions.

3- **No binding of the session ID** to the user-agent (browser) or IP address.

## Impact

The impact is critical:

1- Full **account takeover** of the admin.

2- Ability to **modify or delete settings/accounts**.

3- Ability to **perform transactions** as the admin.

In short: with just one session ID, the entire account security collapses.
