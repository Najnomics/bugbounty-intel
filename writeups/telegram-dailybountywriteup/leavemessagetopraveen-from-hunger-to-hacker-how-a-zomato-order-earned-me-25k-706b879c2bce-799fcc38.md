# From Hunger to Hacker

- **Source URL:** https://medium.com/@leavemessagetopraveen/from-hunger-to-hacker-how-a-zomato-order-earned-me-25k-706b879c2bce?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905090412/https://medium.com/@leavemessagetopraveen/from-hunger-to-hacker-how-a-zomato-order-earned-me-25k-706b879c2bce
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9873 (id 9873)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
How I Got ₹25,000 by Hacking Zomato While Ordering Food 🍕💸

Discovered a WhatsApp Notification Bug – Here’s the Full Story

It was just another lazy evening, and I was casually scrolling Zomato to grab some food. As a regular bug bounty hunter, I always keep an eye out for unusual behavior — and that day, Zomato served me more than just biryani.

🔍 The Glitch

While placing an order, I noticed a weird behavior in the WhatsApp notification system Zomato uses to update users about their orders.

Zomato sends order updates via WhatsApp if users enable it by sending a message with their Order ID. But what if I told you... I could receive someone else’s order updates?

That’s exactly what happened.

🧠 The Vulnerability (IDOR + Business Logic)

The issue I discovered was an Insecure Direct Object Reference (IDOR) vulnerability in the WhatsApp subscription logic. Here’s the crux:

1\. When a user sends their Order ID via WhatsApp, Zomato starts pushing updates for that order.

2\. But there was no proper validation to check if the number sending the message actually owns the order.

3\. As a result, an attacker could start receiving updates for any order ID that hasn’t been marked completed/cancelled.

Boom. Order tracking info, without authentication.

📸 Here’s the Proof

As you can see, the number used was not linked to the order. Yet, I still received real-time updates about its progress, including the delivery partner’s name and ETA.

---

⚙️ Steps to Reproduce

1\. Place an order via Zomato and activate WhatsApp updates using your Order ID.

2\. An attacker finds a valid order ID (e.g., from an older order, brute force, or guesswork).

3\. The attacker sends a WhatsApp message like “Send me updates for Order ID X.”

4\. Zomato starts pushing updates to the attacker's number, even though it's unrelated.

---

🛡️ Impact

No user PII was exposed (like names, addresses, or payment details).

But attackers could spy on active delivery orders — a privacy concern and reputational risk.

🛠️ The Fix

Zomato was quick to acknowledge the bug after repro steps and additional proof. They patched the issue by tightening validation checks.

---

💰 The Reward

The final reward? $300 (\~₹25,000).

Here's the report on HackerOne for full technical details.

Zomato awarded me in two parts:

$150 for initial triage

$150 after confirming the fix.

And of course, a happy gif to top it off:

---

🚀 Takeaways for Bug Hunters

Always test notification systems — they’re often overlooked.

IDORs are simple yet powerful.

Even while ordering food, curiosity can pay off (literally).

---

✍️ Thanks for reading! I’m schutzx0r — a cybersecurity researcher and bug bounty hunter. Follow me for more real-world vulnerabilities and stories from the trenches.

🔗 HackerOne Report [https://hackerone.com/reports/1523584](https://hackerone.com/reports/1523584)
