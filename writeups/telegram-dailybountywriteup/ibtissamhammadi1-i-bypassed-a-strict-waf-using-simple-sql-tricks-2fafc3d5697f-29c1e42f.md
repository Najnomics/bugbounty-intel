# I Bypassed a Strict WAF Using Simple SQL Tricks

- **Source URL:** https://medium.com/@ibtissamhammadi1/i-bypassed-a-strict-waf-using-simple-sql-tricks-2fafc3d5697f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250716074531/https://medium.com/@ibtissamhammadi1/i-bypassed-a-strict-waf-using-simple-sql-tricks-2fafc3d5697f?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10211 (id 10211)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# I Bypassed a Strict WAF Using Simple SQL Tricks

A hidden SQL injection flaw was staring at me, but Cloudflare’s WAF blocked every payload I threw at it.

After three hours of failed attempts, a **PostgreSQL trick** leaked private emails without triggering a single alarm.

What started as a ‘useless’ bug turned into a **critical bounty** — here’s how I did it.

## The Silent SQLi That Almost Got Away

**The Target**

A public API endpoint seemed harmless — just a simple search function for user profiles. But when a single quote (`'`) was entered, something strange happened: *the response delayed for a second, then returned an empty result.*

Most hackers would’ve moved on. **But delays like this often mean one thing — a blind SQL injection.**

**The WAF Struggle**

The first attempts failed miserably:

- `' OR 1=1--` → Cloudflare blocked it instantly.
- **SQLMap** → **WAF detected and blacklisted my IP.**
- **Basic UNION payloads** → **All failed.**

The frontend **hid SQL errors**, making it seem like a dead end. *But hidden errors are the best kind — they mean nobody else has found this yet.*
