# How I Chained 2FA Bypasses in a Crypto P2P System to Steal User USDT

- **Source URL:** https://0xbartita.medium.com/how-i-chained-2fa-bypasses-in-a-crypto-p2p-system-to-steal-user-usdt-ef214879c173?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250729164130/https://0xbartita.medium.com/how-i-chained-2fa-bypasses-in-a-crypto-p2p-system-to-steal-user-usdt-ef214879c173
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10311 (id 10311)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Chained 2FA Bypasses in a Crypto P2P System to Steal User USDT

5 days ago

--

Hello bug hunters,

While hunting on a popular cryptocurrency exchange platform with over **2 million users**, I discovered **2FA bypass** that could let an attacker steal user funds — without ever passing two-factor authentication.

**This bug affected two critical endpoints:**

- **Adding a P2P payment method**
- **Creating a sell order**

**Surprisingly**, the 2FA code was only validated on the **client-side** — And it was never actually sent to the server with the request.

**1- Adding Payment Method Request:**

**2- Creating a Sell Order Request with my previous added payment method:**

Reported it and resolved

Linkedin: [https://www.linkedin.com/in/0xbartita/](https://www.linkedin.com/in/0xbartita/)
