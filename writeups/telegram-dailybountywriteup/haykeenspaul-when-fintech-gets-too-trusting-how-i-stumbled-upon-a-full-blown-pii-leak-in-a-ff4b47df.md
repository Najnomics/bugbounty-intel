# When Fintech Gets Too Trusting

- **Source URL:** https://medium.com/@haykeenspaul/when-fintech-gets-too-trusting-how-i-stumbled-upon-a-full-blown-pii-leak-in-a-nigerian-banking-api-73d6dbb493a5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905081818/https://medium.com/@haykeenspaul/when-fintech-gets-too-trusting-how-i-stumbled-upon-a-full-blown-pii-leak-in-a-nigerian-banking-api-73d6dbb493a5
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9996 (id 9996)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **When Fintech Gets Too Trusting: How I Stumbled Upon a Full-Blown PII Leak in a Nigerian Banking API**

A personal exploration into race conditions, weak authorization controls, and the real cost of ignoring pentesters.


## About Me

I’m Paul Akinyomi, a passionate offensive security researcher and co-founder of **Haytech Academy and Services (HAYTECH OPS)** — where we empower innovation through security and technology education. I specialize in web and mobile application penetration testing and responsible disclosure.

In my spare time, I actively contribute to securing the internet by participating in bug bounty programs on **Intigriti**, **Bugcrowd**, and **HackerOne**, where I responsibly hunt for vulnerabilities across diverse platforms. My approach combines creativity with real-world attacker thinking because, in cybersecurity, defenders must always think like adversaries.

## Introduction

In the world of digital finance, trust is the currency. But what happens when that trust is built on fragile foundations?

As a bug hunter and pentester, I often poke around applications under safe harbor and responsible disclosure. While working on a self-hosted security research engagement with a Nigerian fintech startup (anonymized here as **Fintech-A**), I made a discovery that left me shocked — not just by the vulnerability itself, but by the silence that followed.

This report details a critical chain of vulnerabilities that led to:

— Mass PII exposure (email, phone, account metadata)

— Real-time account balance access of any customer

— Potential full account takeover

— No rate limits, no authorization checks

— A race condition that doubled the successful transfers check

All this, left unresolved over a month after the responsible disclosure to the Organization. With that being said, let’s dive right into the findings and my approach.

## It Started With Curiosity

My research goal was to assess **TOCTOU** (Time-of-Check to Time-of-Use) vulnerabilities. I created two test accounts on Fintech-A’s platform and initiated transfer operations between them.

That’s when something odd happened.

Sending parallel wallet-to-wallet transfers caused two simultaneous success responses, even though only one transaction was charged. Classic race condition. No overdraft occurred, but the app acted as if both transfers went through.

I logged that for deeper inspection later… but something else caught my eye:

The two test accounts I created had very similar account numbers:

— AAAAAA1071

— AAAAAA1075

These caught my attention and raised my curiosity, then I tried to play around, and I stumbled on some endpoints

## Discovery 1: The \`search\` API Leak

Curious about the pattern in account numbers, I tested the following endpoint request, which was designed to fetch the beneficiary with account number details:

*GET /api/fintech-A/api/v1/app/accounts/search?search=*AAAAAA1071

It returned a detailed JSON response like:

{

“name”: “Jane Doe”,

“email”: “[janedoe@example.com](mailto:janedoe@example.com)”,

“phone”: “+234XXXXXXXXXX”,

“wallet”: {

“virtualAccountNumber”: “AAAAAA1071”,

“tierLevel”: “tier\_3”,

“walletType”: “USER”,

“floatAccountId”: “f8f9eaaa-4cc0–4aaa-baaa-aaaaaaaaaaaa”

}

}

This alone is serious, but what happens when we increment the last few digits?

And just like that, the API gave out endless customer records, complete with names, emails, phone numbers, wallet types, and account tiers.

There were no rate limits, no authentication scoping, no visibility restrictions, just open doors.

## Discovery 2: Real-Time Account Balance Harvesting

Once I had access to multiple floatAccountId values, I tried another endpoint:

*GET /api/fintech-A/api/v1/app/accounts/balance?floatAccountId=*\<UUID>


To my surprise, any valid floatAccountId returned the real-time account balance for the corresponding user.

With this, an attacker could build a hit list of high-value accounts in minutes. Combine this with the PII data from earlier, and you’ve got a hacker’s dream (profiled victims with precise account targeting).

## Potential Account Takeover

I didn’t escalate beyond my own test accounts, but further recon revealed:

— OTPs for password reset were brute-forceable (no rate limit)

— The OTPs lasted \~15 minutes, giving attackers a comfortable window

— Once an account is taken over, PIN reset is possible via account access, you can also go the old terminal way using the PUT endpoint for password reset

Effectively: A determined attacker could gain full control over any account with only a few variables and enough scripting power.

## Impact Summary

| Vector | Risk |

| — — — — | — — — |

| PII Enumeration | Severe |

| Account Balance Access | Critical |

| Race Condition in Transfers | Exploitable |

| No Rate Limits | Abusable |

| OTP Brute Force | Takeover Potential |

## What Happened After Reporting?

I disclosed these findings to Fintech-A in good faith via their official contact channel, providing a high-level summary and a polite request for a secure communication path to send full details.

That was over a month ago. I followed up. Still, no response.

This isn’t just disappointing, it’s dangerous.

## Why Pentesting Is Critical for Fintechs

Developers build features. Attackers break assumptions.

Only a trained security researcher or pentester can think like a malicious actor and uncover these overlooked gaps:

— Automated behavior (parallel, scripted, brute-force)

— Identifier abuse (UUIDs, float IDs, account numbers)

— Response analysis (overly verbose API replies)

— Logic gaps across chained endpoints

If you’re a fintech CTO reading this: please take security seriously. Implement a VDP, reward researchers, and hire pentesters regularly.

## **Final Notes**

\- This writeup was created with all PoC testing done solely on my own accounts.

- No real customer data was stored or abused.

- The company remains unnamed here as Fintech-A to avoid reputational damage.

I’m ready to update this post if/when the company responds or changes are confirmed.

## Conclusion

APIs are the veins of modern fintech — but when those veins bleed sensitive data, you don’t wait for internal triage. You act fast.

This bug could’ve allowed mass privacy violations, fraud, and trust erosion, all via simple enumeration and weak scoping.

The internet is watching. Secure your endpoints. Respect your users. And please, always respond to your hackers(Pentesters).

## Thanks for Reading

Thank you for taking the time to read this report. I hope it provided valuable insight into how real-world security flaws can arise from overlooked implementation details. If you found it useful, feel free to share or leave a comment — I’d love to hear your thoughts.

Stay safe and stay curious.

Paul Haykeens

Pentester | Co-founder, Haytech OPs

Bug bounty hunter on Intigriti, Bugcrowd & HackerOne

Available for pentesting engagements.
