# Deleting an Admin Isn’t Enough

- **Source URL:** https://medium.com/@zyad_ibrahim333/deleting-an-admin-isnt-enough-a-broken-access-control-case-e82d9f2ac002?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260816164519/https://medium.com/@zyad_ibrahim333/deleting-an-admin-isnt-enough-a-broken-access-control-case-e82d9f2ac002?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12732 (id 12732)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Deleting an Admin Isn’t Enough: A Broken Access Control Case

السلام عليكم ورحمة الله وبركاته

**أَوَلَمْ يَعْلَمُوا أَنَّ اللَّهَ يَبْسُطُ الرِّزْقَ لِمَن يَشَاءُ وَيَقْدِرُ ۚ إِنَّ فِي ذَٰلِكَ لَآيَاتٍ لِّقَوْمٍ يُؤْمِنُونَ \[ الزمر: 52\]**

Hello everyone 👋

In this write-up, I want to share a **Privilege Escalation vulnerability** I discovered in a large company.

I don’t publish write-ups frequently, but when I do, I try to focus on cases that carry a **slightly different idea**, so the content doesn’t feel repetitive or generic.

## Vulnerability Overview

The core issue is a **Broken Access Control (BAC)** vulnerability that allows a **removed administrator** to regain administrative privileges and perform sensitive actions again — effectively becoming an admin once more.

The root cause was the **reuse of previously captured authenticated requests**, without proper server-side validation of the user’s current role or permissions.

## High-Level Impact

An administrator who has already been **removed from a project** can:

- Re-enter the admin flow
- Execute sensitive administrative actions
- Remove the original admin
- Fully take over the project

All of this is possible **without being a valid admin anymore**.

## Attack Scenario

Here’s how the attack works step by step:

1. **Admin B**, while still having admin privileges, initiates an invitation request to promote **User C** to admin

2\. Instead of sending the request normally, **Admin B intercepts and saves this request** for later use.

3\. Later on, the main admin (**Admin A**) removes **Admin B** from the project.

4\. At this point, **Admin B is no longer an admin** and should not be able to perform any privileged actions.

5\. However, **Admin B replays the previously captured invitation request**.

6\. There is a small trick here:

- Admin B also replays **two additional previously captured requests** that the application uses to implicitly verify admin context.
- These requests were captured earlier when Admin B was still a legitimate admin.

7\. The backend trusts these requests without re-checking the current role of the user.

8\. As a result, the server processes the third request successfully and sends the admin invitation to **User C**.

9\. Once **User C** becomes an admin, they can:

- Remove **Admin A**
- Fully control the project

## Conclusion

This vulnerability demonstrates how dangerous **stale requests** can be when authorization is not enforced correctly on the backend.

Even after an admin is removed, their previously captured requests remained valid and reusable, leading to a full privilege escalation.

I reported this issue responsibly, but unfortunately, it ended up being marked as a **duplicate**.

Still, I believe the idea itself is worth sharing, as it highlights a subtle but powerful access control flaw that can easily be overlooked.

**“Feel free to reach out to me on Facebook or LinkedIn if you’d like to connect or discuss anything.”💕**

Thanks for reading 🙌

Happy hacking 🐞
