# How I Got a Free Order by Bypassing Login — My First Real-World Bug

- **Source URL:** https://medium.com/@moh2005rr/how-i-got-a-free-order-by-bypassing-login-my-first-real-world-bug-38798b79a9d7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250514015329/https://medium.com/@moh2005rr/how-i-got-a-free-order-by-bypassing-login-my-first-real-world-bug-38798b79a9d7?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9582 (id 9582)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How I Got a Free Order by Bypassing Login — My First Real-World Bug**

🛡️ **My First Bug — A Critical Logic Flaw in an E-Commerce Website**

I’m really excited to share the first vulnerability I discovered in my cybersecurity journey 🧑💻

The bug was found in a live e-commerce website (I won’t mention the name since it hasn’t been patched yet 🔒).

It allowed me to bypass login and place a completely free order just by modifying some client-side data 💥

🧪 **Bug #1 — Login Bypass**

- I registered with fake credentials 🕵️♂️
- Intercepted the login request using Burp Suite 🛠️
- Chose: `Do intercept → response to this request`
- Found in the response: `"error": true` ❌
- Changed it to: `"error": false` ✅

- After forwarding the modified response, I was logged in successfully as a valid user 👤

🛒 **Bug #2 — Full Discount on Order (Logic Flaw)**

- Added a product worth 770 EGP to the cart 🛍️
- Intercepted the order confirmation request the same way
- Found `"discountAmount": 0` 🧾
- Changed it to `"discountAmount": 770` 💸

- Forwarded the request and the order was confirmed with a total price of 0 EGP 😳

✅ **Responsible Disclosure**

I immediately contacted the support team and shared all the details.

They responded professionally and cancelled the order after verifying the issue 🙌

🧠 **What I Learned**

This bug taught me an important lesson 🔍

Relying solely on client-side data can lead to major security issues 🔓

It was a great experience and a big motivation to keep going and learning more in this field 🚀

#CyberSecurity #BugBounty #BurpSuite #LogicFlaw #RedTeam #EthicalHacking #InfoSec #MyFirstBug
