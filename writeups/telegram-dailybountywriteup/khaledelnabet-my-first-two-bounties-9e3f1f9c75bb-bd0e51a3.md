# My First Two Bounties

- **Source URL:** https://medium.com/@khaledelnabet/my-first-two-bounties-9e3f1f9c75bb?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142041/https://medium.com/@khaledelnabet/my-first-two-bounties-9e3f1f9c75bb
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11774 (id 11774)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My First Two Bounties🔥

الحمدُ للهِ ربِّ العَالَمِينَ. اللَّهُمَّ لَكَ الحَمْدُ كَمَا يَنْبَغِي لِجَلَالِ وَجْهِكَ وَعَظِيمِ سُلْطَانِكَ. الحمْدُ للهِ عَلَى فَضْلِهِ وكَرَمِهِ وتَوْفِيقِهِ

## The first bug

*View-Only Permission Escalation in File Invitations* **→**

1- I sent an invitation with a **View Only** role

2- the admin can create link invite

3- Then I tried editing the existing invitation for the file while I was still a viewer, and I found that I was able to:


- Create a new link
- Modify the link permissions and assign **any access level**
- Delete the link completely

**All of this was possible while having View-Only permissions, which should never allow link creation, editing, or deletion.**

**Screenshot of the first bounty goes here →**

## The second bug

*SMTP User Enumeration →*

While testing the SMTP service, I found that I could enumerate valid users over common SMTP ports like **587**, **465**, and **25**.

Here’s an example command (Linux) using **smtp-user-enum:**


`smtp-user-enum -M VRFY -u userlist.txt -t target.com -p port`
### The enumeration successfully revealed valid usernames.

I also tested whether the server was an **Open Relay**, but it wasn’t exploitable.

So I reported it purely as **User Enumeration**.

Even though this issue is not accepted by most programs, they still decided to give me a small bounty for it.


**Screenshot of the second bounty goes here →**

## Final Words

These were my first two bounties.

I’ve been trying for **over 10 months**, across different platforms, with **80+ reports** including duplicates, informative ones, and rejections.

The journey was long and full of setbacks,

but with effort, persistence, and most importantly **trust in Allah**, the results eventually came.

**Don’t give up. Keep learning. Keep trying. Depend on Allah until the end.**

الحمدُ للهِ ربِّ العالمين، والصلاةُ والسلامُ على رسولِ الله، والسلامُ عليكمُ ورحمةُ اللهِ وبركاته
