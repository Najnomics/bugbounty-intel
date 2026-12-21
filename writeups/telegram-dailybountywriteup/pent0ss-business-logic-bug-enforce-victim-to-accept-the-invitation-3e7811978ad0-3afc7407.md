# Business Logic Bug

- **Source URL:** https://medium.com/@pent0ss/business-logic-bug-enforce-victim-to-accept-the-invitation-3e7811978ad0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905213343/https://medium.com/@pent0ss/business-logic-bug-enforce-victim-to-accept-the-invitation-3e7811978ad0
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9794 (id 9794)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Business Logic Bug: Enforce victim to accept the invitation

بسم الله والصلاة والسلام على رسول الله , الحمد لله الذى علّم بالقلم علّم الانسان ما لم يعلم والصلاة والسلام على خير معلم الناس الخيرمُحَمّد

**Hello Folks, Hope this write-up find you well**

My name is **ossama (known as pent0ss) ,** i’m aiming to be a Penetration Tester AND currently i’m learning vulnerabilities and doing bug bounty hunting.


Without wasting ur time ,lets goooo!

**About The Target:**

The target was a platform designed to create and host web pages using a drag-and-drop interface for images and editable text. The platform supports collaborative work through work-Space that include different user privilege levels:

1. **Owner** → Has full privileges within the workspace.
2. **Admin** → Has the same privileges as the Owner, except they cannot control (remove or edit) the Owner.
3. **Publisher** → Can publish and edit pages, and manage content within the publishing scope.
4. **Editor** → Can edit existing pages and create new ones, but cannot publish them.
5. **Guest** → Has view-only access.

**The Scenario:**

Lets call the target **redacted.com,** I focused in the invite function ,lets tell u how it works .

u as an Owner or an Admin u can invite the user with any role that u want,

- You send the invitation to the user
- user received an Email with a link to Accept the invitation

I start thinking and asked myself **How to bypass user acceptance?!**

**First:**

You as an Owner or Admin Invite -> ur victim’s email to ur work-space

You can see the user in pending status and u need his acceptation to join your work-space.

## **The Bypass:**

**Step1:**

Resend invitation and intercept POST request ,then send it to Repeater

You can see the invitation\_id leaked in the response.

**Step2:**

Tack the invite\_id and put it in this path 

https://app.redacted.com/signup?invite\_id=xxxxxxxxxxxxxxxxxxxxxxx

**Step3:**

Signup with victim’s email and any password AND accept invitation

**Final results :**

**You send an invitation to the victim and accept it without need his interaction.**

**Attack Scenario:**

1. Login as an Owner or Admin to your workspace.

2\. Invite a user ([victim@gmail.com](mailto:victim@gmail.com)) with any role (Admin, Publisher, Editor, Guest).

3\. Intercept the request using Burp Suite and send it to the Repeater.

4\. Observe that the response contains a valid invitation\_id.

5\. Copy the invitation\_id from the response.

6\. Use the leaked invitation\_id to manually accept the invitation from attacker’s controlled session or by replaying the invitation acceptance endpoint.

7\. Create a new account using the invited email ([victim@gmail.com](mailto:victim@example.com)).

8\. The account is added to the workspace without the real user’s interaction.

Impact:

This vulnerability allows attackers to hijack invitation flows and add accounts to the workspace without the original user accepting the invitation. It breaks the user consent mechanism and can lead to privilege escalation or impersonation of trusted users.

**Final Note:** In the end, The report was marked as duplicate ,but honestly i didn’t mind because duplicate means i am walking in the right path but all i need is the time.

**If you have any question DM me in X OR LinkedIn**

**Don’t Forget** to Pray for Gaza

Free Palestine

“سبحانك اللهم وبحمدك اشهد ان لا اله الا انت استغفرك واتوب اليك”
