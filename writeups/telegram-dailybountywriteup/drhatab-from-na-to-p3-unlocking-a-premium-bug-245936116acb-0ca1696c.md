# From NA to P3

- **Source URL:** https://medium.com/@drhatab/from-na-to-p3-unlocking-a-premium-bug-245936116acb?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905105233/https://medium.com/@drhatab/from-na-to-p3-unlocking-a-premium-bug-245936116acb
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9844 (id 9844)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From NA to P3: Unlocking a Premium Feature

**Hello folks!**

I recently came across an interesting bug while hunting on a private program on Bugcrowd. It’s a straightforward P3 issue showing how a regular user can export their reports to their email — a feature meant only for premium users. Here’s the story of how I found it and what I learned along the way!

### **What I Found**

I started by exploring the website as a regular user, checking out its features. I requested a premium account from the program, and they kindly provided one. With both accounts ready, I decided to test for Broken Access Control (BAC) issues.

I noticed that the /reports/export endpoint was locked for non-premium users, preventing them from exporting reports. privilege escalation time.

I intercepted a request from the premium user’s export action and replaced it with the non-premium user’s cookie. Surprisingly, the system still sent an export email to the low-privilege user!

This meant someone without a paid subscription could access a premium feature.

### **Steps To Reproduce:**

1. I created two accounts — one premium and one regular.
2. On the premium account, I went to /reports/export endpoint and used captured the request ( POST to /api/services/data-exports ).
3. I sent that request to a repeater, swapped in the regular user’s cookie, and resent it.
4. And found that the regular user got an email with the exported report.

### So what is the impact?

This bug allows non-premium users to access a feature they shouldn’t, which could hurt the program’s revenue. It’s a simple way to bypass their paywall and get premium benefits for free.

### What Happened Next

I submitted it as a “Broken Access Control” issue with a P3 priority. The team first marked it as “**Not Applicable**,” saying it didn’t show enough impact. I pushed back, explaining the revenue risk, and they reopened it. But then, they labeled it a duplicate of an older “Business Logic Error” report from 2022. No reward this time ($0), but it was a good learning experience!

I know it is a simple bug, but I wanted to document one of my findings to share knowledge with the community.

Thanks for reading! Happy hunting!
