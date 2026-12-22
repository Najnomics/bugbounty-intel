# Critical Security Flaw Discovered in LSG IPL Team’s Website

- **Source URL:** https://medium.com/@deepak7903800/critical-security-flaw-discovered-in-lsg-ipl-teams-website-wallet-manipulation-vulnerability-21c485c6e36f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250410042928/https://medium.com/@deepak7903800/critical-security-flaw-discovered-in-lsg-ipl-teams-website-wallet-manipulation-vulnerability-21c485c6e36f
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9313 (id 9313)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Critical Security Flaw Discovered in LSG IPL Team’s Website: Wallet Manipulation Vulnerability

## What is LSG IPL Team?

Lucknow Super Giants, aka LSG, is a professional franchise cricket team based in Lucknow, Uttar Pradesh India that competes in the Indian Premier League(Cricket). *(Source: Wiki)*

Today, I’m thrilled to share a significant discovery. While exploring the official website of the *Lucknow Super Giants (LSG)* IPL team, I uncovered a **critical vulnerability** that allowed me to **manipulate wallet balances -** a flaw that could have been abused by malicious actors to illegitimately increase their coin balances and claim exclusive rewards or merchandise.

# 🧠 The Vulnerability: Wallet Coin Manipulation

On the LSG platform, users are rewarded with wallet coins which they can redeem for team merchandise and special rewards. However, I discovered a logical flaw that enabled me to increase the wallet coin balance through **client-side manipulation and HTTP request tampering**.

🚨 During testing, I was able to increase my wallet balance from **₹2,200 to ₹17,200** in under a minute without any actual transaction.


## 🔍 Step-by-Step Exploitation Process

## 🧪 Step 1: Selecting the Target

I randomly chose the LSG website for testing and noticed that it features a wallet system. As a new user, my starting balance was ₹2,200. Curious about how wallet operations worked, I decided to experiment further.

I attempted to purchase an LSG team dress, but the **“Buy” button was disabled** due to insufficient wallet funds. So, I inspected the frontend code using browser developer tools and **manually enabled** the disabled “Buy” button to trigger a request.

## 📡 Step 2: Capturing the HTTP Request

Next, I used an intercepting proxy (like Burp Suite) to capture and analyze the HTTP request triggered by the purchase action.
