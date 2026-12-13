# How a Simple Bookmark Earned a Two-Digit € Bug Bounty

- **Source URL:** https://medium.com/meetcyber/how-a-simple-bookmark-earned-a-two-digit-bug-bounty-0a956537e5e5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905204646/https://medium.com/meetcyber/how-a-simple-bookmark-earned-a-two-digit-bug-bounty-0a956537e5e5
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9993 (id 9993)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How a Simple Bookmark Earned a Two-Digit € Bug Bounty

While casually navigating a web application in bug bounty program, I noticed a feature that allowed users to bookmark content — such as articles, threads, or posts — for easy access later.

At first, looked like a harmless personalization feature. However, during testing, I noticed something odd: bookmarks were being identified by predictable numeric or UUID-based IDs in the API. Even more interestingly, bookmarks could be added, deleted, and listed via direct API calls without strong authorization checks.

This immediately raised some **red flags**. Could one user manipulate another user’s bookmarks just by tampering with object IDs?

## Reproducing the Issue

I tested the following scenario using two different accounts:

User A bookmarked a post.

User B inspected the network activity and replayed the same POST /api/bookmark call, using the same object\_id but with their own session.

Surprisingly, User B’s action affected User A’s bookmarks — either duplicating it, altering visibility, or causing inconsistencies in User A’s bookmark list.

The API lacked proper object-level authorization. In short, it trusted that whoever made the request had permission to modify the resource…
