# Tittle

- **Source URL:** https://medium.com/@muhammedelkesht404/tittle-a9218e507b1a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250411174055/https://medium.com/@muhammedelkesht404/tittle-a9218e507b1a
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9331 (id 9331)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
بسم الله والصلاة والسلام على اشرف المرسلين سيدنا محمد عليه افضل الصلاه والسلام

Description:

The platform is based on a role-based permission system that includes the following user roles:

Owner

Admin

Reviewer

Viewer

By design, a Viewer should only be able to view the project without the ability to modify or add any content. However, I discovered that a Viewer is able to submit comments, which is not supposed to be allowed. This is a clear case of Broken Access Control (BAC).

But the impact doesn’t stop there...

---

Impact Escalation:

In the request used to submit a comment, the JSON body normally contains:

"type": "comment"

If the Viewer intercepts this request (using a proxy tool like Burp Suite) and modifies the value to:

"type": "test"

The server responds with:

500 Internal Server Error

After this, when any user (even the Owner or Admin) tries to access the project, it becomes stuck in a permanent loading state.

---

Result:

The Viewer was able to perform actions beyond their permissions.

They successfully triggered a Denial of Service (DoS) on the project.

All users, including the owner, lost access to the review.

Previously submitted comments were deleted.

The project became completely unusable.
