# How a missing server check exposed every answer on a Competitive Pokémon Assistant (Wisp Coach)

- **Source URL:** https://medium.com/@zackchurch2/how-a-missing-server-check-exposed-every-answer-on-a-competitive-pok%C3%A9mon-assistant-wisp-coach-60ee95117126
- **Fetched from:** https://medium.com/feed/@zackchurch2
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15046 (id 15046)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How I exploited a missing server check exposing every answer on a competitive Pokémon assistant (Wisp Coach)

Anyone on the internet could pull the answer to any puzzle on Wisp Coach with one unauthenticated request, no account required. I reported it privately on 29 November 2026; the Wisp team fixed it expeditiously and approved this write-up.

**TL;DR:** The API endpoint behind the “Show the answer” button had no server-side authorization or state check. It returned the full solution to anyone who asked, which broke the app’s core mechanic and its scoring integrity. Severity: High (CVSS 3.1 score 7.5).

[Wisp Coach](https://wispcoach.com) is a puzzle trainer for the competitive Pokémon scene. Players solve battle puzzles, and the app tracks first-try solves and solve rates. I use it regularly, which is how I ended up looking at how it works under the hood through its API.

### How I found it

The app treats revealing an answer as a deliberate, tracked action. It records first right and puzzles are flagged "First try counts." Meaning to be considered “solved” per the solved percentage you must correctly guess the first try. That made me curious about where the tracking actually happens.

With the browser’s developer tools, I watched the network traffic while playing a puzzle on my own account. Clicking “Show the answer” fired a simple request: POST /api/puzzles/{puzzleId}/solution. The question was whether the server checked anything before answering, or just trusted that only the UI would call it.

### The vulnerability

The solution endpoint returned the answer without checking any of these:

- that the requester was logged in, or had any session at all
- that they had started an attempt on that puzzle
- that they had submitted a guess first

This is broken access control in the style of an IDOR: knowing an object’s ID was enough to get data the app meant to gate behind an action.

### Proof of concept

1. Get a puzzle ID from the public puzzle list (/api/puzzles?...) or from the board request (/api/puzzles/{id}).
2. Send the reveal request with no cookies, token or prior interaction.
3. Receive the full answer.

POST /api/puzzles/XXXXXXXX/solution

HTTP/1.1 200 OK

{"answerText":\["\<full puzzle solution>"\],"explanation":""}

Because puzzle IDs were discoverable through the list endpoint and no rate limiting was observed, a short script could loop over every ID and harvest every answer on the site without counting an attempt on any puzzle. Theoretically allowing any one person to accurately guess all puzzles and skewing the percentage based system Wisp Coach uses.

### Impact and severity

I rated it High: CVSS 3.1 base score 7.5 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N). It is network-reachable, trivial to exploit and needs no privileges or user interaction.

- **Core mechanic defeated:** anyone, logged in or not, could skip solving entirely.
- **Bulk scraping:** every answer could be harvested and republished, or used to fake solved stats.
- **Polluted analytics:** reveals weren’t tied to a user, so first right and solve rates could be bypassed silently or skewed at scale.

No personal or account data was exposed. This was a business-logic and integrity flaw, not a data breach.

**Scope:** I tested only with my own account and puzzle data the public API already served. No other users’ data was accessed and nothing destructive was attempted.

### Root cause and recommended fix

The server trusted the client to enforce game rules. It assumed only the UI would call the reveal route, and only after a player had started the puzzle, but never checked that itself.

What I recommended to the team:

1. **Require a session tied to an attempt.** Return the answer only if the authenticated user has an in-progress or submitted attempt for that puzzle; otherwise respond 403.
2. **Gate the reveal behind a guess.** Allow it only after at least one submission, matching the “First try counts” design.
3. **Rate-limit and log** the endpoint per user and IP to catch scraping.
4. **Record reveals server-side.** Every reveal should increment tries and count as a non-solve, so stats can't be bypassed.

I also flagged a smaller bug: the response showed mangled characters where arrows and dots should be, pointing to a UTF-8 encoding mismatch.

Wisp Coach has no published security policy or bug bounty, so I reported this directly as independent, good-faith research.

### Verifying the fix

I reran the same unauthenticated request after the patch. The server now refuses it instead of returning the answer:

POST /api/puzzles/XXXXXXXX/solution  ->  403 Forbidden

The 403 shows the server now enforces authorization on the reveal, which is the core of the fix I recommended.

The team was responsive and appreciative throughout, which made the process straightforward.

### Takeaways

- **The client is not a security boundary.** If a rule matters (who can see an answer, when, and whether it counts), the server has to enforce it.
- **“Hidden” endpoints aren’t hidden.** Anything the UI calls is visible in the network tab in seconds.
- **Integrity bugs are real bugs.** No data leaked, but for a puzzle, free answers break the product itself.
- **Report privately first.** A clear write-up with impact, root cause and concrete fixes got this resolved quickly and on good terms.

Thanks to the Wisp Coach team for the quick fix and for approving this post.
