# Sources log

Everything consulted while building this knowledge base. **Consulted** dates are 11 November 2026 (Africa/Lagos) unless noted. **Published** dates are converted to WAT when the source was an X post with a UTC timestamp.

X data came from the public-read `x` MCP tools (`get_users_by_usernames`, `get_posts_by_ids`, `get_users_posts`, `search_posts_all`). Web pages were fetched or summarized via WebSearch / WebFetch. No posts were liked, reposted, or replied to.

## 2026-12-23 (Africa/Lagos)

- X full-archive search of watched researchers (274 raw daily posts across 20 accounts -> 220 new thread/post files + 2 updated threads; 6 linked writeups fetched: `writeups/trailofbits/2026-12-22-escaping-the-lean-web-editors-sandbox.md`, `writeups/garethheyes/2026-12-22-xss-golfing-with-ai.md`, `writeups/mdp_sec/2026-12-22-blackboxarena-deepseek-v4-1-flash-providers.md`, `writeups/mdp_sec/2026-12-22-blackboxarena-prove-it.md`, `writeups/mdp_sec/2026-12-22-blackboxarena-why-not-benched.md`, `writeups/kobigurk/2026-12-22-anthropics-crypto-notes-000019-walking-out-of-minicrypt.md`); archive backfill `t25` (`@lonelysloth_sec` / `@mdp_sec`) +491 raw posts (+226 new root files, +20 pages, 886 total in cursor, oldest 2026-11-19, cursor OPEN).
- Telegram: `@defendor_eng` +4 messages (2492–2495: SynFutures V3 Base ~$306K, Bancor LM FND ~$13.9K, Vitalik private AA EIP-8288, Nnez $1.7M methodology) + 1 retry writeup fetched (385 fetched, 0 pending); `@dailybountywriteup` +1 message (15057) + new-message writeups (HubSpot HubL EL RCE, Uber $10K reset token ATO, Shopify $15K email race takeover, telecom 3-bug ATO) + 73 pending writeups fetched via Wayback Machine (5,601 fetched, 4,687 pending).
- HackerOne Hacktivity incremental: +1 disclosed report (total 12,877: `#4157556` Weblate blocked user can still create components via `POST /create/component/`).
- CVE / Advisory incremental: cvelistV5 +1,314 -> 452,897; NVD +1,458 -> 452,896; CISA KEV +2 -> 1,863 (catalog 2026.12.22: CVE-2026-138442 ServiceNow AI Platform unsafe reflection, CVE-2026-145459 Apple iOS/iPadOS SQLi); GHSA +95 -> 38,829; OSV (non-GHSA) +19 -> 24,536; Linux kernel CNA +551 -> 22,256; Exploit-DB git head updated to `f272351a9b09` (47,182 records); Google Project Zero 261 blog posts (+0); ZDI 17,693/17,693 (+0); Repo advisories PHP 98 / Electron 75 / WordPress 73 (+0); Project layer GHSAs (+0).
- Harness & indexes updated: `harness/2026-12-23-lean-bwrap-ipc-escape-xss-using-dispose-eip8141-lockin-mitmproxy-harness.md`, `harness/cve-index.md`, `techniques.md`, `INDEX.md`, `README.md`, `data/backfill_status.md`, and researcher profiles (`trailofbits.md`, `garethheyes.md`, `pcaversaccio.md`, `mdp_sec.md`, `kobigurk.md`, `immunefi.md`).

## 2026-12-22 (Africa/Lagos)

- X full-archive search of watched researchers (+316 new daily posts across 18 accounts, 12 curated root post files, 4 linked writeups fetched: `writeups/osec_io/zcash-consensus-bugs.md`, `writeups/0xacb/h1-1295844-smart2pay-signature-concatenation.md`, `writeups/mdp_sec/blackboxarena-claude-opus-5-6-xhigh.md`, `writeups/mdp_sec/blackboxarena-claude-sonnet-5-6-xhigh.md`); timeline backfill +150 new watched posts (`@saxenism` DONE at 2026-10-31; `t25b` `@0xriptide`/`@SuyashS91823422` DONE at 2026-11-23; `t25` `@lonelysloth_sec`/`@mdp_sec` +118, oldest 2026-11-22, cursor OPEN). Total `data/x_posts.jsonl`: 30,632 (+480 net). New researcher profile promoted: `researchers/skydev0h.md`.
- Telegram public web previews: @defendor_eng +4 messages (2488–2491: TAC Cross-Chain Layer ~$4.97M single-voter drain, Saros legacy pool upgrade clarification, Solana Feb 2027 post-quantum signatures target, 5-layer Web3 security 2027 framework); @dailybountywriteup +1 message (15056, Facebook $30K authorization bug + writeups). Writeups fetched: +209 (+8 new-message live + +201 Wayback), +131 failed (+2 new-message + +129 Wayback), pending now 4,898 (@dailybountywriteup, -330) and 0 (@defendor_eng).
- HackerOne Hacktivity incremental: +4 newly disclosed reports (#3909875 API Key Masking Medium; #2146801 shared signing key between password reset & login Critical; #4139495 trailing NUL-byte Basic-auth 2FA bypass Medium; #4336400 CONNECT tunnel reuse across custom Proxy-Authorization Medium) → 12,876 total (10,075 full body / 2,801 summary); `h1_build.py` and `h1_harness.py` updated (+2 findings).
- CVE / Advisory incremental: cvelistV5 +617 new / 4,752 updated → 451,583 (max_dateUpdated 2026-12-22T05:00:12Z); NVD +716 new / 1,524 updated → 451,438 (max_lastModified 2026-12-22T05:20:10); GHSA +74 → 38,734 (head `a9a84bab`); OSV +5 → 24,517; Linux kernel CNA +2 → 21,705 (head `334342b2`); ExploitDB 47,182 (1,099 records refreshed, head `94c23a0a`); CISA KEV unchanged (1,861, catalog 2026.12.18); ZDI unchanged (17,693 / 17,693 full text); Project Zero unchanged (262 blog posts); repo-advisories 246 unchanged (1 php-src + 19 wordpress-develop records refreshed); Zcash/Ethereum/Solana new GitHub repo advisories: 0 new (note: OtterSec disclosed 6 Zcash Zebra consensus bugs via blog, $975K bounty).

## 2026-12-21 (Africa/Lagos)

- X full-archive search of all 88 watched researchers since 2026-12-20T05:30Z (+197 new daily posts across 170 root files; 2 linked writeups fetched: `writeups/mdp_sec/bb-arena-why-not-benched-2026-12-21.md` and `writeups/zksecurityXYZ/zkao-cryptography-vulnerability-evals-2026-12-21.md`); timeline backfill @mikio815 (`tl_mikio815`, 15 pages, +366 new watched posts / 415 raw, oldest 2024-08-30, cursor **DONE**). `mdpsec.com` updated to 760 reports submitted / 160 critical findings.
- Telegram public web previews: @defendor_eng +4 messages (2484–2487: Lavarage $260K post-mortem, B612 AI harness self-talk-out, Doge Token Bridge $2.08M, MYTH Vault $777K BNB Chain); @dailybountywriteup +1 message (15055, 9 links). Writeups fetched: +201 (5 live/RSS + 4 retries + 192 Wayback), 58 failed, pending now 5,228 (@dailybountywriteup) and 0 (@defendor_eng).
- HackerOne Hacktivity incremental: +1 newly disclosed report (#3803830 Discourse MCP DNS rebinding, Critical 9.6) → 12,872 total (10,073 full body / 2,799 summary); `h1_build.py` and `h1_harness.py` updated.
- CVE / Advisory incremental: cvelistV5 +356 new / 99 updated → 450,966 (max_dateUpdated 2026-12-21T05:00:17Z); NVD +518 new / 279 updated → 450,722 (max_lastModified 2026-12-20T23:27:24); OSV +7 → 24,512; CISA KEV unchanged (1,861, catalog 2026.12.18); GHSA unchanged (38,660); ExploitDB unchanged (47,182); Linux kernel CNA unchanged (21,703, head `581926d8`); ZDI unchanged (17,693); Project Zero blog_posts synced to 262 (0 new); repo-advisories unchanged (246); Zcash/Ethereum/Solana project advisories 0 new.

## 2026-12-20 (Africa/Lagos)

- X full-archive search of all 88 watched researchers since 2026-12-19T05:00Z (+186 new daily posts across 155 root files; 1 linked BB Arena snapshot fetched into `writeups/mdp_sec/`); timeline backfill @mikio815 (`tl_mikio815`, 18 pages, +448 new posts -> 2,302 total in cursor, oldest 2024-11-07, cursor still open). `mdpsec.com` checked (unchanged static marketing site).
- Telegram public web previews: @defendor_eng +4 messages (2480–2483: Gala bridge $647.57K, Panoptic V2 $59.4K, Gala/Fusionist attribution, EVAA TON $1.21M); @dailybountywriteup +1 message (15054, 10 links). Writeups fetched: +195 (3 live RSS + 192 Wayback), 48 failed, pending now 5,478 (@dailybountywriteup) and 0 (@defendor_eng).
- HackerOne Hacktivity incremental: +3 disclosed reports (12,868 → 12,871; body 10,072, summary 2,799): #3957761 Basecamp Launchpad libwmf UAF, #3909099 phpBB MCP `topic_view` restricted forum read, #4145567 Weblate project-backup revision option injection RCE (CVSS 9.9). `h1_harness.py` added 13 entries to `harness/findings.jsonl` (3 new H1 + 10 Dec 19 KEVs).
- CVE / Advisory incremental: cvelistV5 +338 → 450,610; NVD +8 → 450,204; OSV non-GHSA +6 → 24,505; CISA KEV 1,861 (unchanged); GHSA reviewed 38,660 (unchanged); Exploit-DB 47,182 (901 upstream edits); Linux kernel CNA 21,703; Project Zero blog 261; ZDI 17,693 indexed / 17,693 full text; repo advisories php-src 98 / electron 75 / wordpress-develop 73. Project layers (Zcash, Ethereum, Solana): no new advisories.

## 2026-12-19 (Africa/Lagos)

- X full-archive search of all 88 watched researchers since 2026-12-18T05:40Z (+270 new daily posts in 168 root files; 11 linked writeups fetched in full); timeline backfill @mikio815 (`tl_mikio815`, 18 pages, +447 posts -> 2,109, oldest 2024-12-13, cursor still open). mdpsec.com checked (unchanged 677/153).
- Telegram incremental `t.me/s/defendor_eng` (2476-2479) + `t.me/s/dailybountywriteup` (15053); +200 writeups fetched (9 from new messages + 191 pending batch; 119 failed; pending 5,711 `dailybountywriteup`, 0 `defendor_eng`).
- CVE: cvelistV5 (+577 -> 450,272), NVD (+498 new / 1,903 updated -> 450,196), KEV (+8 -> 1,861), GHSA (+16 -> 38,660), OSV (+5 -> 24,499), ZDI (+1 -> 17,693/17,693), P0 (+1 -> 261: `2026_12_linux-ip-concurrency.md`), ExploitDB (47,182), Linux kernel CNA (21,703), repo advisories (246). Project security layers (Zcash/Ethereum/Solana/crypto): no new advisories.
- H1 GraphQL `disclosed_at` incremental (+4 -> 12,868: Basecamp HEY PDF Type3 glyph heap overwrite #3939400, Weblate TransifexConfig CPU DoS #4213266, Revive Adserver #4248968 & #4324512).
- Harness additions: `harness/bug-classes/2026-12-19-node-json-parse-rce-servicenow-xss-bbhunt-controls-dymension.md` and `techniques.md`.

## 2026-12-18 (Africa/Lagos)

- X full-archive search of watched researchers since 2026-12-17T05:40Z (+269 new daily posts; 15 linked writeups fetched in full); timeline backfill @mikio815 (`tl_mikio815`, 17 pages, +399 posts -> 1,658, oldest 2025-02-05). mdpsec.com checked (unchanged 677/153/324); HackerOne profile blocked by Cloudflare challenge.
- Telegram incremental `t.me/s/defendor_eng` (2472-2475) + `t.me/s/dailybountywriteup` (15052); +192 writeup files added (188 `dailybountywriteup` [8 RSS + 180 Wayback], 1 `defendor_eng` + 3 verbatim X posts; pending 6,019).
- CVE: cvelistV5 (+788 new / 3,254 updated -> 449,695), NVD (+912 -> 449,698), KEV (+3 -> 1,853), GHSA (+12 -> 38,644), OSV (+5 -> 24,494), ZDI (+16 -> 17,692/17,692), P0 (260), ExploitDB (47,182), Linux kernel CNA (21,703), repo advisories (+56 -> 246: php-src 98, electron 75, wordpress-develop 73).
- H1 GraphQL `disclosed_at` window 2026-12-16..18 (+4 -> 12,864: WordPress Openverse SVG XSS #4203838, FileZilla #4188849, BuddyPress #3934220, Revive #4322580).
- Project GHSA advisories (Zcash, Ethereum, Solana) + RustSec/Foundry checked — 0 new disclosures since 2026-12-17 (`solana-program/solana-program-library` returned 404).
- Linked writeups: Hacktron Cloudflare Workers V8+JSG break, SSD MacroView pre-auth RCE, PortSwigger response header injection, zkSecurity compilers considered harmful, Asymmetric post-quantum inventory, BlackBoxArena pages, Socket Node.js `JSON.parse()` RCE, PHP 2026-12-17 release.

## 2026-12-16 (Africa/Lagos)

- X full-archive search of watched researchers since 2026-12-15T05:00Z; timeline backfill @SLCyberSec + @mikio815 (pagination_token cursors, 8 pages each).
- Telegram incremental t.me/s/defendor_eng (2464–2467) + dailybountywriteup (15050); pending writeup batch via Medium RSS + Wayback.
- CVE: cvelistV5 delta+full, NVD lastMod, KEV (+2 → 1828), GHSA/OSV rebuild, kernel CNA, ZDI/P0 check (no new P0/ZDI).
- H1 GraphQL disclosed_at window 2026-12-14..16 (+3: Basecamp MagicYUV/OpenEXR FFmpeg heap overflows #3934748/#3935469, H1 Mermaid stored XSS #4266784).
- Project GHSA advisories (unauth API) — 0 new since Oct 2026 cutoff.
- Linked writeups: PortSwigger "Pwned as intended", irsdl NemesIIS gist, OpenAI dynamic weird-machine programming, HEIF Heist, depi Trivy blast radius, zkSecurity PQ tracker, Immunefi Polyester, BlockSec quantum Bitcoin.

## 2026-12-15 (Africa/Lagos)

- X full-archive search of watched researchers since 2026-12-14T03:00Z; timeline backfill @SLCyberSec + @mikio815 (pagination_token cursors).
- Telegram incremental t.me/s/defendor_eng + dailybountywriteup; pending writeup batch (~220).
- CVE: cvelistV5 delta+full, NVD lastMod, KEV, GHSA/OSV rebuild, kernel CNA, ZDI/P0 check (no new).
- H1 GraphQL disclosed_at window 2026-12-13..15 (0 new).
- Project GHSA advisories (unauth API) — 0 new since Oct 2026.
- Linked writeups: Endor Labs Docker Sandboxes, irsdl CVE-2026-105519 gist, BB Arena DeepSeek pages, mdpsec.com/security-test.

## Daily update — 25 November 2026 (Africa/Lagos)

- X public reads via the `x` MCP (search_posts_all / get_posts_by_ids); no likes, reposts, replies or follows. Telegram previews t.me/s/defendor_eng and t.me/s/dailybountywriteup. Medium writeups fetched from authors' public RSS feeds (medium.com/feed/@user, user.medium.com/feed); Medium/infosecwriteups HTML pages still return 403 and Wayback was unreachable. Failed: huntdeck.io (403), two Medium URLs (404), X Article URL for the b612 post (404 outside the API; text taken from the API's article field). Project advisories (Zcash, Ethereum, Solana) and mdpsec.com checked: nothing new.

## Daily update — 17 November 2026 (Africa/Lagos)

- **X:** Full-archive search of all watched handles since the 16 Nov run. **213** new posts ingested into `store.json` / `data/x_posts.jsonl`; new security-relevant verbatim files + analysis (mdp_sec ×7: $1,500 Bugcrowd composite-key IDOR in an AI support bot, DeepSeek V4.1 Flash 13-provider benchmark + speed/solve thread, exposed llama.cpp-with-tools = RCE, Optimizely supply-chain malware/SRI note, MCP "call three", HuntDeck open-source; plus Rhynorater OAuth android-app:// ATO (quoting @rgjny_), 0xriptide Safe/Zodiac Roles $6.4M drain, pcaversaccio EIP-8037/8038 gas invariants, S1r1u5_ FBI ARTEX flash + Anthropic/OpenAI payouts, Assass1nmarcos $2,789 PII + $3,000 SSRF, Swartz068 Mercedes-Benz, NahamSec, DevDacian, immunefi $11.8M Solana). Backfill pass 6 continued: cursors n6a (DONE), n6b (DONE), n6c (OPEN), n6e (OPEN), **+905** new archive posts (ARCHIVE → 17,798).
- **Telegram:** @defendor_eng +4 (ids 2350–2353: CHAIN Polygon staking reward-checkpoint mint ~37.98M, Lighter suspected $10.4M exploit, Gnosis Safe Zodiac Roles $6.45M drain, MORE DeFi Flow EVM e-mode self-liquidation ~$308k); @dailybountywriteup +1 (id 14986). Writeups fetched today: defendor +48 backlog (0 pending); dailybounty +86 (8 new-msg, 35 retry, 43 via Medium RSS mirror) → 10,842 still pending.
- **HackerOne:** +1 disclosed — [#4199917](hackerone/reports/2026/4199917.md) curl SFTP/SCP connection reuse ignores the per-transfer host-key pin (`ssh_config_matches()` compares only key filenames; CVE-2023-27538 class). H1 inventory 12,759. `harness/findings.jsonl` +600 H1 + 9 manual entries.
- **CVE:** cvelistV5 delta since the 16 Nov cut — **396 new / 1,798 updated** (top vendors Microsoft, WordPress, Apache, Fortinet, Intel, GitLab, Samsung); total 426,270. NVD lastMod delta → 426,319. KEV unchanged. GHSA 37,810 → 37,854 (+44). OSV unchanged (23,843). ZDI stable at 17,417 (fixed stale `cve_state` count 17,361 → 17,417). Google Project Zero blog_posts corrected to 258 (excludes `0day.md`; last_post_file `2026_11_disclosure-policy.md`). Exploit-DB / kernel CNA refreshed.
- **Projects:** No new Zcash/Ethereum/Solana advisories beyond the CVE/GHSA/OSV streams. @mdp_sec site unchanged (591/150/267), still no public disclosures; H1 hacktivity 18 entries, 0 disclosed. Crypto/DeFi incidents captured via Telegram writeups (Safe/Zodiac Roles, CHAIN mint, Lighter, MORE DeFi).
- **New researchers:** +1 — [`researchers/pcaversaccio.md`](researchers/pcaversaccio.md) (Vyper core / EVM smart-contract security; gas-invariant research).
- **Harness:** new [`harness/bug-classes/2026-11-17-ai-tool-idor-oauth-scheme-roles-module.md`](harness/bug-classes/2026-11-17-ai-tool-idor-oauth-scheme-roles-module.md) (6 check-specs) with pointers from idor-bola, oauth, smart-contract, mev, crypto-primitives.
- **Failures:** thedefiant.io 403 (Safe drain writeup partial — no Wayback snapshot, jina blocked 401); OpenAI blog direct 403 (retrieved via WebFetch); some Telegram backlog fetches failed (219 cumulative defendor / 1,100 dailybounty). No invented content.

## Daily update — 16 November 2026 (Africa/Lagos)

- **X:** Full-archive search of all watched handles since the 15 Nov run. **112** new posts ingested into `store.json` / `data/x_posts.jsonl`; 16 new security-relevant verbatim files + 2 regenerated (mdp_sec ×9: MCP presence-only bearer auth bypass $5k, unauthenticated file API, open data server (dupe), perk-mint logic, DeepSeek 0-refusals harness note, HuntDeck, Lovable; plus Swartz068, naresh_1337 (Immunefi High confirmed), saxenism, zksecurityXYZ Collision Atlas, Neodyme, usmannk, KeiZo_Zo). 32 posts refetched by id to recover entities/conversation ids. Backfill pass 6: cursors n6a–n6e, **+605** new archive posts (ARCHIVE 15,856 → 16,679); n6d closed DONE (low yield).
- **Telegram:** @defendor_eng +4 (ids 2346–2349: $1.2B DOJ seizure, FBI FaceStealer warning, WillPapper five years of formal verification, Proxima 5,324 SOL loss via SigNoz-exposed private keys); @dailybountywriteup +1 (id 14985). Writeups: defendor +74 (1 new-msg + 73 backlog incl. 3 via Medium RSS mirror, 3 x.com posts via X API) → 246 fetched / 190 failed / 77 pending; dailybounty +168 (9 new-msg, 91 backlog, 68 retry; 76 via Medium RSS mirror) → 933 fetched / 1,133 failed / 10,842 pending.
- **HackerOne:** +3 disclosed — [#3966160](hackerone/reports/2026/3966160.md) Arc RPC node termination via custom JS tracer (Boa) DoS; [#4059744](hackerone/reports/2026/4059744.md) Weblate anonymous API rate-limit bypass via X-Forwarded-For; [#4117330](hackerone/reports/2026/4117330.md) Weblate anonymous suggestion IP exposure via Change API. `harness/findings.jsonl` +600 H1 + 6 manual entries.
- **CVE:** cvelistV5 delta since 2026-11-15T03:15:17Z — **106 new / 15 updated**; NVD lastMod delta 110 new / 11 updated; KEV unchanged; GHSA unchanged (37,810); OSV +42 (23,843); ZDI +56 advisories (17,417 total); Google Project Zero +1 ([disclosure-policy post](cves/google-project-zero/blog/2026_11_disclosure-policy.md)); Exploit-DB / kernel CNA no change.
- **Projects:** No new Zcash/Ethereum/Solana advisories beyond the CVE/GHSA/OSV streams. [zkSecurity Collision Atlas](writeups/zksecurityXYZ/collision-atlas-2026-11-16.md) saved (123 hash pairs, 15 full breaks). mdpsec.com refreshed — still no public disclosures; H1 hacktivity count 15 → 17.
- **New researchers:** none added (candidate search found no account with multiple verified finds). `researchers/Neodyme.md` index created for an already-watched handle.
- **Harness:** new [`harness/bug-classes/2026-11-16-mcp-open-data-rpc-tracer-logs.md`](harness/bug-classes/2026-11-16-mcp-open-data-rpc-tracer-logs.md) (7 check-specs) with pointers from auth-bypass, blockchain-client, business-logic, crypto-primitives, idor-bola, tee-attestation.

## Daily update — 15 November 2026 (Africa/Lagos)

- **X:** Full-archive search of 89 watched handles since 2026-11-14T05:46:20Z. ~93 new posts ingested into `store.json` / `data/x_posts.jsonl`; 27 security-relevant verbatim files written under `posts/` (heavy @mdp_sec day: guest-upload RCE, widget-config XSS, sequential-IDOR SSN, mobile hardcoded key; plus AI-harness methodology). ARCHIVEs regenerated. Backfill: pass-5 cursors remain DONE; `iguardz` has 0 tweets; `GuidoVranken` full-archive search returned 0 (account has tweets but none indexed to search).
- **Telegram:** @defendor_eng +4 (ids 2342–2345; Pool Party $215K position-edit drain, Centrifuge V3.3 cross-pool manager, Cantina attack-cost note); @dailybountywriteup +1 (id 14984). Writeup backlog: +60 defendor fetches this run; substantial dailybounty H1 `.json` batch (reconcile after hung fetch killed).
- **HackerOne:** +1 disclosed — [#4081135](hackerone/reports/2026/4081135.md) Weblate critical privilege escalation via unfiltered role restoration in project backup import (reporter zukosdead).
- **CVE:** cvelistV5 delta 2026-11-14 0600Z→2026-11-15 0500Z — **75 new / 24 updated** (records 425768; max_dateUpdated 2026-11-15T03:15:17Z). KEV catalogVersion unchanged 2026.11.13. GHSA reviewed: 0 modified since 2026-11-14T00:37:03Z. NVD enrichment shards updated for touched years.
- **Projects:** No new Zcash/Ethereum/Solana advisories beyond CVE/GHSA stream. zkSecurity newsletter saved under `writeups/zksecurityXYZ/newsletter-2026-11-14.md`. mdpsec.com still has no public report listing.

## X user lookups

| Handle | User id | Account created (UTC as returned) | Notes |
| --- | --- | --- | --- |
| Assass1nmarcos | 1021768127896477696 | 2018-07-24 | |
| RootxRavi | 1578337507355131904 | 2022-10-07 | |
| krishnsec | 1367090101981913090 | 2021-03-03 | |
| Suryesh_92 | 1761704057029226497 | 2024-02-25 | |
| SuyashS91823422 | 1406634200157999107 | 2021-06-20 | |
| Swartz068 | 1787485777259040768 | 2024-05-06 | |
| iguardz | 202705552 | 2010-10-14 | 0 tweets; default profile |
| bluethroat_labs | 1975856622380453888 | 2025-10-08 | |
| Kiki_developer | 1545461069568622593 | 2022-07-08 | |
| Piki_eth | 1565300610504613888 | 2022-09-01 | |
| infinitelogins | 1197730077078720512 | 2019-11-22 | |
| naresh_1337 | 2027589186451345412 | 2026-02-28 | |
| 0xvivekd | 1583325920768585728 | 2022-10-21 | |
| brandon_shi | 2656191451 | 2014-07-18 | |
| KeiZo_Zo | 1572286047249104898 | 2022-09-20 | |
| csanuragjain | 185382495 | 2010-08-31 | |
| lonelysloth_sec | 1735770300766183424 | 2023-12-15 | |
| GuplerSaxanoid | 1657888651 | 2013-08-09 | |
| al_f4lc0n | 1864143484514652164 | 2024-12-04 | |
| saxenism | 1199306572083519488 | 2019-11-26 | Bluethroat founder; profile only |
| ipwning | 1101876971758247944 | 2019-03-02 | Profile only; first-paid $150k shoutout, not given a full file |

## Seed posts fetched by id

| URL | Published (WAT) | Author | Why consulted |
| --- | --- | --- | --- |
| https://x.com/Assass1nmarcos/status/2110759502081675582 | 2026-10-15 16:47 | Assass1nmarcos | $12,500 H1 claim |
| https://x.com/RootxRavi/status/2114368791408947313 | 2026-10-25 15:49 | RootxRavi | $10k Bugcrowd P1 with krishnsec |
| https://x.com/Suryesh_92/status/2117598354641482125 | 2026-11-03 13:42 | Suryesh_92 | Thick-client finding accepted |
| https://x.com/SuyashS91823422/status/2115710027713360150 | 2026-10-29 08:39 | SuyashS91823422 | 30+ Bugcrowd triages, H1 comeback |
| https://x.com/Swartz068/status/2110728116180226209 | 2026-10-15 14:42 | Swartz068 | 11 triages on one target |
| https://x.com/immunefi/status/2112203877881991543 | 2026-10-19 16:27 | immunefi | iguardz $20k critical |
| https://x.com/immunefi/status/2115411377557062016 | 2026-10-28 12:52 | immunefi | bluethroat_labs $50k critical |
| https://x.com/Piki_eth/status/2115783655092277530 | 2026-10-29 13:31 | Piki_eth | Bridged-funds HackenProof triage |
| https://x.com/infinitelogins/status/2112170733228966180 | 2026-10-19 14:15 | infinitelogins | Disclosed weekly issue |

## X searches (past-year keyword searches unless noted)

- `from:Assass1nmarcos (bounty OR triaged OR writeup OR disclosed OR vulnerability OR HackerOne OR rewarded OR finding OR report) -is:retweet` since 2025-11-11 — 13 posts, more pages exist
- `from:RootxRavi (bounty OR triaged OR writeup OR P1 OR Bugcrowd OR rewarded OR finding OR report OR disclosed) -is:retweet` — 25 posts, more pages exist
- `from:krishnsec (…)` — 24 posts, more pages exist
- `from:Suryesh_92 (… thick OR client OR RCE …)` — 18 posts, more pages exist
- `from:SuyashS91823422 (…)` — 18 posts, more pages exist
- `from:Swartz068 (…)` — 19 posts, more pages exist
- `from:bluethroat_labs (…)` — 22 posts, more pages exist
- `from:Kiki_developer (…)` — 8 posts, more pages exist
- `from:Piki_eth (…)` — 23 posts, more pages exist
- `from:infinitelogins (Disclosed OR writeup OR bounty OR disclosed) -is:retweet` — 23 posts, more pages exist
- `from:immunefi (earned OR bounty OR congratulat OR "security researcher" OR "security team" OR leaderboard) -is:retweet` — 25 posts (relevancy)
- `("I found" OR writeup OR "how I found" OR "root cause") (bounty OR "$" OR disclosed) (hackerone OR bugcrowd OR immunefi OR hackenproof) -is:retweet lang:en` — 25 posts
- `iguardz (immunefi OR bounty OR critical OR vulnerability)` since 2025-04-01 — mostly RTs of the official post
- `get_users_posts` on Kiki_developer since 2024-11-11 — 25 posts (timeline, not keyword-filtered)
- `from:0xvivekd (bounty OR immunefi OR writeup OR critical OR methodology OR finding OR report) -is:retweet`
- `(from:csanuragjain OR from:naresh_1337 OR from:GuplerSaxanoid OR from:lonelysloth_sec OR from:al_f4lc0n OR from:brandon_shi OR from:KeiZo_Zo) (bounty OR writeup OR critical OR immunefi OR hackerone OR vulnerability OR finding) -is:retweet` since 2025-01-01

Posts cited in researcher files were drawn from those result sets (and from `get_posts_by_ids` for Harley's long writeups). Not every matching reply ("thanks bro") is listed again below; the researcher files cite the ones that carried facts.

## Additional X posts cited in the files

### Assass1nmarcos
- https://x.com/Assass1nmarcos/status/2112550747087024581 — 2026-10-20 15:25 WAT — self-described fake $6,421 screenshot
- https://x.com/Assass1nmarcos/status/2111534424198451434 — 2026-10-17 "comeback" comment
- https://x.com/Assass1nmarcos/status/2109728544893120639 — $6,000 H1
- https://x.com/Assass1nmarcos/status/2109726553705959685 — $7,200 H1
- https://x.com/Assass1nmarcos/status/2106068361662922971 — $8,000 BC + $4,950 H1
- https://x.com/Assass1nmarcos/status/2105768256917389365 — $10,000 H1
- https://x.com/Assass1nmarcos/status/2038648576335884461 — $5,000 H1
- https://x.com/Assass1nmarcos/status/2074871162035986895 — disputed P1 BOLA triage

### RootxRavi / krishnsec
- https://x.com/RootxRavi/status/2116477287554232616 — $10,250 H1
- https://x.com/RootxRavi/status/2107491994331423053 — $1,500 H1
- https://x.com/RootxRavi/status/2088272412072902705 — $4,500 H1
- https://x.com/RootxRavi/status/2087876415006085516 — $1,500 H1
- https://x.com/RootxRavi/status/2086836477095469280 — $2,500 H1
- https://x.com/RootxRavi/status/2084992157388345591 — Bugcrowd Top 100
- https://x.com/RootxRavi/status/2083510058093326602 — India #4 July
- https://x.com/RootxRavi/status/2072261644709986608 — India #2 June
- https://x.com/RootxRavi/status/2066959135414055188 — tooling / laptop
- https://x.com/krishnsec/status/2116965015777628269 — P1 model extraction class
- https://x.com/krishnsec/status/2114270259687661611 — "harness" comment
- https://x.com/krishnsec/status/2109886780657029303 — 69% accuracy
- https://x.com/krishnsec/status/2107784924162093528 — 20k BC reputation
- https://x.com/krishnsec/status/2106984299560124675 — Sep #1
- https://x.com/krishnsec/status/2102006855241482637 — 19k reputation
- https://x.com/krishnsec/status/2100479403478417659 — Aug #1
- https://x.com/krishnsec/status/2100141425983881443 — Top 3 P1 warrior
- https://x.com/krishnsec/status/2089703314653089816 — 18k reputation
- https://x.com/krishnsec/status/2087905595471139144 — Top 15 all-time
- https://x.com/krishnsec/status/2088675304198078711 — skill vs one-bug
- https://x.com/krishnsec/status/2090784263096680870 — 4x P1/P2 bonus

### Suryesh_92
- https://x.com/Suryesh_92/status/2097690285799313440 — thick-client RCE tally
- https://x.com/Suryesh_92/status/2097850230930862237 — source-code analysis comment
- https://x.com/Suryesh_92/status/2080593128982188513 — program paused
- https://x.com/Suryesh_92/status/2071781463767580756 — another bounty
- https://x.com/Suryesh_92/status/2069043943640301896 — first thick-client RCE
- https://x.com/Suryesh_92/status/2018672994436948257 — 2FA bypass
- https://x.com/Suryesh_92/status/2016865602749813209 — BAC
- https://x.com/Suryesh_92/status/2014855434696597734 — upload stored XSS / double MIME
- https://x.com/Suryesh_92/status/2013636881272184929 — bounty increase 3500 CHF
- https://x.com/Suryesh_92/status/2013196581994946685 — 1500 CHF

### SuyashS91823422
- https://x.com/SuyashS91823422/status/2117667516780777854 — $4,500
- https://x.com/SuyashS91823422/status/2118048829715148801 — $2,300 / 3 submissions
- https://x.com/SuyashS91823422/status/2118419045682926068 — top 1000
- https://x.com/SuyashS91823422/status/2119839963034669357 — $2,225
- https://x.com/SuyashS91823422/status/2120089891610476947 — fast triage
- https://x.com/SuyashS91823422/status/2120398564870549635 — bounty in 8 hours

### Swartz068
- https://x.com/Swartz068/status/2117931096726016043 — Wayback JS secrets tip
- https://x.com/Swartz068/status/2117202589918114241 — Wayback JWT tip
- https://x.com/Swartz068/status/2117294264254435641 — $100
- https://x.com/Swartz068/status/2116525685305139421 — P3 to P2
- https://x.com/Swartz068/status/2108307317322379620 — 10 triages one program
- https://x.com/Swartz068/status/2104893407655305597 — 9 of 10 on one program
- https://x.com/Swartz068/status/2098076274497626251 — another triage
- https://x.com/Swartz068/status/2091854507970081180 — 2× duplicate
- https://x.com/Swartz068/status/2110996965148266599 — wildcard programs
- https://x.com/Swartz068/status/2110784539757015170 — manual testing / $0 so far
- https://x.com/Swartz068/status/2112591482884628659 — Meta program complaint

### bluethroat_labs
- https://x.com/bluethroat_labs/status/2119050683840438658 — $10k quorum disagreement
- https://x.com/bluethroat_labs/status/2119030716373832154 — 4th on Immunefi leaderboard
- https://x.com/bluethroat_labs/status/2108575109535433161 — bounty #11 crit→high
- https://x.com/bluethroat_labs/status/2107490499305124027 — bounty #10 determinism
- https://x.com/bluethroat_labs/status/2105581456550461936 — bounty #9 high
- plus earlier 2026 confirmed-finding posts linked in the researcher file

### Kiki_developer
- https://x.com/Kiki_developer/status/2016898778209669412 — Immunefi medium paid
- https://x.com/Kiki_developer/status/2017310553140826310 — "best bounty experience"
- https://x.com/Kiki_developer/status/2016925457271361718 — leftover privileged contract
- https://x.com/Kiki_developer/status/2017472477165945231 — "just a medium"

### Piki_eth
- https://x.com/Piki_eth/status/2119348331537396059 — triage in 30 minutes
- https://x.com/Piki_eth/status/2119008635946930555 — another critical triaged
- https://x.com/Piki_eth/status/2114761602025304105 — SSRF + DeepSeek
- https://x.com/Piki_eth/status/2104614940502094068 — $1,500
- https://x.com/Piki_eth/status/2102267347876909515 — $1,000
- https://x.com/Piki_eth/status/2094848073256333483 — private invite after critical
- https://x.com/Piki_eth/status/2094790419410567631 — paid
- https://x.com/Piki_eth/status/2093217981732171978 — local Qwen DoS, reputation gate
- https://x.com/Piki_eth/status/2103571947573686427 — DEX ghosting allegation

### infinitelogins (full text pulled)
- https://x.com/infinitelogins/status/2117981403161764138 — $5k ATO writeup
- https://x.com/infinitelogins/status/2116236446147240443 — recon database tip
- https://x.com/infinitelogins/status/2115429533738262954 — $5k priv-esc writeup
- https://x.com/infinitelogins/status/2110355630133322159 — $4k SQLi writeup
- https://x.com/infinitelogins/status/2108181015885685018 — $10k auth-bypass writeup
- https://x.com/infinitelogins/status/2073099379712671799 — top 5 US quarter
- https://x.com/infinitelogins/status/2043552103076094169 — top 60 / top 5 US 90 days
- https://x.com/infinitelogins/status/2053257780895920586 — first BB SQLi
- https://x.com/infinitelogins/status/2054931668570685494 — max crit paid
- https://x.com/infinitelogins/status/2025934052759367834 — HacktronAI / Antigravity (other people's bug)
- https://x.com/infinitelogins/status/2024484231062114553 — spaceraccoon patchdiff

### Immunefi shoutouts used for new researchers
- https://x.com/immunefi/status/2103156012798869539 — brandon_shi $50k
- https://x.com/immunefi/status/2114677302378565786 — naresh_1337 $25k
- https://x.com/immunefi/status/2102010814442181024 — 0xvivekd $323k / 16 reports
- https://x.com/immunefi/status/2066898721523028465 — 0xvivekd $1.07M in 2026
- https://x.com/immunefi/status/2117965345550172382 — KeiZo_Zo $33k
- https://x.com/immunefi/status/2075603795606675920 — csanuragjain $18k
- https://x.com/immunefi/status/2109982938578522400 — GuplerSaxanoid $30k (truncated text)
- Other Immunefi posts in the relevancy search (ipwning, ily2, broon, etc.) were read for discovery only

### 0xvivekd, naresh_1337, lonelysloth_sec, al_f4lc0n, KeiZo_Zo
- Listed and dated in their researcher files (paid/confirmed share cards, Quantus MVF, ZK methodology, Injective thread, 30 Immunefi reports)

## Web pages and writeups

| URL | What it contributed |
| --- | --- |
| https://hackerone.com/assassin_marcos?type=user | 148 vulns, rank, streak |
| https://adityasec.in/ and https://adityasec.in/about | Identity, HoF list, role |
| https://assassin-marcos.medium.com/ | Index of writeups |
| https://assassin-marcos.medium.com/5k-misconfigured-reset-password-that-leads-to-account-takeover-no-user-interaction-ato-e6a36b8ef183 | $5k ATO writeup |
| https://assassin-marcos.medium.com/dont-underestimates-the-errors-they-can-provide-good-bounty-d437ecca6596 | $200 path-disclosure writeup |
| https://www.bugbountydirectory.com/blogs/breaking-the-barrier-admin-panel-takeover-worth-3500 | $3,500 admin-takeover writeup (republish of Medium) |
| https://hackwithsuryesh.netlify.app/ | Blog home (linked from bio) |
| https://hackwithsuryesh.medium.com/ | Writeup index |
| https://hackwithsuryesh.medium.com/algolia-api-key-exploitation-leads-to-1000-bounty-p2-on-private-program-2e147f052ff0 | Algolia key writeup |
| https://hackwithsuryesh.medium.com/how-i-chained-rce-via-dependencies-to-lfi-348315aa17e8 | Dependency-confusion writeup |
| https://hackwithsuryesh.medium.com/rxss-csti-in-search-field-via-polygot-payload-65ca1a8be8ba | XSS + CSTI writeup |
| LinkedIn posts by Dhananjay Kumar Suryesh (Jun/Sep/Nov 2026 thick-client announcements) | Confirmed name; no extra technical detail |
| https://immunefi.com/profile/IGUARDZ/ | $63,280, 7 reports, member since 29 Apr 2026 |
| https://immunefi.com/pledge/IGUARDZ/ | Pledge page rank snapshot |
| Immunefi LinkedIn cross-posts for iguardz and bluethroat $50k | Corroboration; iguardz report-count wording differed (5 vs 6) |
| https://bluethroatlabs.com/ | Firm focus, scoreboard teaser |
| https://phala.com/posts/dstack-security-update-attestation-pipeline-hardening | dstack findings 1–7, timeline, credits |
| https://www.linkedin.com/posts/bluethroat-labs_56-trusted-execution-over-an-unsafe-transport-activity-7447638926099685376-GKd6 | Stale-collateral / TLS explainer |
| https://github.com/devNamedKiki/Audits and raw README | Audit/bounty tables |
| https://raw.githubusercontent.com/devNamedKiki/Audits/main/Bounties/013.md | Liquidation-threshold writeup |
| https://raw.githubusercontent.com/devNamedKiki/Audits/main/Bounties/016.md | Critical title only, writeup pending |
## 2026-12-24 (Africa/Lagos)
- **X daily sweep:** +319 raw posts (+273 new root files, 12 updated threads across 17 active watched authors) + 4 linked writeups saved verbatim (`writeups/trailofbits/2026-12-23-cryptogrep-pqc-migration.md`, `writeups/SLCyberSec/2026-12-23-nemesiis-cve-2026-142748.md`, `writeups/mdp_sec/2026-12-24-blackboxarena-deepseek-v4-1-flash-providers.md`, `writeups/mdp_sec/2026-12-24-blackboxarena-environments.md`). Key highlights: Trail of Bits Cryptogrep (9 languages / 26 crypto libs), @infinitelogins GLM 5.4 DELETE-hook bypass & shared-DB note poisoning, @mdp_sec out-of-container verifiers with rotating proofs & secure twins + append-only prompt-cache prefixing, @DevDacian refusal auto-downgrade chain, @pcaversaccio EIP-7851/8141 exit-authority invariant, @SLCyberSec NemesIIS (CVE-2026-142748).
- **X backfill:** cursor `t25` (`lonelysloth_sec` / `mdp_sec`) **DONE** (+48 raw posts across 4 pages to `2026-11-22T04:53:55Z`, all already on disk).
- **Telegram:** +5 new messages (`defendor_eng` +4: 2496–2499; `dailybountywriteup` +1: 15058), +208 writeups fetched total (6 from new messages + 202 from pending queue), pending reduced 4,687 -> 4,320.
- **HackerOne:** +5 disclosed reports (total 12,882): #4195623 (Critical 9.3 WordPress Secrets API hard-coded key), #4084798 (Medium MariaDB SQLi), #4124927, #4029778, #3604109 (Medium Nextcloud).
- **CVEs & Advisories:** cvelistV5 +656 (453,553), NVD +657 (453,553), CISA KEV +4 (1,867: Quantum CatDV CVE-2026-156441 / CVE-2026-156442, Movable Type CVE-2026-125615 / CVE-2026-144980), GHSA +48 (38,877), OSV +8 (24,544), Linux kernel CNA +1 (22,257); Exploit-DB 47,182 (3 upstream reclassifications fixed), Project Zero 261, ZDI 17,693, repo advisories 98/75/73, project advisories 0 new. State verified: 0 mismatches.
- **Marius du Preez (@mdp_sec):** mdpsec.com counters 760 reports / 160 critical / 370 high; no newly published public report pages.

## 2026-12-25 (Africa/Lagos)
- **X daily sweep:** +237 raw IDs (+211 new root files, 10 updated threads across 17 active watched authors) + 6 linked writeups saved verbatim (`writeups/S1r1u5_/2026-12-24-debian-anacron-backdoor-oss-security.md`, `writeups/kobigurk/2026-12-24-matthew-green-requiem-for-cryptography-research.md`, `writeups/immunefi/2026-12-24-paxos-labs-immunefi-program.md`, `writeups/kobigurk/2026-12-24-zk-podcast-423-2026-recap.md`, `writeups/mdp_sec/2026-12-25-bb-arena-claude-mythos-5-2-high.md`, `writeups/mdp_sec/2026-12-25-bb-arena-deepseek-v4-1-flash-providers.md`). Key highlights: Debian anacron hash-gated supply-chain LPE backdoor (@S1r1u5_), Anthropic Managed Agents cross-agent isolation, Immunefi $49,988 mint/burn + Paxos Labs $500K, DevDacian Opus 5.6/Neon model routing, zseano 43 Crits/51 Highs, KeiZo_Zo Immunefi fee-recovery playbook, kobigurk Lean/ZK notes.
- **X backfill:** `tl_skydev0h` **DONE** (+169 new); `tl_depi` **DONE** (+5 new); `bf_low_261225` **OPEN** (+237 new to 2022-04-25). Total **+411** new root files. Store posts: 40,741.
- **Telegram:** +5 new messages (`defendor_eng` +4: 2500–2503 → 2,264; `dailybountywriteup` +1: 15059 → 15,047); +154 writeups fetched today (1 `defendor_eng` + 153 `dailybountywriteup` incl. 140 Wayback); `dailybountywriteup` pending 4,320 → **4,100**; `defendor_eng` pending 0. Notable writeups: Dropbox $27K URL-parser SSRF, Next.js Server Actions auth bypass, PlayStation Now RCE, GitLab $12K project-template priv-esc, Lean 4 formal verification.
- **HackerOne:** +2 disclosed reports (total **12,884**): #4130845 (High 8.8 DuckDuckGo Android pending-navigation bridge confusion Privacy Pro ATO), #3682095 (Medium 5.3 Coinmate OTP/IDV direct-API bypass, $50).
- **CVEs & Advisories:** cvelistV5 +301 (453,854), NVD +304 (453,857), CISA KEV +0 (1,867), GHSA +0 (38,877), OSV +0 (24,544), Linux kernel CNA +0 (22,257); Exploit-DB 47,182, Project Zero 261, ZDI 17,693, repo advisories 98/75/73, project advisories 0 new. Notable: Argo CD RCE CVE-2026-159564/159562, Lookyloo LFI CVE-2026-159278, LacusCore SSRF CVE-2026-159263, facileManager SQLi CVE-2026-159443 (10.0), Dokploy RCE CVE-2026-159640. State verified: 0 mismatches.
- **Marius du Preez (@mdp_sec):** 0 new public disclosures on mdpsec.com / blackboxarena.ai (CSRF nonce / free lab slot churn only).
- **New researchers:** none.
- **Harness & indexes updated:** `harness/2026-12-25-anacron-backdoor-webview-bridge-otp-api-bypass-argo-lookyloo-ssrf.md`, `techniques.md`, `INDEX.md`, `README.md`, `data/backfill_status.md`, and researcher profiles (`S1r1u5_.md`, `immunefi.md`, `DevDacian.md`, `zseano.md`, `mdp_sec.md`, `kobigurk.md`, `KeiZo_Zo.md`, `Piki_eth.md`, `infinitelogins.md`, `RootxRavi.md`).

