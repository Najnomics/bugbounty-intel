# Cloudflare Bug Bounty

- **Source URL:** https://medium.com/@iambuvanesh/cloudflare-bug-bounty-first-old-password-does-not-expire-after-password-change-b767a050d231?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905163322/https://medium.com/@iambuvanesh/cloudflare-bug-bounty-first-old-password-does-not-expire-after-password-change-b767a050d231
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9690 (id 9690)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔐 Cloudflare Bug Bounty: First Old Password Does Not Expire After Password Change

**Hi Security World!**

Today, I’m sharing an interesting bug I discovered in Cloudflare’s dashboard involving password management — a critical part of any secure platform.

## 🐛 The Bug

The issue? **The original password remains valid even after multiple password changes.**

This violates secure password change best practices and introduces the risk of unauthorized access.

## ✅ Steps to Reproduce

1. **Go to**: [https://dash.cloudflare.com/login](https://dash.cloudflare.com/login)
2. **Login** with the *original* password
3. **Navigate** to: `My Profile > Authentication`
4. Click **“Change Password”**
5. Enter:

- **Old password**: `123qweQ!`
- **New password**: `123qweQ!123`

6\. Password is successfully changed (you’ll see “Your password has been changed”)

7\. Now, **change the password again**, but do this:

This time you notice for `123qweQ!123` this is password for this time old password But i Used First Old one password.

- **Old password**: `123qweQ!` *(Yes, the original one again!)*
- **New password**: `123qweQ!123qwe`

The application again allows this and says “Password has been changed”

✅ **Result**: You are able to use the **first original password** even after changing it — **it never expires!**

Then Report the Bug on Cloudflare security Team Triaged My Report.

## 💣 Security Impact

This issue falls under [CWE-620: Unverified Password Change](https://cwe.mitre.org/data/definitions/620.html).

*“When setting a new password for a user, the product does not require proper verification of the current password or uses outdated tokens.”*


### Real-world Risks:

- **Persistent access** for an attacker who once knew the password
- Could allow **account takeover** if the attacker stays undetected
- Defeats the purpose of rotating credentials

## 📹 Proof of Concept (PoC)

👉 **PoC Video**: [https://www.youtube.com/watch?v=5GK5qUTC3Ss](https://www.youtube.com/watch?v=5GK5qUTC3Ss)

## 🔗 Reference

## 🧠 Root Cause (Assumption)

The system likely **does not expire old authentication tokens or invalidate prior credentials**, leading to **multiple passwords** being active simultaneously.

## 📸 Bonus Meme

*When you change the password, but the old one still works like a VIP.*

## 🙌 Final Thoughts

Password change functionality should always:

- Expire the previous password **immediately**
- Require the **current password** to verify identity
- Invalidate all active sessions or tokens if needed

Thanks to Cloudflare’s security team for reviewing and hopefully addressing this! 🙏

Happy hacking and stay secure! 🔒💻

**TIMELINE**

**Reported** on → 28/06/2023

**Traiged** on → 30/06/2023

**Resolved** on → 07/07/2023

I hope you will like this writeup soon and will see it in the next writeup.

Thanks for taking the time to read my write-up.

Do Follow [iambuvanesh](/@iambuvanesh) for more Interesting write-ups!
