# Most hunters chase scanners and payload lists.

- **Source URL:** https://medium.com/@viratavi1223/most-hunters-chase-scanners-and-payload-lists-f946c25db6f3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251117040625/https://medium.com/@viratavi1223/most-hunters-chase-scanners-and-payload-lists-f946c25db6f3
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11613 (id 11613)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Forbidden Tool — Observation

Most hunters chase scanners and payload lists. I don’t. I hunt assumptions. The real, free, and totally ignored tool is simple: **observation**.

**Why it’s “forbidden”**

People treat testing like a checklist: run the tools, export the report, move on. Observation breaks that rhythm. It asks slow questions: why does this button exist, who would click that, what happens if I don’t do what the UI expects? Those tiny human mismatches are business-logic bugs that scanners never model.

**The one-line rule**

If the UI and the code disagree, start poking — don’t start scanning.

**One question**

I was testing a dashboard. The delete button was hidden behind a JavaScript toggle for non-admins. I asked: *“What if I call the delete endpoint directly?”* The request worked. No server-side check. No fancy exploit — just a human mismatch and a quick curl. P1.

**What to observe (checklist)**

- Strange labels, typos, or version numbers in the UI.
- Hidden links in HTML comments or clipboard handlers.
- Slight timing differences between similar requests.
- Unlinked assets (old JS/CSS) that hint at removed features.
- Different responses for logged-in vs logged-out resources.
- Status-code inconsistencies for similar flows.
- Overly verbose error pages or stack traces.
- Robots.txt / sitemap entries pointing to forgotten endpoints.

**Micro-routine — 90 seconds to start**

1. Open the app and browse like a confused user for 90s.
2. Note 5 oddities (copy, buttons, redirects, assets).
3. Replay those flows in Burp/DevTools and compare requests.
4. Fuzz only the odd endpoints. Higher yield, less noise.

**Pro-tip**

When a human expects a button to appear but it doesn’t — that expectation is a vulnerability waiting to be phrased as “What if…?”

Observation costs nothing. It’s quieter than scanners and more surgical than brute force. Train it. Ask the small questions. Find the big bugs.

— Viratavi
