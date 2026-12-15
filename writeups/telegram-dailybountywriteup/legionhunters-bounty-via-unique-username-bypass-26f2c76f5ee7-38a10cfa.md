# $$$ bounty via unique username bypass

- **Source URL:** https://medium.com/legionhunters/bounty-via-unique-username-bypass-26f2c76f5ee7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250514141255/https://medium.com/legionhunters/bounty-via-unique-username-bypass-26f2c76f5ee7?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9630 (id 9630)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# $$$ bounty via unique username bypass

Hello Hackers!

Today in this write-up, I’m going to share an amazing and super easy bug that was quick to find — and in the end, I was awarded a $$$ bounty for my efforts! I’ve also attached a proof-of-concept (PoC) video at the end. Let’s get started.

After receiving my first bounty from Samsung, I jumped back into hunting, exploring broader areas of Samsung’s infrastructure. While analyzing various in-scope websites and understanding their functionalities, I discovered two identical bugs — each on a different subdomain — and was awarded for both of them. 🤑

# 🎯 Target 1: `us.community.samsung.com`

This subdomain was vulnerable to a **Business Logic Error**.

While testing various features, I focused on the most common one — **usernames**. According to their rules, *“No two users can have the same username under any circumstances.”*

While testing for bypasses, I stumbled upon an unexpected one using the **space character**. Here’s what happened:

- When I tried to register with the username `admin`, I got the expected error: *“This username is already taken.”*
- But when I added a space at the end — like `admin` — it was accepted! 😲🥳
- Even adding a space **before** or on **both sides** — like `admin`, `admin`, or `admin` — worked flawlessly!

I immediately reported this issue. To demonstrate the impact, I used this trick to change my username to **Moderator** — which is the name of the admin on this subdomain.

I could now impersonate an admin-like account, send malicious links via direct messages, or engage with users pretending to be a legitimate authority figure.

Here’s a comparison:

**This is a fake moderator 👇**

**This is real moderator 👇**

I know it’s not *exactly* the same, but with the same profile picture, likes, and comments, it could easily pass as a real one. Not a big deal to replicate!

The Samsung team responded, resolved the issue, and confirmed that the bug no longer exists. They categorized it as **Low Severity** and rewarded me according to their policy.

**Video POC 👇**

**📅 Timeline (Target 1)**

**10/01/25 — Reported**

**25/02/25 — Confirmed severity as LOW**

**25/02/25 — I, Argue about severity**

**27/02/25 — They stay with their decision 🙁**

**07/04/25 — Started their payment process with bugcrowd and told me final amount of award $$$ 🤑**

**06/05/25 — Received the bounty from bugcrowd 🤗**


# 🎯 Target 2: `eu.community.samsung.com`

This was the same bug as Target 1, just on a different subdomain.

Since it was identical, I won’t go into as much detail. The Samsung team quickly fixed it and rewarded me again.

**Video POC 👇**

**📅 Timeline (Target 2)**

**10/03/25 — Reported**

**28/03/25 — Confirmed bug and marked severity LOW 😢**

**07/04/25 — Started their payment process with bugcrowd and told me final amount of award $$$ 🥳**

**06/05/25 — Received the bounty from bugcrowd 🤗**


Thank you for reading this write-up! 🙌

I hope you learned something new. Stay motivated 🔥 — your turn is next! 🤝

See you in the next amazing one. Bye! 👋
