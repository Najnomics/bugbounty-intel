# From Guest to Admin

- **Source URL:** https://medium.com/@kroush333/from-guest-to-admin-chaining-pre-account-takeover-with-privilege-escalation-fe970e80cd25?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821180050/https://medium.com/@kroush333/from-guest-to-admin-chaining-pre-account-takeover-with-privilege-escalation-fe970e80cd25
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9651 (id 9651)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From Guest to Admin: Chaining Pre-Account Takeover with Privilege Escalation

بسم الله، والصلاة والسلام على رسول الله

الحمد لله الذي عَلَّمَ بالقلم.. عَلَّمَ الإنسانَ ما لم يَعْلَم والصلاةُ والسلامُ على خيرِ مُعَلِّمي الناسِ الخير محمد

# Who am I

I’m **Mahmoud Kroush**, a third-year student at the Faculty of Engineering. I’m aiming to become a penetration tester and currently work part-time as a bug bounty hunter.

# Introduction:

In this write-up, I will walk you through the steps I took to escalate a **Pre-Account Takeover** into a **Privilege Escalation**. The vulnerability was caused by a lack of proper email confirmation in the application’s account creation process.

# Brief About the Target:

The target was a platform designed to create and host web pages using a drag-and-drop interface for images and editable text. The platform supports collaborative work through workSpace that include different user privilege levels:

1. **Owner** → Has full privileges within the workspace.
2. **Admin** → Has the same privileges as the Owner, except they cannot control (remove or edit) the Owner.
3. **Publisher** → Can publish and edit pages, and manage content within the publishing scope.
4. **Editor** → Can edit existing pages and create new ones, but cannot publish them.
5. **Guest** → Has view-only access.

# **Frist Step:**

While exploring the target — let’s refer to it as **freepalestine.com** — I started learning about its different privilege levels and how users interact with the platform.

When I signed up on the site, I noticed that I could access my account **immediately**, without needing to confirm my email address. Although a confirmation email was sent, it wasn’t required to activate or access the account.

At that point, I started thinking about the possibility of a **Pre-Account Takeover** vulnerability. I reported this issue about three or four times in the past, but each time it was marked as **Informative**, so I initially moved on and stopped pursuing it.

# Second Step:

While exploring the target as a **Guest** user, I discovered that I could view **invited users** who were still in a **pending state** (i.e., they had been invited but hadn’t completed their registration yet).

This caught my attention — I realized that this could potentially be abused as part of a **Pre-Account Takeover** scenario. It made me think: *What if I could register using the same email that was already invited and gain access with elevated privileges?*

# **Third Step:**

Now, let’s think about how I could **accept the invitation**, even though the invitation is only sent to the user’s email. I tried several methods, such as reusing previous invitation links, abusing requests, and experimenting with different techniques — but none of them worked at first.

While working on this target with my friend [**Yassen**](/@yassentaalab51), he discovered a **GraphQL query** that returned detailed information about the **workspace**, including data about invited users. I decided to further explore this query to see if I could extract any useful information that could help in crafting a successful **Pre-Account Takeover** attack.

While searching through the GraphQL response, I found a section that included information about **invited users**, and most importantly, it contained the **invitation ID**.

I then went back to analyze the **invitation acceptance process** and discovered that it uses a **GraphQL mutation** which requires the **invitation ID** to complete the process. This was a key finding — with the ID exposed in the response, I now had what I needed to try accepting the invitation myself.

So let’s put it all together — we now have a complete scenario that leads to **Privilege Escalation** on my actual email account.

To achieve this, I only needed two things:

1. An **authorization token**, which I obtained through the **Pre-Account Takeover**.
2. An **invitation ID**, which I discovered through **Excessive Data Exposure** in the API (specifically the GraphQL response).

With both of these elements, I was able to successfully **accept an invitation** intended for another user and gain access to a **workspace with Admin privileges** — all using my own email.

Now let’s walk through the full scenario step-by-step to view how dangerous this vulnerability really is.

# Attack Scenario

1. I start as a **Guest** user, waiting for the **Owner** to invite a user with **Admin privileges**.
2. I take the **invited email address** and sign up using it (exploiting the lack of email confirmation).
3. Using **Burp Suite**, I find the `UserSettingsWorkspace` **GraphQL query** in the response.
4. I extract the **invitation ID** from this response (thanks to **Excessive Data Exposure**).
5. I obtain the **invitation acceptance mutation** (either from GraphQL introspection or from a previously captured request).
6. I replace the **authorization token** with the token of the newly registered (attacker-controlled) account, and inject the **invitation ID**.
7. I now successfully access the **target workspace** and escalate my privileges from **Guest to Admin**.
8. Finally, I remove the original invited email (the one I hijacked) and re-invite it using **my own email** to fully take over the Admin role

ولا اكن حاجه حصلت نكمل زي ما احنا

**Final Note:**

In the end, the report was marked as a **duplicate** — but honestly, I didn’t mind. I wasn’t in it just for the bounty. What mattered most to me was the **bug i want bug bug bug bug** , the process of discovering something impactful, and sharpening my skills.

🤍في الاخر اتمني تكون استفدت باي حاجه و متنساش تدعي ل اخواتنا في غزه و كل بقاع الارض

[www.linkedin.com/in/mahmoud-kroush-2a4011289](http://www.linkedin.com/in/mahmoud-kroush-2a4011289)

[https://x.com/MahmoudKroush33](https://x.com/MahmoudKroush33)

“سبحانك اللهم وبحمدك، أشهد أن لا إله إلا أنت، أستغفرك وأتوب إليك”.
