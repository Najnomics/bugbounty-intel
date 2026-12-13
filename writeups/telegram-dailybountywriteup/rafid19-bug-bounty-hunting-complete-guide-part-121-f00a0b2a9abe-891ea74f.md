# Bug Bounty Hunting — Complete Guide (Part-121)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-121-f00a0b2a9abe?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250322224245/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-121-f00a0b2a9abe
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9120 (id 9120)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Bug Bounty Hunting — Complete Guide (Part-121)

16 min read2 days ago

**403 Forbidden: “You’re Not Allowed to Do That”**

Imagine you’re trying to open a door, but even though you have the right key, the door is locked from the inside, or you’re told you’re not allowed to enter that particular room. That’s what the 403 Forbidden status code means.

**What it Means:**

- **Request Understood:**
- The server understands your request.
- **Access Denied:**
- The server refuses to fulfill your request, regardless of whether you’re authenticated.
- **Permissions Issue:**
- You don’t have the necessary permissions to access the resource.
- **No Retries (Without Permission Changes):**
- Repeating the request without changing your permissions will result in the same error.

**Why it Happens:**

- **Restricted Resources:**
- The resource you’re trying to access is restricted to certain users or roles.
- **IP Address Restrictions:**
- The server might be configured to block access from certain IP addresses.
- **File Permissions:**
- The file or directory you’re trying to access might have incorrect permissions…
