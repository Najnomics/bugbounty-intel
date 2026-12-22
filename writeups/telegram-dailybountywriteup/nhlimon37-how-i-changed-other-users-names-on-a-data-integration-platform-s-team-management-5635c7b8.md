# How I Changed Other Users’ Names on a data integration platform’s team management system as an…

- **Source URL:** https://medium.com/@nhlimon37/how-i-changed-other-users-names-on-a-data-integration-platform-s-team-management-system-as-an-6a47cb98d0e1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250421165115/https://medium.com/@nhlimon37/how-i-changed-other-users-names-on-a-data-integration-platform-s-team-management-system-as-an-6a47cb98d0e1
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9422 (id 9422)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔓 How I Changed Other Users’ Names on a data integration platform’s team management system as an Admin (Without Their Permission) — A Cool IDOR + Feature Bypass Story

**Vulnerability Type:** IDOR + Privilege Escalation + Feature Bypass

**Impact:** Unauthorized Identity Manipulation of Other Team Members

# 🕵️♂️ The Hunt Begins

While poking around a data integration platform, as part of my usual bug hunting, I stumbled upon something quite odd: As an **Admin**, I had the ability to change other users’ **roles** on the team — which makes sense. But what caught my attention was something far more powerful: I could **change other members’ names,** too.

Sounds wild? Let’s break it down.

# 🧩 The Setup

The website follows a fairly standard team hierarchy:

- **Owner** (ultimate authority, cannot be demoted or deleted)
- **Admins**
- **Editors**
- **Viewers**

While Admins can manage the team to some extent, like inviting new users or changing roles, the **UI does not** permit them to edit **another user’s name**, especially since the website **locks down name changes after registration**.

So, how did I bypass that?

Say hello to an **IDOR-powered privilege escalation**.

# Finding the Weakness

I started by capturing the network request when changing a team member’s role from the Admin dashboard using **Burp Suite**.

Here’s what I got:

POST /api/proxy/team/user/12345/update

Content-Type: application/json

……..

……..

{

“user\_id”: “12345”,

“role”: “editor”

}


Nothing crazy yet. But this endpoint looked promising, so I sent it to **Repeater** for some experimentation.

Then I thought: *What happens if I add more fields here? Like… first\_name and* *last\_name.*

POST /api/proxy/team/user/12345/update

Content-Type: application/json

……..

……..

{

“user\_id”: “12345”,

“role”: “editor”,

“first\_name”: “Hacked By”,

“last\_name”: “Anonymous”

}


Fired it off.

And then…

💥 **BOOM.**

The user’s **name was updated** immediately.

# 🤯 What Just Happened?

I had just **changed another user’s full name**, without their consent, from an Admin account that shouldn’t even have that level of access.

Even crazier? The user never received any alert or notification.

This was a clear-cut case of:

- **IDOR** (Insecure Direct Object Reference): I could tamper with `user_id` and target any non-owner user.
- **Privilege Escalation**: The system trusted me to change fields I wasn’t supposed to touch.
- **Feature Bypass**: The website explicitly prevents users from changing their names after signup — yet this backend endpoint allowed it silently.

# 💬 Final Thoughts

This bug wasn’t flashy, but it was powerful.

Sometimes, all it takes is **adding two unexpected fields** to a request and watching what the backend lets through. The combination of **IDOR + logic flaw + over-permissive API** made this one a fun catch and a reminder: **security is not just about what’s shown in the UI — it’s about what the backend silently allows**.

Thanks for reading! If you liked this write-up, drop a clap 👏 or follow me for more real-world bug bounty stories.

Twitter: [https://x.com/nh\_\_\_limon](https://x.com/nh___limon)

LinkedIn: [https://www.linkedin.com/in/nh-limon-98b49223a/](https://www.linkedin.com/in/nh-limon-98b49223a/)

Facebook: [https://www.facebook.com/nhlimon1221](https://www.facebook.com/nhlimon1221)
