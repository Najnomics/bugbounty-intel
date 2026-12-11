# JWT Bugs and the Dot That Changed Everything ⚔️

- **Source URL:** https://soltanali0.medium.com/jwt-bugs-and-the-dot-that-changed-everything-%EF%B8%8F-50a0bc31fd66?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250902155610/https://soltanali0.medium.com/jwt-bugs-and-the-dot-that-changed-everything-%EF%B8%8F-50a0bc31fd66
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10582 (id 10582)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# JWT Bugs and the Dot That Changed Everything ⚔️

Hi, I’m **Ali Soltani (soltanali0)**, a bug hunter 🐞 and CVE researcher. I work on bug bounties, analyzing and implementing CVEs, and yes… sometimes I get paid to break stuff for a living 😏.

This wasn’t my first bug, and not my last — but it felt like one of those moments where you suddenly get a **Divine Rapier drop from Roshan** 🐻🔥.

### 🧭 The Discovery

The application relied on JWT for authentication. Tokens had two main identifiers:

- a **numeric ID** (predictable like a creep wave),
- and a **random ID** (respawning every login, like an illusion rune).

Out of habit, I tried removing the signature. The backend did its job: **401 Unauthorized** → a *“Denied!”* voice line.

But then I kept the trailing dot in place…

Boom: **200 OK.**

Me: 😳 *“Did I just Echo Slam the entire team with no Blink?”*

### 🛠️ The Exploit Path

I started farming the **numeric ID**.

- Wrong IDs → **404 Not Found** (like missing a last-hit with Shadow Fiend).
- **However, I then fuzzed the last two digits of the 5-digit ID, resulting in a 200 OK response with user data.**

That’s when I realized: I wasn’t just getting gold, I was farming **enemy heroes**.

### 💀 The Impact

The vulnerability opened the gates for:

- Authentication bypass 🎯,
- Unauthorized session access 🕵️,
- And yes → full **Account Takeover** 🏆.

In binary terms:

```
if (token.signature == NULL && token.dot == TRUE) {
    grantAccess(user_id); // GG no re
}
```
One tiny dot → and the whole game flipped harder than a stolen Black Hole 🌌.

### 🧩 The Takeaway

Security is like a Dota 2 match:

- **Tiny details** decide whether you wipe the enemy or get wiped.
- Fuzzing is just like farming → boring until suddenly you’ve got a Rapier.
- Never underestimate a single misplaced character… or a support with Aghanim’s. 😉

**Written by:**

[*Ali Soltani*](https://t.me/GOTOCVE) ( soltanali0 )
