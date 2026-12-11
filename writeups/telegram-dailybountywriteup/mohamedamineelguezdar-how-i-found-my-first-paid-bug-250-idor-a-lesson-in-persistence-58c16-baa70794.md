# How I Found My First Paid Bug ($250 IDOR)

- **Source URL:** https://medium.com/@mohamedamineelguezdar/how-i-found-my-first-paid-bug-250-idor-a-lesson-in-persistence-58c16e0761c6
- **Fetched from:** https://medium.com/feed/@mohamedamineelguezdar
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15044 (id 15044)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Introduction

In bug bounty hunting, it is easy to assume a target is completely secure when its core features appear well-protected. In this writeup, I share the story of how I found my first paid vulnerability by refusing to give up early and testing the entire user flow all the way through checkout.

### Recon & Analysis

I started testing an e-commerce web application that we will refer to as **Palestine.com**. While browsing the platform and inspecting traffic in **Burp Suite**, I noticed the backend relied heavily on sequential numeric IDs to identify users and various operations.

This immediately raised a red flag for potential **IDOR (Insecure Direct Object Reference)** vulnerabilities.

### Initial Testing & Hitting a Wall

To streamline my IDOR testing, I configured the **Autorize** extension in Burp Suite:

1. I created two separate test accounts (Account A and Account B).
2. I loaded Account B’s session Cookie into Autorize.
3. I navigated through the site using Account A to see if Account B could access or modify Account A’s data.

**The initial result:** Contrary to my expectations, every single request came back as **Enforced**. The server was properly validating ownership and authorization for all standard endpoints. At this point, it would have been easy to drop the target and move on, but I decided to see the entire user journey through to the end.

### The Turning Point: Reaching Checkout

I continued through the shopping flow until I reached the **Checkout** page. There, I spotted an optional input field allowing buyers to specify a custom **Purchase Order Number**.

I entered a test value, saved it, and intercepted the request in Burp Suite. Looking at the payload, I saw that the application assigned and updated this number using the user’s **order\_id**.

### Exploitation & Verification

As soon as this request passed through **Autorize**, it lit up in red: **Bypassed!**

To rule out a false positive, I manually reproduced the issue using **Burp Repeater**:

- I took the request from Account A and swapped its order\_id with the order\_id of a pending order belonging to Account B.
- I was able to **set, modify, and delete** the Purchase Order Number on Account B's order without any authorization checks.

### What Made It Even Better:

The application’s business logic increased the practicality of this bug. A user’s order\_id remains static throughout their entire shopping session until they actually complete a purchase (only then is a new order\_id generated for future orders). This gave an attacker a wide window of opportunity to tamper with any user's pending order details before checkout was finalized.

### Reporting & Reward

I documented the vulnerability with clear steps to reproduce and an explanation of its impact on order integrity, then submitted the report to the program’s security team:

- **Severity:** P4 (Low)
- **Bounty:** $250

“The biggest takeaway here: Don’t let a wall of fortified endpoints force you to quit early. Dozens of secured requests don’t make a system invincible — there is always a chance that one overlooked endpoint is sitting deep in the flow, waiting for you to test it.”

«هذا من فضل ربي»
