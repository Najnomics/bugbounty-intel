# Finding Hidden APIs & Parameters in Minutes with Burp Suite

- **Source URL:** https://medium.com/@paritoshblogs/finding-hidden-apis-parameters-in-minutes-with-burp-suite-562ed5c92504?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250907104311/https://medium.com/@paritoshblogs/finding-hidden-apis-parameters-in-minutes-with-burp-suite-562ed5c92504
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10435 (id 10435)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 🔍 Finding Hidden APIs & Parameters in Minutes with Burp Suite

## Hidden parameters and undocumented APIs are like gold nuggets for hackers 💰 — if you know where to look.

3 min readAug 5, 2025

Here’s how to **find hidden API endpoints and juicy parameters in minutes** using **Burp Suite** and a few powerful extensions.

Includes real bug bounty examples + ready-to-use workflow. 👇

## 🛠️ Tools You’ll Use

- 🔍 **Param Miner** (Extension)
- 🧠 **JS Link Finder** (Extension)
- 🔎 **Response Search + Regex**
- 🧪 Bonus: Repeater + Logger++

## 🧨 1. Param Miner: Your Hidden Parameter Hunter

## 🔧 What it does:

Param Miner fuzzes known and uncommon parameter names in endpoints, and watches for **differences in responses** — e.g., 403 → 200 or new error messages.

## 💥 Real Bug Use Case:

Found a hidden admin flag:

`?debug=true` → gave stack trace

➡️ Led to full admin access via logic bug

💸 **$1500 bounty**

## 🧪 How to use:

1. Install **Param Miner** from BApp Store
2. Right-click any request in **Burp Proxy**
3. Select:
