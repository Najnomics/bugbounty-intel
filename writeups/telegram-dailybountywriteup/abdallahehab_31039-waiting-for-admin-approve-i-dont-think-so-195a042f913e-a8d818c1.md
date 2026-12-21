# Waiting for admin approve , I don’t think so !

- **Source URL:** https://medium.com/@abdallahehab_31039/waiting-for-admin-approve-i-dont-think-so-195a042f913e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250426150849/https://medium.com/@abdallahehab_31039/waiting-for-admin-approve-i-dont-think-so-195a042f913e
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9467 (id 9467)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Waiting for admin approve , I don’t think so !

Have you ever posted a comment on a website only to be told,

“Your comment is pending approval from an admin…”


Well, I found a way to skip that part entirely.

In fact, I could approve **my own comments instantly** — and even approve (or delete or edit) comments made by others.

Here’s how it happened.

It Started With Curiosity :

While hunting on a program I noticed a page with a form ,in this form you can add comments likes to comments etc..

I noticed their comment system was simple:

- You post a comment.
- It stays “Pending” until an admin reviews it.

I tried HTMLi and a lot but didn’t succeed .

I got curious and started digging into the site’s JavaScript files — those massive, minified `.js` bundles nobody really wants to read.

After a bit of patience (and a lot of Ctrl+F), I found something interesting hidden inside the code:

**an internal API endpoint** that seemed to manage comment details.

The API looked like this:

`GET /hc/api/internal/comments/{comment_id}?locale=en-us`
Now we need the `comment_id` to test this API endpoint .

However, next to each comment, I found a few options:

- **Delete** (disabled)
- **Edit** (disabled)
- **Permanent Link (Pelink) (which is a direct link to your comment with the \`comment id\` this is what we need to test this endpoint)**

When I called it manually, it returned a JSON response like:

```
"abilities": {
    "can_mark_as_approved": false,
    "can_delete": false,
    "can_escalate": false
}
```
The keyword “**abilities**” instantly caught my eye.

# Flipping the Switch

At this point, I wondered:

**What would happen if I changed those abilities with response manipulation?**

So I intercepted the response and modified it:

```
"abilities": {
    "can_mark_as_approved": true,
    "can_delete": true,
    "can_escalate": true
```
I just go to check my comment if it was approved ?

Without any further validation, the frontend reacted immediately

- My comment approved .
- I have the ability to edit it.

- And if put an `comment_id` I can edit it , delete it and also approve any comment

# Why Did This Happen?

The backend **trusted** the frontend’s “abilities” without any server-side permission checks.

Big mistake.

# Final Thoughts

After responsibly disclosing the issue, the team fixed it quickly and were very professional about it.

But for me, finding and exploiting it was a perfect reminder:

*Sometimes, the most dangerous vulnerabilities are hidden in plain sight.*


- At the end The team accepted it as low because it isn’t main function in a program .
