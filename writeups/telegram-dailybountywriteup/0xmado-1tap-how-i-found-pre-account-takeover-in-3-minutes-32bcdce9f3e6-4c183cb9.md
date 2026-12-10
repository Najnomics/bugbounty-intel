# How i Found Pre Account Takeover in 3 Minutes

- **Source URL:** https://medium.com/@0xMado-1Tap/how-i-found-pre-account-takeover-in-3-minutes-32bcdce9f3e6?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@0xMado-1Tap
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 10103)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
الحمد لله والصلاة والسلام على رسول الله وعلى آله وصحبه أما بعد

Hello Hackers

#### **I’m Mohamed** also known as Mado**, a dedicated security researcher and bug hunter**

NOTE: **The target is an external application with a disclosure program, but since I haven’t received official permission yet, I’m using target.com as a placeholder in this write-up.**

### What Is Pre-Account Takeover?

Most hacks happen **after** you create an account.

This one happens **before**.

**Pre-Account Takeover (Pre-ATO)** is when an attacker hijacks your future account — claiming it before you do — and then lurks in wait for your real identity to show up. It’s the cybersecurity equivalent of stealing your mail before your name is even on the mailbox.

### How Attackers Pull It Off

Here’s how bad actors get in the front door before you even knock:

### 1. The Credential Time Bomb

Attackers take your leaked email from past breaches, create a fake account on a service you haven’t used yet, and sit tight until you eventually join.

Surprise: the account’s already theirs

### 2. OAuth Hijinks

You log in with Google or Facebook. But an attacker already created a local account with your email. The system gets confused. Now *they* control your access — not you

### 3. No Email Verification? No Problem

Some apps let users sign up and log in without ever verifying their email address

That’s an open invite for a Pre-ATO attack. The attacker registers with your address and you’ll be locked out of your own future account

### Red Flags: Spotting Pre-ATO in the Wild

It’s stealthy, but there *are* signs if you know where to look:

- Users complain: “It says my email already exists?”
- You see new accounts from known breached emails.
- Strange login activity minutes after sign-up.
- OAuth login fails or redirects users to new/empty profiles

### Steps To Reproduce:

1. I am Go to target.com/register and manually sign up using the victim's email (e.g., victim@gmail.com)

The application does **not** require email verification after manual registration!!!!!!! ≤= **This Is Bug But Low Impact**

**If the target doesn’t require email verification, why not try creating an account like admin@target.com or even ADMIN@target.com? I've already tested this to check for potential privilege escalation based on email patterns.**

But I cant create an email that was created before

I am tried I Don\`t getting Any **Privilege escalation** And i Moved on

#### **“If you’re testing an app, why not try playing around with the OAuth flow? You might end up finding something interesting like a Pre-Account Takeover, an Open Redirect, or even an SSRF”**

**in my Scenario, i Trying Pre Account Takeover**

Then Log out The Account, Now i am go to , from another browser , go to target.com/login and click "Sign in with Google" using the **same email** (victim@gmail.com)

BOOM! The target redirected me to the same account that I had manually created earlier

Now, the attacker can also log back in using the email and password they initially set, achieving a pre account takeover

*“Wait What if the victim verifies the email address? Will the attacker be kicked out or restricted in any way?”*

So I **logged into the same account using OAuth**, went to the **Settings**, and **verified the email** via the verification link sent to the inbox.

The email was marked as **verified**, and everything looked normal

I then logged out from OAuth

Next, I went back to the attacker session and refreshed the page the account was still accessible, no logout, no restriction.

No problem, I decided to try one more thing: I logged out completely and tried logging in again using the Credentials

**BOOM! The attacker could still access the account — the application didn’t require any email verification or additional authentication**

### Result**:**

\*Both users are in the same account

\*The attacker still knows the password

\*The attacker can change the password anytime

BTW The Bug is Duplicate الحمدلله

**Sometimes there are bugs that are not worth the complexity, and sometimes there are easy bugs**

Thank You…..
