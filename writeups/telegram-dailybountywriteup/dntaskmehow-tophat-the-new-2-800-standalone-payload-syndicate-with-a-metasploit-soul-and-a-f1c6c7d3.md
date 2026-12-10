# Tophat

- **Source URL:** https://medium.com/@dntaskmehow/tophat-the-new-2-800-standalone-payload-syndicate-with-a-metasploit-soul-and-a-diskwatch-e1c0168ac3f6?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@dntaskmehow
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15009 (id 15009)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Disclaimer: None of my work was coded with Ai or an Ai Agent. All of my work is for ethical and research purposes. All Code if used is to be used on authorized targets. I’m not responsible for what user’s do with this. Also all Critique is welcomed. 
Thank you all for your support!**

***These Tools Are: Free for the community. Built from real work. Designed for authorized security testing.***

**The exploits in this post are licensed under the MIT License (Copyright © 2026 dontaskmehow). The written article text is licensed under CC BY 4.0.**

#### A Note To Readers

**Before You Read:**

***All tools are Listed On a(my) Public GitHub Repository at the bottom. This is not some grab or attempt for you to read to go to “my website” and pay or anything like that. Also not a “read grab” for some Third Party Advertisement.***

### TopHat

### 2,870 NEW payloads, native SQL exfiltration, and a terminal UI that finally matches the hype.

**Author:** [@dntaskmehow](https://github.com/dntaskmehow)

**Canonical Repo: https://github.com/dntaskmehow/Tophat**

### Why this build exists

Us hackers we live in the terminal. We love the **Metasploit** boot sequence — ASCII art, version bracket, exploit counts, instant seriousness. We love **live dashboards** — the kind of multi-pane layouts popular in modern disk/vitals TUIs where you see I/O, latency, and active rows at once.

**Tophat** is my answer: a **standalone** offensive Python runner that syncs a **full local payload corpus** (2,870 entries across 24 categories), fires by attack type, runs **BEUSTQ** and **TophatExtract** for in-band SQL exfil, and writes evidence you can ship in a report. No sqlmap binary. No wrapper chain. Just one Tophat — Try it on.

### The Face of Tophat (CLI)

#### Techniques & WAF Tampering

### The Cockpit (TUI)

### The Tui opens a **six-region layout** inspired by advanced terminal dashboards:

1. **Mission header** — tool, version, phase
2. **Target panel** — URL, category, progress bar, hits, dumpable flag
3. **I/O panel** — last status, latency, active payload id
4. **Corpus sidebar** — categories with counts (2870-synced)
5. **Hits table** — live signals with confidence coloring
6. **Controls footer** — key hints and attribution

After probes, the same session can roll into **BEUSTQ**, **TophatExtract**, and the **native dump model** without leaving the UI.

### The Native dump model

Tophat implements the automated *“brute-force and logic probe”* that systematically tests inputs, fingerprints the database, table and column management system, and uses structured injection techniques (like error-based, boolean-based, or time-based queries) to map and extract data through blind or direct feedback loops entirely in Python via ***\`lib/tophat\_dump.py\`***. ***Shark*** and ***\` — exfil-full\`*** call this path when SQLi bites.

#### Artifacts include

***\`TOPHAT\_MERGED\_PLAINTEXT.txt\`***, ***\`TOPHAT\_DUMP\_SUMMARY.txt\`***, and structured ***\`AUDIT.jsonl\`*** when using ***\` — production\`***.

### Corpus sync you can trust

cd master/tophat

python3 sync\_payloads.py - fresh

python3 sync\_payloads.py - verify-only

*\`verify\_ok\`* must be true. Every SQLite row has a matching ***\`.payload\`*** file under ***\`payload\_db/\`***. Sources: ***\`master/0DPayloads\`***, ***\`0DP-years23–26\`*** rollups, optional A1 mirror. I Will be updating the payload db weekly or as much possible.

### Command cheat sheet

\# 1) Probe a URL parameter for SQL injection (sqli\_hint category only)

# --category sqli\_hint : restrict to the SQL-injection hint/detection category

# --stop-on-hit : exit immediately once an injection is confirmed

# -v : verbose output (show payloads/responses)

python3 tophat.py -u 'https://TARGET/page?id=1' --category sqli\_hint --stop-on-hit -v

# 2) Full native dump via a JSON login endpoint

# --json-login : treat the endpoint as a JSON login form

# --json-key username : inject/test through the "username" JSON key

# --tables --columns --dump : run the full dump pipeline (tables → columns → rows)

# --dbms mysql : assume/force MySQL as the backend DBMS

python3 tophat.py -u 'https://TARGET/api/login' --json-login \

--json-key username --tables --columns --dump --dbms mysql

# 3) One-shot full exfil of all data, scoped to one parameter

# --exfil-full : full native dump in a single pass (BEUSTQ GROUP\_CONCAT + TophatExtract)

# --param id : restrict testing to the "id" query parameter only

# --dump-dir : write evidence (TOPHAT\_MERGED\_PLAINTEXT.txt, summary, etc.) here

python3 tophat.py -u 'https://TARGET/sql?id=1' --exfil-full --param id --dump-dir ./tophat\_evidence

# 4) Adaptive crawl/spider to discover endpoints and parameters

# --shark : adaptive category hunter (lib/shark.py) — discovers attack surface

# --dump-dir : write discovered resources/parameters to this directory

python3 tophat.py -u 'https://TARGET/' --shark --dump-dir ./tophat\_shark\_dump

### Responsible use

Tophat assumes you have **permission** to test non-local targets. You are responsible for laws, contracts, and program rules. I am not responsible for any misuse.

### A note from the builder

Hello hackers **and readers alike**. I’ve been writing code on a **regular, fluent basis for about two years** — not long in industry years, but long enough to know I want this to be more than hobby scripts in a folder.

I’m trying to **make a name** by releasing tools that on**e day compete with the best** in spirit: fast CLIs, serious corpora, evidence you can defend. Tophat is one piece of that arc. A dream I’m willing to say out loud: **one day I hope some of my tools land in something like the Kali repository** — earned through quality, packaging, and community trust, not hype.

**If this project helped you**, I’d genuinely love to know how. Please **share, like, or leave a comment** with your story — your lab setup, what worked, what failed, what you’d change. **Tell me what I could do better.** I don’t ship in a vacuum; feedback is how the next version gets sharper.

It has been such a ride hearing from different people — students, hunters, builders — about how one of my tools, a line of my code, or a UI choice that helped them in their experience. **I want to hear yours.**

I’m also looking to **collaborate** with other engineers, newer hackers welcome and especially veterans who’ll stress-test design and implementation. Open an issue, suggest a PR, or reach out if you want to jam on offensive tooling done responsibly.

**Thank you** to everyone who’s supported this work — stars, clones, DMs, brutal code reviews, all of it. It means more than you know.

#### Get it

Github: [https://github.com/dntaskmehow/Tophat](https://github.com/dntaskmehow/Tophat), sync, run. 

Star the repo if the hat fits.

- Inspect · Extract · Dump · Wear the hat · Tell me your story.

To Follow & Keep up to date with all new articles and updates — 

Check out:

[https://github.com/dntaskmehow](https://github.com/dntaskmehow)

[https://dev.to/dntaskmehow](https://dev.to/dntaskmehow)
