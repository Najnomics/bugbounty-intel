# A Critical Bug Let Me Become an Admin on an External Bug Bounty Program

- **Source URL:** https://ln0rag.medium.com/a-critical-bug-let-me-become-an-admin-on-an-external-bug-bounty-program-e76733ca07eb?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250927043540/https://ln0rag.medium.com/a-critical-bug-let-me-become-an-admin-on-an-external-bug-bounty-program-e76733ca07eb
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10942 (id 10942)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# A Critical Bug Let Me Become an Admin on an External Bug Bounty Program

## Introduction

Hey everyone! I’m Abdelzaher from Egypt, a bug bounty hunter with the handle @ln0rag. I’m passionate about finding security vulnerabilities and helping make the internet safer. Today I want to share an interesting finding from an external bug bounty program that turned out to be quite critical.

## The Target

The vulnerability was discovered on ([domain.com](https://domain.com/)) lets refer to it as that (the actual domain is anonymized as per the program’s policy), which is part of an external bug bounty program I was participating in. What started as a simple profile picture upload test turned into finding a way to become an administrator, bypass security features, and even inject malicious code all through one broken endpoint.

## What I Found (In Simple Terms)

The website had a feature where users could update their profile information. However, it didn’t properly check if users were allowed to change certain sensitive fields. This allowed me to modify my account from a normal user to an administrator instantly!

## Let Me Walk You Through the Discovery

## Getting Started

First, I created a regular user account on [domain.com](https://domain.com/):

After logging in, I saw my normal user dashboard with basic privileges:

The Profile Picture Upload Feature

I noticed a “Change Avatar” feature and decided to test it. The process seemed secure at first glance — it used a two-step approach where the server would generate a special temporary link for uploading images.

Here’s how it normally worked:

1. The app would ask the server for a secure upload link
2. The server would provide a temporary Amazon S3 link
3. The image would upload directly to Amazon
4. The app would tell the server “use this new profile picture”

## The “Aha!” Moment

The critical finding came when I looked at the final step — where the app tells the server which profile picture to use. I wondered: *“What if I don’t use the Amazon link? What if I put something else here?”*

So I tried sending this in the request body :

```
{
  "avatar": "data:text/html,<script>alert(1)</script>"
}
```
To my surprise, the server accepted it!

and also returned a lot of information back like:

But then I thought: *“If it doesn’t validate the profile picture URL, what else can I change?”*

## The Big Exploitation

I decided to test modifying other fields in the same request. I tried to change my user rank, points, and even my user role:

```
{
  "rankPoints": 20000,
  "rank": "Diamond",
  "roles": "ADMIN",
  "avatar": "data:text/html,<script>alert(1)</script>",
  "twoFactorAuth": true
}
```
And it worked! The server responded with a 200 OK and confirmed all my changes:

After refreshing the page, I could see the changes took effect immediately:

My account now showed “Diamond member” status, 15,000 points (which make user take much higher discounts without him buying things before

) , and most importantly — the XSS payload executed showing an alert box:

**Note: This vulnerability opened up numerous additional attack vectors, including potential RCE through file upload manipulation and other severe exploits that warranted further investigation!**


## Why This Was Dangerous

This vulnerability was particularly serious because:

1. Anyone could become an admin — No special skills required, just one API call
2. Security features could be bypassed — Users could enable/disable 2FA and email verification
3. Malicious code could be injected — The XSS vulnerability could steal other users’ data
4. Complete account takeover — Attackers could modify every aspect of their accounts

## How This Could Have Been Prevented

The fix is actually straightforward:

the server should validate what users are allowed to change. Here’s what needed to be done:

1. Check user permissions Normal users shouldn’t be able to change their role to “ADMIN”
2. Validate input properly Profile pictures should only be valid image URLs, not random code
3. Use allow lists Only allow changes to specific fields that users are supposed to modify

## Key Takeaways

This was a great reminder that sometimes the simplest vulnerabilities can have the biggest impact. The website had complex security measures in place, but missed basic authorization checks on a common feature.

For developers: Always validate what users are allowed to modify on the server side.

For security researchers: Don’t overlook basic parameter manipulation — sometimes the most obvious tests yield the biggest results!

Thanks for reading! If you want to connect, you can find me as @ln0rag on various bug bounty platforms and telegram.

**Happy hunting! 🐛**
