# Bypass IP Whitelisting by Abusing Trusted Flows

- **Source URL:** https://medium.com/@kabi_777/bbp-how-i-bypass-ip-whitelisting-by-abusing-trusted-flows-069f1aa415c0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905084956/https://medium.com/@kabi_777/bbp-how-i-bypass-ip-whitelisting-by-abusing-trusted-flows-069f1aa415c0?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9922 (id 9922)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔴Bypass IP Whitelisting by Abusing Trusted Flows

Hey Researchers 👋,

I’m kabi\_777 from Sudan 🇸🇩 bringing you a spicy little write-up 🔥 on how I managed to bypass an IP restriction feature using nothing but pure logic, creativity, and a bit of Burp magic 🪄.

**Let’s go!**

### **🎯 Target Scenario:**

The target application had an IP-based access restriction system for its members. Once enforced, only specific IPs could interact with the platform — including login and any other action.

That sounded fun 😈. So I dove right in!

### **Step-by-Step Mindset:**

As usual, I started by analyzing the app's logic — how it works, what kind of authentication flows it uses, how the APIs respond, etc.

Once the IP restriction was enabled for a member and a specific IP was allowed, I tried logging in from a different IP — and, as expected, it failed 🚫.

### 🤔 The Big Question

When most people hear "login," they think of only two options:

1️⃣ Normal login

2️⃣ OAuth login


But here’s the thing: We’re not just trying to log in — we’re trying to bypass IP restrictions, and the real challenge is how to get a valid session from a non-whitelisted IP 🧠

So I asked myself:

"As a regular member, what are all the ways I could end up with a valid session?"


Turns out, there are multiple flows that can lead to a session being generated, and each one interacts with a different endpoint.

So the critical follow-up question became:

"Do all these endpoints enforce the IP restriction equally? Or do some of them skip it entirely when creating sessions?"


That’s where the hunt began 💥

---

### 🧠 Mindset & Recon:

I mapped out every possible flow that could generate a session:

🔑 Normal login

🔗 OAuth login

🔁 Password reset

✉️ Email change

🔓 2FA disable

📨 Invite acceptance

Each flow touches a different part of the backend. So, if even one of these skips the IP check, that’s an opening for bypass 🚪

**⚙️ Attempt 1: Classic Login**

Expectedly boring 😴

❌ IP restriction was enforced.

❌ No session was created.

🌀 **Attempt 2: OAuth Flow**

Now this one got interesting 👀

❌ Frontend showed an error due to invalid IP.

✅ BUT... Burp showed the backend created a valid session anyway 🧨

Despite the frontend blocking the login, the response included a Set-Cookie header with a valid session

👉 That’s all I needed. With the session cookie:

curl -b "session=xyz" https://target.app/api/endpoint

💥 Full access from outside the trusted IP range!

🧪 **Attempt 3: Password Reset**

Nothing juicy here 😕

The user had to log in after resetting password.

IP restriction still applied.

❌ No bypass possible.

✉️ **Attempt 4: Invite Link Login**

🔥 This was GOLD.

I invited a new member while IP restriction was active.

The invitee clicked the link from a non-whitelisted IP.

❌ Frontend blocked it.

✅ Backend generated a valid session anyway 💣

Meaning: Anyone could abuse the invite mechanism to get valid sessions outside the org’s IP range!

📬 **Attempt 5: Email Change** Confirmation

Yet another bypass vector 🤯

Member requests email change.

Clicks confirmation link from a foreign IP.

❌ Frontend blocks.

✅ Backend sets session like nothing happened.

Again, session hijack achieved 💥

---

🚨 Impact

This vulnerability breaks the core idea of IP-based access restriction:

✅ Session generation bypasses IP checks

✅ Multiple flows (OAuth, Invite, Email Change) lead to valid sessions

❌ No consistent server-side IP enforcement

Attackers or rogue members can gain valid sessions from anywhere, completely defeating IP restrictions.

👊 Final Thoughts

Always validate security controls on the backend. Never trust frontend restrictions alone.

Thanks for reading!

With respect,

kabi\_777 🐾

“Keep hunting, stay sharp!” ⚔️
