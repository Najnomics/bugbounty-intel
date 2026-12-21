# How I Turned a Simple Bug Into $5,756

- **Source URL:** https://medium.com/@ibtissamhammadi1/how-i-turned-a-simple-bug-into-5-756-19b176312060?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905085237/https://medium.com/@ibtissamhammadi1/how-i-turned-a-simple-bug-into-5-756-19b176312060
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9782 (id 9782)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How I Turned a Simple Bug Into $5,756

## (Step-by-Step)

Most hackers chase **big exploits** — but sometimes, **the smallest bugs lead to the biggest paydays**.

This is how I turned a **“useless” Path Traversal** into **full Remote Code Execution (RCE)**, earning **$5,756** on Bugcrowd.

No fancy zero days. No advanced hacking skills. **logic, persistence, and a bit of creativity**.

If you’ve ever thought, *“This bug isn’t worth reporting,”* **this story is for you**.

### The “Boring” Bug Everyone Ignored

It started with a **404 page**.

Most hackers would’ve moved on. But in bug hunting, **404 doesn’t mean “dead”** — it means *“dig deeper.”*

The target was `http://admin.target.com:8443`.

A simple **directory fuzz** revealed:

`http://admin.target.com:8443/admin/Download`  A **200 OK response** — but **no data**. It’s an empty page.

*“What’s the point?”* you might ask.

But in hacking, **empty responses are often the most interesting**.

### From “Nothing” to Limited Path Traversal

The `/Download` endpoint had to do something.
