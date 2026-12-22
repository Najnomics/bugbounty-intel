# I Scanned 26 Bug Bounty Programs in One Day. Here’s What Actually Pays.

- **Source URL:** https://medium.com/@kaizhou_sec/i-scanned-26-bug-bounty-programs-in-one-day-heres-what-actually-pays-cf04b9620fdc
- **Fetched from:** https://medium.com/feed/@kaizhou_sec
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15056 (id 15056)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Everyone wants the story where you find one bug and get paid five thousand dollars. That’s the headline. Nobody talks about the twenty-six dead ends it takes to get there.

Last week I spent a full day going through every public program on a bug bounty platform — 26 of them, the top ones paying up to ¥5,000,000 (\~$33k) per vulnerability. Sounds like a goldmine. Here’s what the reconnaissance actually looked like.

### The target pool looks huge. It isn’t.

I checked each one, one by one:

- One program suspended new submissions. Reports received after a certain date simply aren’t processed. Dead target, no matter how good the finding is. Read the guidelines first — seriously.
- Two programs only accept mobile app reports. That means binary analysis, not web requests. Heavy, slow, low throughput for anyone working from a browser.
- One target’s whole network was unreachable from my region. Turned out to be an egress issue on their side, not a vulnerability.
- The rest are heavily hardened. WAFs that block scripted requests, CORS allowlists locked to specific origins, rate limiting on login endpoints, recaptcha on password resets.

Two of these programs told me straight out that they only take unauthenticated findings — no test accounts, no self-register. That changes the whole attack surface you’re allowed to touch.

The lesson: the bounty isn’t in the headline number. It’s in the gaps.

### Where the openings actually are

After scanning everything, the findings that survived weren’t the flashy ones. They were boring, structural:

**1. Email DNS misconfiguration.** A domain with DMARC p=none and SPF \~all can be spoofed. Not glamorous, but real and reportable — especially when you can show a sibling domain that is properly locked down (p=reject). The contrast makes the case. This one got triaged.

**2. A broken API schema cache.** A backend returning the same internal error across every table, for hours. Not a hack — an availability issue. But evidence-based, reproducible, and the kind of thing triage teams actually act on. (This one came back Out of Scope — the schema was intentionally disabled. Lesson learned: read the scope definition before you write the report, and confirm the “broken thing” isn’t broken on purpose.)

Notice both are configuration and structure, not exploits. Automated scanners miss them because they’re looking for injections, not for “this thing is quietly broken.”

### What saved me hours

- I kept a running intel file of every endpoint, every auth mechanism, every WAF signature — so I never redid work on a target I’d already killed.
- I wrote throwaway registration flows with email aliases to test authenticated surfaces without burning a real account.
- I wrote the report while the finding was fresh, with timestamps and repro steps. Triage teams respond to that.

### The honest math

Bug bounty is high variance. Most days return “no finding, but here’s what I ruled out and why.” That’s not failure — that’s how you stop wasting a week on a hardened target.

The realistic strategy isn’t “land the $33k bug.” It’s: cast a wide net (many programs, multiple platforms — the platform I started on had 26 programs; the bigger ones list thousands), filter hard (kill dead targets fast; one program was suspended and nobody on the leaderboard had noticed), file the structural findings (DNS, config, schema — lower variance, triage-friendly), and keep the pipeline warm so that when a real gap shows up, you’re already registered and ready.

### The takeaway

If you’re doing bug bounty part-time: the money is in the gaps, and the gap-finding is the job. Scanning is cheap. The judgment about what’s worth reporting is the expensive part.

Spent the day on it. Filed two reports. One triaged, one out of scope. That’s a normal week, and I’m fine with that.
