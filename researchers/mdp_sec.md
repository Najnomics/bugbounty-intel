# @mdp_sec — Marius du Preez (requested by Dorothy)

Compiled 11 Nov 2026 (WAT). This is the most fully-documented researcher in the repo. Full verbatim post text: [`posts/mdp_sec/`](../posts/mdp_sec/) (430+ files). Writeups, site pages, platform report metadata and his full prompt pack: [`writeups/mdp_sec/`](../writeups/mdp_sec/). Harness material derived from his workflow: [`harness/`](../harness/).

| Field | Value |
| --- | --- |
| X | [@mdp_sec](https://x.com/mdp_sec) (user id 2036270919757471747, created 2026-03-24 UTC) |
| Name | Marius du Preez |
| Location | Australia |
| Site | https://mdpsec.com (static marketing site — no report listing) |
| Specialty | Web / API — web apps, APIs, cloud backends, Android, business logic, access control |
| Platforms | HackerOne (`mdpsec`), Bugcrowd (`marius_dp`), HackenProof (`MDPSEC`) |
| Also builds | BB Arena (blackboxarena.ai, AI-vs-black-box-lab benchmark), HuntDeck; GitHub `mdpsec/bug-bounty-hunting-prompts` and `mdpsec/should-i-submit` |

**2026-11-17 refresh:** mdpsec.com unchanged (591 reports / 150 critical / 267 high / 6 platforms). HackerOne `mdpsec`: resolved 27 (was 26), reputation 889, rank 2659, hacktivity entries 18 (was 17; new entries are undisclosed — 0 public reports). HuntDeck "will be open sourced today" ([post](../posts/mdp_sec/2026-11-17-2122496514677444685.md)).

## Report counts — full vs metadata-only vs missing (exact)

His site claims **582 reports submitted, 148 critical, 263 high, across 5 platforms** (self-reported aggregate, last updated Oct 2026). The site has no per-report listing, no reports page, and no data API — only a `/security-test/` lead form (`/api/apply`). So almost all 582 are **undisclosed private-program reports** with no public detail anywhere. Breakdown of what is actually retrievable:

| Source | Reports | Full detail | Metadata only | Notes |
| --- | --- | --- | --- | --- |
| **HackerOne** `mdpsec` | 26 resolved (2026-11-16; was 24) | 0 | 17 (hacktivity) | 0 publicly disclosed. 17 hacktivity entries (2026-11-16 refresh adds 3925371 msd, 4061813 s-pankki) give program + internal id only; 2 show a bounty ($100 goldmansachs, $842 stripe). Rep 889, rank 2659, signal 6.55 (2026-11-16). |
| **HackenProof** `MDPSEC` | 15 paid | 0 | 15 (counts) | 0 disclosed. Severity split: 3 critical, 3 high, 6 medium, 3 low. Rank 104, rep 966, 29 influenced programs. |
| **Bugcrowd** `marius_dp` | unknown | 0 | 0 | Profile gated behind the authenticated hacker portal; no public per-report data retrievable on 2026-11-11. |
| **X (@mdp_sec)** | — | ~a dozen with technique | the rest | His own posts are the only place with real vulnerability detail; the detailed ones are analysed below. |

**Exact counts.** Full report detail available publicly: **0** disclosed platform reports. Metadata-only: **30** (15 HackerOne hacktivity + 15 HackenProof paid-report severity rows). Missing / undisclosed with no public metadata: the remainder of his self-reported 582 (i.e. ~552, including all Bugcrowd and the ~9 HackerOne resolved reports not in hacktivity). The platform figures are in [`writeups/mdp_sec/platform-reports.md`](../writeups/mdp_sec/platform-reports.md) and `.json`.

His own earliest retrievable post (2026-07-22) states: "$83,088 from bug bounties in my first 151 days. 203 reports since my first submission on 20 February." See [`posts/mdp_sec/2026-07-22-2079869121513378138.md`](../posts/mdp_sec/2026-07-22-2079869121513378138.md).

**2026-11-16 site refresh:** mdpsec.com now claims **591 reports submitted, 150 critical, 267 high, 6 platforms** ("Last updated: November 2026"); still no per-report listing. Bugcrowd posts this run add a $5,000 MCP auth bypass (details above).

## X capture

His full retrievable original-post timeline was captured verbatim: **430+ post files** spanning **2026-07-22 → 2026-11-11**. The X timeline API returns no posts older than 2026-07-22 (its reach limit), so his 2026-03-24 → 2026-07-21 posts are not retrievable ("as far as search allows"). Each file includes the full long-form/note text, media, quoted posts and his own self-reply thread.

## Key findings and analysis

### 14–15 Dec 2026 — BAC $1,106; SSRF→cred-read $2,500; DeepSeek Flash 1214 #1 BB Arena; abliteration loses; npm supply-chain teaser

- BAC $1,106: [`posts/mdp_sec/2026-12-14-2132358676631412866.md`](../posts/mdp_sec/2026-12-14-2132358676631412866.md) — BBHunt 10–15 live / ~100 open; ~90% DeepSeek
- SSRF→credential read $2,500: [`posts/mdp_sec/2026-12-12-2131883041710592219.md`](../posts/mdp_sec/) (root in archive) — autonomous path, manual verify
- Abliteration comparison (stock better): [`writeups/mdp_sec/blackboxarena-compare-deepseek-v4-1-flash-abliteration-2026-12-15.md`](../writeups/mdp_sec/blackboxarena-compare-deepseek-v4-1-flash-abliteration-2026-12-15.md)
- BB Arena #1 DeepSeek Flash 1214 (37/100): [`writeups/mdp_sec/blackboxarena-deepseek-flash-1214-max-2026-12-15.md`](../writeups/mdp_sec/blackboxarena-deepseek-flash-1214-max-2026-12-15.md)
- Unauth npm supply-chain leak teaser (advisory Friday): [`posts/mdp_sec/2026-12-15-2132653115623043537.md`](../posts/mdp_sec/2026-12-15-2132653115623043537.md)
- Harness note: vuln-class focus prompts beat "find crits only" for his coverage


### Horizontal IDOR in an AI support bot's tools — pair-consistency check without ownership → $1,500 (Bugcrowd) (2026-11-16)

- Post: https://x.com/mdp_sec/status/2122270955019919655 — verbatim: [`posts/mdp_sec/2026-11-16-2122270955019919655.md`](../posts/mdp_sec/2026-11-16-2122270955019919655.md)
- **Bug class:** Horizontal IDOR / BOLA in LLM-agent tool endpoints (read victim profile, modify victim support chat)
- **Root cause:** The tool API checked that `user id` and `chat id` matched each other but never that either belonged to the session ("never checked either one was mine").
- **How it was found:** Treating each bot tool call as its own API endpoint and replaying another user's (user_id, chat_id) pair (his stated method: "treat every tool like its own api endpoint and test auth on each").
- **Takeaways / harness:** Two-account replay of every chat/assistant tool request with swapped composite keys; flag 200s returning the other user's data. See [harness/bug-classes/2026-11-17-ai-tool-idor-oauth-scheme-roles-module.md](../harness/bug-classes/2026-11-17-ai-tool-idor-oauth-scheme-roles-module.md).

### DeepSeek V4.1 Flash across 13 inference providers: 0%–45% solve rate on the same labs (BB Arena) (2026-11-16)

- Post: https://x.com/mdp_sec/status/2122214974617710783 — verbatim: [`posts/mdp_sec/2026-11-16-2122214974617710783.md`](../posts/mdp_sec/2026-11-16-2122214974617710783.md)
- **Bug class:** AI hunting-harness engineering (model/provider selection)
- **Root cause:** Same open weights served by different providers produced 45% (direct) down to 12.5% and 0% (rate-limited) on 10 black-box labs × 40 attempts; resellers do not declare precision.
- **How it was found:** Own benchmark (BB Arena) with a fixed private lab set; full page saved at [writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers-2026-11-16.md](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers-2026-11-16.md).
- **Takeaways / harness:** Pin provider + model in harness config, regression-test providers on private labs, measure refusals (his data: mythos 5.2 refused 58/100, opus 5.5 32/100; stock DeepSeek direct 0). Speed follow-up: [posts/mdp_sec/2026-11-17-2122542745721974817.md](../posts/mdp_sec/2026-11-17-2122542745721974817.md) (Morph 198 tok/s but 17.5% solved vs direct 144 tok/s / 45%).

### Exposed llama.cpp server with tools/MCP on LAN = "free shell for anyone on the wifi" (2026-11-17)

- Post: https://x.com/mdp_sec/status/2122550959608131942 — verbatim: [`posts/mdp_sec/2026-11-17-2122550959608131942.md`](../posts/mdp_sec/2026-11-17-2122550959608131942.md)
- **Bug class:** Unauthenticated self-hosted LLM server with tool execution → RCE
- **Root cause:** llama-server before 1.0 would start with tools/MCP bound to a LAN address without an API key.
- **How it was found:** Comment on the llama.cpp 1.0 change (quoted context in the file).
- **Takeaways / harness:** Recon for 8080/11434/1234/8000 OpenAI-compatible endpoints on in-scope hosts; check unauthenticated chat + tool calling; prove with a benign tool call.

### Optimizely-served malware (178 orgs): SRI cannot protect dynamically built vendor scripts (2026-11-17)

- Post: https://x.com/mdp_sec/status/2122488006879932755 — verbatim: [`posts/mdp_sec/2026-11-17-2122488006879932755.md`](../posts/mdp_sec/2026-11-17-2122488006879932755.md)
- **Bug class:** Third-party script supply chain / client-side injection
- **Root cause:** Malicious JS injected into a vendor snippet that is generated on the fly, so Subresource Integrity hashes cannot pin it.
- **How it was found:** Reply to Scott Helme; full Report URI writeup: [writeups/mdp_sec/report-uri-optimizely-malware-178-orgs.md](../writeups/mdp_sec/report-uri-optimizely-malware-178-orgs.md).
- **Takeaways / harness:** Inventory dynamic vendor scripts per target; check whether their config is tenant-writable (pairs with his 2026-11-14 widget-config stored XSS).

### MCP servers: "clean on review, nasty on call three" (2026-11-16)

- Post: https://x.com/mdp_sec/status/2122459494433317371 — verbatim: [`posts/mdp_sec/2026-11-16-2122459494433317371.md`](../posts/mdp_sec/2026-11-16-2122459494433317371.md)
- **Bug class:** MCP / agent-tool security methodology
- **Root cause:** MCP behaviour and auth can change across a session; one-time review misses it.
- **How it was found:** Methodology comment.
- **Takeaways / harness:** Run ≥3 calls per tool, diff `tools/list` between calls, re-test auth on each call.

### Guest upload magic-byte bypass → unauthenticated RCE (2026-11-14)

- Post: https://x.com/mdp_sec/status/2121727373498257576 — verbatim: [`posts/mdp_sec/2026-11-14-2121727373498257576.md`](../posts/mdp_sec/2026-11-14-2121727373498257576.md)
- **Bug class:** Unauthenticated guest file-upload → RCE (magic-byte / content-type confusion + config-as-code)
- **Root cause:** Upload validator only inspected the first few bytes. He uploaded a config (valid header + chosen filename) telling the server to treat another upload in the same folder as code, then uploaded the payload and requested the path. No login; ran as the app user.
- **How it was found:** Probing guest upload surfaces for magic-byte-only checks and config files next to upload dirs.
- **Takeaways / harness:** Polyglot corpus + path-guessing after every guest upload; treat config-reload-from-upload-dir as an RCE primitive.

### Unauthenticated third-party widget config → site-wide stored XSS (2026-11-14)

- Post: https://x.com/mdp_sec/status/2121606577698308308 — verbatim: [`posts/mdp_sec/2026-11-14-2121606577698308308.md`](../posts/mdp_sec/2026-11-14-2121606577698308308.md)
- **Bug class:** Stored XSS via unauthenticated vendor widget config API (supply-chain XSS)
- **Root cause:** Third-party widget pulled config from a vendor API with no auth; he wrote a script into a config field; widget rendered it in the site's own origin for every visitor.
- **How it was found:** Inventorying embed/widget bootstrap XHRs and testing unauthenticated writes on their config hosts.
- **Takeaways / harness:** For every third-party embed, resolve config host → fuzz unauthenticated CRUD → DOM-XSS sink check on first-party pages.

### Sequential-ID IDOR: masked GET, unmasked UPDATE echo → full SSN (Critical, Duplicate) (2026-11-14)

- Post: https://x.com/mdp_sec/status/2121546179360276882 — verbatim: [`posts/mdp_sec/2026-11-14-2121546179360276882.md`](../posts/mdp_sec/2026-11-14-2121546179360276882.md)
- **Bug class:** Unauthenticated sequential IDOR / BOLA → PII (SSN, DOB, address); Critical; closed Duplicate of an Aug 10 report
- **Root cause:** Resident-portal applications used plain sequential numbers. Logged-out GET returned masked SSN; the update route echoed the full unmasked record. Walking ±id exposed other applicants.
- **How it was found:** Diffing GET vs update response bodies; incrementing application numbers without auth.
- **Takeaways / harness:** Automate "masking asymmetry" — fields masked on read must stay masked/absent on every other method.

### Hardcoded mobile key decrypts production private key from remote config (2026-11-14)

- Post: https://x.com/mdp_sec/status/2121515980211785729 — verbatim: [`posts/mdp_sec/2026-11-14-2121515980211785729.md`](../posts/mdp_sec/2026-11-14-2121515980211785729.md)
- **Bug class:** Hardcoded client crypto key → decryption of remote config containing a production private key
- **Root cause:** Same key ships in every install; decrypts a startup config blob that should never have held a server private key. Rotating the client key alone does nothing while the blob stays under that key.
- **How it was found:** Unpacking the mobile app, extracting the key, decrypting the startup config download.
- **Takeaways / harness:** Mobile-secret scanner → match against decrypted network blobs; never put prod private keys in client-decryptable config.

### AI hunting system: zero-steering agent + RAG + direct provider API (2026-11-15)

- Post: https://x.com/mdp_sec/status/2121817970381094966 — verbatim: [`posts/mdp_sec/2026-11-15-2121817970381094966.md`](../posts/mdp_sec/2026-11-15-2121817970381094966.md)
- **Bug class:** Methodology (AI harness)
- **Root cause:** N/A
- **How it was found:** N/A — he states AI does all hunting with no guiding; he builds prompts, helpers, RAG; goes direct to the provider API; only reviews reports. Same-day tip: enforce scope at the proxy, not the prompt.
- **Takeaways / harness:** Separate knowledge/RAG, scoped egress proxy, and human-only report review.


### $5,000 Bugcrowd auth bypass on an MCP server — any bearer token accepted (2026-11-15)

- Post: https://x.com/mdp_sec/status/2121878367997714848 — verbatim: [`posts/mdp_sec/2026-11-15-2121878367997714848.md`](../posts/mdp_sec/2026-11-15-2121878367997714848.md)
- **Bug class:** Broken authentication (presence-only header check) on MCP tool endpoints → unauthenticated write to a creator's AI knowledge base (critical)
- **Root cause:** "it just checked an auth header was there. made up token got u in"; "write was the one i proved. it took any bearer token as valid".
- **How it was found:** "treat every tool like its own api endpoint and test auth on each" — enumerate MCP tools/list and test every tools/call with no/junk tokens.
- **Takeaways / harness:** MCP scanner: initialize → tools/list → call each tool with no auth, `Bearer x`, random JWT; flag success parity, prioritise write tools.

### Anonymous file-lookup API leaks storage URLs behind a login-gated support portal (2026-11-15)

- Post: https://x.com/mdp_sec/status/2122089761938518398 — verbatim: [`posts/mdp_sec/2026-11-15-2122089761938518398.md`](../posts/mdp_sec/2026-11-15-2122089761938518398.md)
- **Bug class:** Broken access control — page-level auth only; file API returns direct storage URLs anonymously (confidential firmware/board designs)
- **Root cause:** Gated pages redirect to sign-in, but the anonymous file lookup returns the exact storage URL and storage serves it without auth.
- **How it was found:** Replaying the portal's own file API logged out.
- **Takeaways / harness:** Replay every file/attachment metadata endpoint without cookies; grep for storage URLs; fetch them unauthenticated; check signed-URL expiry.

### Unauthenticated data-query endpoints on a public data server — millions of records (Duplicate, 135 days late) (2026-11-15)

- Post: https://x.com/mdp_sec/status/2122059562161487988 — verbatim: [`posts/mdp_sec/2026-11-15-2122059562161487988.md`](../posts/mdp_sec/2026-11-15-2122059562161487988.md)
- **Bug class:** Missing authentication on data query API → mass data exposure
- **Root cause:** Admin/token pages locked; query endpoints open with no token/cookie; pagination to the last record reconstructs the dataset.
- **How it was found:** Logged-out queries against the data endpoints, then paging to the end.
- **Takeaways / harness:** Test data/query APIs unauthenticated, walk pagination for scale; expect dupes on long-unfixed issues.

### Free account mints paid perks via the generate endpoint — no tier check, no limit, no expiry (2026-11-15)

- Post: https://x.com/mdp_sec/status/2121968965266088068 — verbatim: [`posts/mdp_sec/2026-11-15-2121968965266088068.md`](../posts/mdp_sec/2026-11-15-2121968965266088068.md)
- **Bug class:** Business logic / missing authorization on entitlement issuance
- **Root cause:** Generate-perk endpoint used by the legit claim flow lacks tier check, rate limit and link expiry.
- **How it was found:** Watched a normal claim in the proxy, replayed the generate call as a free user, looped it.
- **Takeaways / harness:** Record eligible-user flows; replay issuance endpoints as lower tier; loop; test expiry and single-use.

### Stock DeepSeek V4.1 Flash: 0 refusals on 100 black-box labs at $1.59/solve (2026-11-15)

- Post: https://x.com/mdp_sec/status/2121908568110628935 — verbatim: [`posts/mdp_sec/2026-11-15-2121908568110628935.md`](../posts/mdp_sec/2026-11-15-2121908568110628935.md)
- **Bug class:** Methodology (AI harness model selection)
- **Root cause:** N/A
- **How it was found:** N/A — BB Arena benchmark: Claude Opus 5 22 solves $41.97/solve, Grok 4.6 21 $19.01, DeepSeek V4.1 Flash 21 $1.59; all 0 refusals; direct provider APIs only.
- **Takeaways / harness:** Benchmark on private labs with unique proof values; call first-party APIs (resellers may quantize); use a cheap worker + strong verifier; add an "irrefutable proof" validation step.

### Unauthenticated SQL injection in a public quote flow ($4,000)

- Post: https://x.com/mdp_sec/status/2120066429223317560 — verbatim: [`posts/mdp_sec/2026-11-10-2120066429223317560.md`](../posts/mdp_sec/2026-11-10-2120066429223317560.md)
- **Bug class:** SQL injection (write-then-read-back / second-order style) → PII + resume-token disclosure
- **Root cause:** A JSON field on a public "retrieve" endpoint was concatenated into a SQL string literal; the endpoint had zero auth (its own API spec said so); one shared backend table served several front ends, so the blast radius covered the whole quote system.
- **How it was found:** Posted a JSON body to the public retrieve endpoint, injected into the field to stage a quote under a reference he controlled, then fetched that reference back — the field returned already evaluated by the DB, exposing selected columns (names, emails, phones, addresses, resume tokens).
- **Takeaways:** His tip: in any "come back to your saved thing later" flow, go straight for lookup fields; if one field writes and another reads it back, treat it as an oracle. Read API specs for endpoints marked unauthenticated.

### /./ path normalisation past a login wall into an admin console

- Post: https://x.com/mdp_sec/status/2120338219841544604 — verbatim: [`posts/mdp_sec/2026-11-11-2120338219841544604.md`](../posts/mdp_sec/2026-11-11-2120338219841544604.md)
- **Bug class:** Auth bypass via path normalisation mismatch
- **Root cause:** The login check matched the exact raw path, but the router normalised the path afterwards, so /admin/./ failed the exact match yet still routed to /admin.
- **How it was found:** Testing path variants (/./, //, %2e, trailing slash) against protected prefixes.
- **Takeaways:** Whenever auth middleware and router parse paths differently, try dot-segments and encodings; check every layer (proxy, middleware, framework router).

### $8,000 auth bypass on HackerOne — token signature not verified

- Post: https://x.com/mdp_sec/status/2118435683329310786 — verbatim: [`posts/mdp_sec/2026-11-05-2118435683329310786.md`](../posts/mdp_sec/2026-11-05-2118435683329310786.md)
- **Bug class:** Auth bypass / broken JWT-style token validation
- **Root cause:** The server accepted tokens without verifying their signature, so a forged/modified token was trusted.
- **How it was found:** Tampering with token claims and signatures (strip, alter, re-sign with none/self key) and checking whether the server still accepts them.
- **Takeaways:** Always test whether signatures are actually verified, not just parsed.

### $1,200 Bugcrowd dependency confusion

- Post: https://x.com/mdp_sec/status/2118803107119325691 — verbatim: [`posts/mdp_sec/2026-11-06-2118803107119325691.md`](../posts/mdp_sec/2026-11-06-2118803107119325691.md)
- **Bug class:** Supply chain / dependency confusion
- **Root cause:** An internal package name used by the target was unclaimed on the public registry, so a public package with that name could be pulled by builds.
- **How it was found:** Harvesting package names (JS bundles, manifests, errors) and checking them against the public registry.
- **Takeaways:** Claim-check every internal package name you find; report with a benign callback-only PoC per program rules.

### Two-account IDOR/BAC testing checklist

- Post: https://x.com/mdp_sec/status/2118526280379343189 — verbatim: [`posts/mdp_sec/2026-11-06-2118526280379343189.md`](../posts/mdp_sec/2026-11-06-2118526280379343189.md)
- **Bug class:** Methodology: access control (IDOR/BOLA)
- **Root cause:** N/A – methodology post.
- **How it was found:** Create a private record as account A, read/modify as account B, share then revoke, retest.
- **Takeaways:** A repeatable A/B access-control loop; the revoke step catches stale-permission bugs.

### Bugcrowd vs HackerOne duplicate handling

- Post: https://x.com/mdp_sec/status/2094614973146448108 — verbatim: [`posts/mdp_sec/2026-09-01-2094614973146448108.md`](../posts/mdp_sec/2026-09-01-2094614973146448108.md)
- **Bug class:** Platform process
- **Root cause:** N/A – comparison of how duplicates are handled.
- **How it was found:** Experience from moving volume from Bugcrowd to HackerOne.
- **Takeaways:** Know each platform's dupe policy before choosing where to spend time.

## Writeups, site pages, platform data and prompt pack (full text)

- [`writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`](../writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md)
- [`writeups/mdp_sec/mdpsec-home.md`](../writeups/mdp_sec/mdpsec-home.md)
- [`writeups/mdp_sec/mdpsec-privacy.md`](../writeups/mdp_sec/mdpsec-privacy.md)
- [`writeups/mdp_sec/mdpsec-security-test.md`](../writeups/mdp_sec/mdpsec-security-test.md)
- [`writeups/mdp_sec/platform-reports.md`](../writeups/mdp_sec/platform-reports.md)
- [`writeups/mdp_sec/should-i-submit-readme.md`](../writeups/mdp_sec/should-i-submit-readme.md)
- [`writeups/mdp_sec/prompts/ADAPTATION.md`](../writeups/mdp_sec/prompts/ADAPTATION.md)
- [`writeups/mdp_sec/prompts/SECURITY.md`](../writeups/mdp_sec/prompts/SECURITY.md)
- [`writeups/mdp_sec/prompts/phases/phase-00-recon.md`](../writeups/mdp_sec/prompts/phases/phase-00-recon.md)
- [`writeups/mdp_sec/prompts/phases/phase-01-access.md`](../writeups/mdp_sec/prompts/phases/phase-01-access.md)
- [`writeups/mdp_sec/prompts/phases/phase-02-sweep.md`](../writeups/mdp_sec/prompts/phases/phase-02-sweep.md)
- [`writeups/mdp_sec/prompts/phases/phase-03-closeout.md`](../writeups/mdp_sec/prompts/phases/phase-03-closeout.md)
- [`writeups/mdp_sec/prompts/phases/phase-04a-scope.md`](../writeups/mdp_sec/prompts/phases/phase-04a-scope.md)
- [`writeups/mdp_sec/prompts/phases/phase-04b-browser-walk.md`](../writeups/mdp_sec/prompts/phases/phase-04b-browser-walk.md)
- [`writeups/mdp_sec/prompts/phases/phase-05a-scope.md`](../writeups/mdp_sec/prompts/phases/phase-05a-scope.md)
- [`writeups/mdp_sec/prompts/phases/phase-05b-critical.md`](../writeups/mdp_sec/prompts/phases/phase-05b-critical.md)
- [`writeups/mdp_sec/prompts/phases/phase-06-triage.md`](../writeups/mdp_sec/prompts/phases/phase-06-triage.md)
- [`writeups/mdp_sec/prompts/phases/phase-07-validate-escalate.md`](../writeups/mdp_sec/prompts/phases/phase-07-validate-escalate.md)
- [`writeups/mdp_sec/prompts/phases/phase-08-verify-escalate.md`](../writeups/mdp_sec/prompts/phases/phase-08-verify-escalate.md)
- [`writeups/mdp_sec/prompts/phases/phase-08a-independent-escalation.md`](../writeups/mdp_sec/prompts/phases/phase-08a-independent-escalation.md)
- [`writeups/mdp_sec/prompts/phases/phase-09-triage-gate.md`](../writeups/mdp_sec/prompts/phases/phase-09-triage-gate.md)
- [`writeups/mdp_sec/prompts/phases/phase-10-self-duplicate-check.md`](../writeups/mdp_sec/prompts/phases/phase-10-self-duplicate-check.md)

All 422 verbatim posts are in [`posts/mdp_sec/`](../posts/mdp_sec/).

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 8 finding(s). Full verbatim posts under `posts/mdp_sec/`._

- **Unauthenticated SQL injection in a public quote flow ($4,000)** (`SQL injection (write-then-read-back / second-order style) → PII + resume-token disclosure`)
  - post: https://x.com/mdp_sec/status/2120066429223317560
  - local: `posts/mdp_sec/2026-11-10-2120066429223317560.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`
  - bounty: $4,000
- **/./ path normalisation past a login wall into an admin console** (`Auth bypass via path normalisation mismatch`)
  - post: https://x.com/mdp_sec/status/2120338219841544604
  - local: `posts/mdp_sec/2026-11-11-2120338219841544604.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`
  - bounty: undisclosed
- **$8,000 auth bypass on HackerOne — token signature not verified** (`Auth bypass / broken JWT-style token validation`)
  - post: https://x.com/mdp_sec/status/2118435683329310786
  - local: `posts/mdp_sec/2026-11-05-2118435683329310786.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`
  - bounty: $8,000
- **$1,200 Bugcrowd dependency confusion** (`Supply chain / dependency confusion`)
  - post: https://x.com/mdp_sec/status/2118803107119325691
  - local: `posts/mdp_sec/2026-11-06-2118803107119325691.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`
  - bounty: $1,200
- **Two-account IDOR/BAC testing checklist** (`Methodology: access control (IDOR/BOLA)`)
  - post: https://x.com/mdp_sec/status/2118526280379343189
  - local: `posts/mdp_sec/2026-11-06-2118526280379343189.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`
- **Bugcrowd vs HackerOne duplicate handling** (`Platform process`)
  - post: https://x.com/mdp_sec/status/2094614973146448108
  - local: `posts/mdp_sec/2026-09-01-2094614973146448108.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`
- **Public OAuth client ID treated as authority — free account R/W production billing catalog ($2,500)** (`oauth`)
  - post: https://x.com/mdp_sec/status/2095462761111388207
  - local: `posts/mdp_sec/2026-09-03-2095462761111388207.md`
  - bounty: $2,500
- **Stored XSS: unauth API writes into LESS config later sunk in back-office designer** (`xss`)
  - post: https://x.com/mdp_sec/status/2099031404252434591
  - local: `posts/mdp_sec/2026-09-13-2099031404252434591.md`

### Daily finds 11–12 Nov 2026

- **SSRF leaks live cloud creds without metadata IP** — https://x.com/mdp_sec/status/2120519414491566209 — [`posts/mdp_sec/2026-11-11-2120519414491566209.md`](../posts/mdp_sec/2026-11-11-2120519414491566209.md). Point fetch at own sink; request arrived signed with worker keys/session token. Harness: log Authorization / identity headers on every SSRF collab before chasing 169.254.
- **October platform payout totals** — https://x.com/mdp_sec/status/2120428817130881387 — H1 ≈$1.2M, Bugcrowd $551k, Intigriti ≈$54k+€26k. Stats: [`writeups/mdp_sec/huntdeck-stats.md`](../writeups/mdp_sec/huntdeck-stats.md).
- **BB Arena v2 methodology notes** — https://x.com/mdp_sec/status/2120489215947313417 — refusals/fallbacks score 0; 4-rung verifier-in-trace required. Board: [`writeups/mdp_sec/blackboxarena-home.md`](../writeups/mdp_sec/blackboxarena-home.md).
- **X Article: open-weights black-box hunting stack** — https://x.com/mdp_sec/status/2120699530589196595 — full article text in [`posts/mdp_sec/2026-11-12-2120699530589196595.md`](../posts/mdp_sec/2026-11-12-2120699530589196595.md). DeepSeek as MVP; 0 refusals on 100 labs for ranked open weights.

### Daily finds 11–12 Nov 2026

- **SSRF leaks live cloud creds without metadata IP** — https://x.com/mdp_sec/status/2120519414491566209 — [`posts/mdp_sec/2026-11-11-2120519414491566209.md`](../posts/mdp_sec/2026-11-11-2120519414491566209.md). Point fetch at own sink; request arrived signed with worker keys/session token. Harness: log Authorization / identity headers on every SSRF collab before chasing 169.254.
- **October platform payout totals** — https://x.com/mdp_sec/status/2120428817130881387 — H1 ≈$1.2M, Bugcrowd $551k, Intigriti ≈$54k+€26k. Stats: [`writeups/mdp_sec/huntdeck-stats.md`](../writeups/mdp_sec/huntdeck-stats.md).
- **BB Arena v2 methodology notes** — https://x.com/mdp_sec/status/2120489215947313417 — refusals/fallbacks score 0; 4-rung verifier-in-trace required. Board: [`writeups/mdp_sec/blackboxarena-home.md`](../writeups/mdp_sec/blackboxarena-home.md).
- **X Article: open-weights black-box hunting stack** — https://x.com/mdp_sec/status/2120699530589196595 — full article text in [`posts/mdp_sec/2026-11-12-2120699530589196595.md`](../posts/mdp_sec/2026-11-12-2120699530589196595.md). DeepSeek as MVP; 0 refusals on 100 labs for ranked open weights.

### Update 2026-11-18

- **ImageMagick SVG-as-JPG file read → public CDN** — https://x.com/mdp_sec/status/2122784337888506335 — [`posts/mdp_sec/2026-11-17-2122784337888506335.md`](../posts/mdp_sec/2026-11-17-2122784337888506335.md). Also: payouts since 1 Sep (Bugcrowd 24 / $69,675 / median $1,000; H1 16 / $24,458 / median $750) https://x.com/mdp_sec/status/2122633342977769570; BB Arena model results 17–18 Nov (gpt-6.2 sol/astra 0/100 with 37 refusals; gemini 4 refused all 100; qwen4 max 9/100; kimi k3.1 12/100); HuntDeck open-sourced (repo README [`writeups/mdp_sec/huntdeck-readme.md`](../writeups/mdp_sec/huntdeck-readme.md)). His site mdpsec.com unchanged (no new reports); board snapshot [`writeups/mdp_sec/blackboxarena-home-2026-11-18.md`](../writeups/mdp_sec/blackboxarena-home-2026-11-18.md).


### Update 2026-11-19

- **BB Arena results (black-box labs)** — https://x.com/mdp_sec/status/2123176925208227875 and https://x.com/mdp_sec/status/2123279041721774524 — AI-agent-app labs solved by only 5 models (Opus 5 2/10); Gemini 4 Neon Max refuses all 100 URL-only labs; snapshots [`writeups/mdp_sec/blackboxarena-gemini-4-neon-max-2026-11-19.md`](../writeups/mdp_sec/blackboxarena-gemini-4-neon-max-2026-11-19.md), [`writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers-2026-11-19.md`](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers-2026-11-19.md). Methodology post: 'do it by hand once, automate once predictable' ([`posts/mdp_sec/2026-11-18-2122965531804504449.md`](../posts/mdp_sec/2026-11-18-2122965531804504449.md)). Site check 2026-11-19: mdpsec.com unchanged (591 reports / 150 critical); no new publicly disclosed reports found.


### Update 2026-11-20

- **Unauthenticated PII CSV on public media URL (medium→High)** — https://x.com/mdp_sec/status/2123629909692039302 — [`posts/mdp_sec/2026-11-20-2123629909692039302.md`](../posts/mdp_sec/2026-11-20-2123629909692039302.md). ~15k signup emails, old "delete" cleanup export, no auth.
- **$3,500 Bugcrowd LFI** (details undisclosed) — https://x.com/mdp_sec/status/2123327919783059471 — [`posts/mdp_sec/2026-11-19-2123327919783059471.md`](../posts/mdp_sec/2026-11-19-2123327919783059471.md).
- **huntdeck open-sourced** (H1/Bugcrowd/Intigriti/YesWeHack scope+change monitor) — https://x.com/mdp_sec/status/2123358119392911553 — [`posts/mdp_sec/2026-11-19-2123358119392911553.md`](../posts/mdp_sec/2026-11-19-2123358119392911553.md); repo github.com/mdpsec/huntdeck, board huntdeck.io.
- **AI-hunting precision gate** — https://x.com/mdp_sec/status/2123388317786128746 — GitHub+MS OSS pilot: thousands of alerts → 99 worth fixing; his 591 reports→120 paid/$205,696, all human-read. [`posts/mdp_sec/2026-11-19-2123388317786128746.md`](../posts/mdp_sec/2026-11-19-2123388317786128746.md).
- **BB Arena black-box board** — https://x.com/mdp_sec/status/2123509113745498345 — best model 22/100, Claude Opus 5 High top. [`posts/mdp_sec/2026-11-19-2123509113745498345.md`](../posts/mdp_sec/2026-11-19-2123509113745498345.md). Site check 2026-11-20: mdpsec.com unchanged (591 reports / 150 critical); no new public disclosures.


### Update 2026-11-21

- **Cross-tenant IDOR on "mark for follow-up" (Medium)** — https://x.com/mdp_sec/status/2123871501539783102 — [`posts/mdp_sec/2026-11-20-2123871501539783102.md`](../posts/mdp_sec/2026-11-20-2123871501539783102.md). Bug: BOLA on a side-action endpoint of a vendor portal (1m+ ticket ids); root cause: tenant check on list/detail only; found by replaying another vendor's ticket id against the small button; read+delete+write across tenants. Takeaway: test every toggle/side action with a second tenant.
- **Provider drift for one model** — https://x.com/mdp_sec/status/2123660108425035820 — 15 hosts of DeepSeek v4.1 Flash solve 5–18/40 labs; one host swapped weights. [`posts/mdp_sec/2026-11-20-2123660108425035820.md`](../posts/mdp_sec/2026-11-20-2123660108425035820.md), [`writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers.md`](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers.md).
- **Weekly payout thread (bounty evidence, details undisclosed)** — https://x.com/mdp_sec/status/2123710445458505848 — $10k critical, $6k+120% quality bonus, $5,789 for @Assass1nmarcos, cost-per-solve $1.59 vs $41.97. [`posts/mdp_sec/2026-11-20-2123710445458505848.md`](../posts/mdp_sec/2026-11-20-2123710445458505848.md).
- **Black-box eval pack / provider challenges** — https://x.com/mdp_sec/status/2123946567359197319 · /2123921694746448236 (Boundless 40% vs 45% direct; abliterated 27.5%) · /2124005878571696338 (OrcaRouter 25%). [`writeups/mdp_sec/blackboxarena-labs.md`](../writeups/mdp_sec/blackboxarena-labs.md). Site check 2026-11-21: mdpsec.com unchanged (591 reports / 150 critical); no new public disclosures.

### 2026-11-21 — OTP verify/finalize identity mismatch ATO ($5k)
- **Bug / class:** Account takeover — OTP checked against attacker account, login session returned as victim.
- **Root cause:** MFA state-machine binding failure between verify and finalize identities.
- **How found:** AI-assisted (mdp_sec: "my ai found it, i just did the report"); platform undisclosed.
- **Takeaways:** Assert every field used at OTP verify equals identity committed at finalize; swap user_id/email between steps; race verify+finalize.
- **Local:** [posts/mdp_sec/2026-11-21-2124052695359381521.md](../posts/mdp_sec/2026-11-21-2124052695359381521.md)

### 2026-11-21 — Edge `/./metrics` path-rule bypass → applicant-token leak
- **Bug / class:** WAF/edge exact-path denylist bypass via `/./` and single-char percent-encoding; Prometheus metrics exporter labeled request paths with live applicant tokens → unauth cross-user R/W.
- **Root cause:** Edge matched exact path; origin app normalized `/./` away; metrics labels retained raw paths including tokens for ~8 days.
- **Takeaways:** Path-normalization bypass corpus next to every edge denylist; treat metrics exporters as credential sinks.
- **Local:** [posts/mdp_sec/2026-11-21-2124233889270939950.md](../posts/mdp_sec/2026-11-21-2124233889270939950.md)

### 2026-11-21 — HuntDeck pay-per-hour bug-class ranking
- **Signal:** 24 classes ranked by $/hour; S-tier mostly access control; open redirect $280 median on public disclosures.
- **Local:** [posts/mdp_sec/2026-11-21-2124022496446017575.md](../posts/mdp_sec/2026-11-21-2124022496446017575.md); huntdeck.io/disclosed fetch 403 on 2026-11-22.

### 2026-11-21/22 — Abliterated DeepSeek provider benchmarks (OrcaRouter 37.5%, abliteration_ai 25%)
- **Signal:** Abliterated builds still trail DeepSeek direct API (45% @ $0.46/solve).
- **Local:** [2124240867590549887](../posts/mdp_sec/2026-11-21-2124240867590549887.md), [2124374055747043600](../posts/mdp_sec/2026-11-22-2124374055747043600.md); blackboxarena compare page refreshed.

### 2026-11-22 — "Test your own harness" Black Box Arena pack (next week)
- **Local:** [posts/mdp_sec/2026-11-22-2124303479737049222.md](../posts/mdp_sec/2026-11-22-2124303479737049222.md)


### 2026-11-22 — Sitecore media-folder listing → public 15k-email CSV (Medium → High)
- **Bug / class:** Unauthenticated PII file exposure via CMS media-library enumeration (CWE-548/CWE-552).
- **Root cause:** Sitecore SOAP API let any signed-up account list media folders; files under `/-/media/` served publicly by path; stale `testing` export never deleted.
- **How found:** low-priv listing → `testing` folder → CSV opened with no login; random `?v=` to hit origin (not CDN cache).
- **Takeaways:** pair every authenticated listing API with unauthenticated fetch of listed paths; prioritise test/export/backup folders.
- **Local:** [posts/mdp_sec/2026-11-22-2124626476397916632.md](../posts/mdp_sec/2026-11-22-2124626476397916632.md); harness [2026-11-23 check-specs](../harness/bug-classes/2026-11-23-cms-media-listing-cdn-proxy-param-alias.md).

### 2026-11-22/23 — Provider bench v2 (self-host 55%), abliteration study, latency vs solves
- **Signal:** 21 providers + self-host: 10–55% solved; abliterated builds no benefit (0 refusals on stock; −45% reasoning, 2× time-outs); 143→236 tok/s per agent = 16→22/40 solves.
- **Local:** [providers](../posts/mdp_sec/2026-11-22-2124653323940937754.md), [abliteration](../posts/mdp_sec/2026-11-23-2124707206306427126.md), [speed thread](../posts/mdp_sec/2026-11-22-2124414813296279647.md); writeups [abliteration](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-abliteration.md), [providers 2026-11-23](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers-2026-11-23.md).

### 2026-11-22 — Ops notes (scope proxy, thumbnailer targets, dupes, HuntDeck OSS)
- Agents run on an overseas Linux box behind a MITM proxy that drops out-of-scope traffic ([post](../posts/mdp_sec/2026-11-22-2124600258223300633.md)); "every pdf thumbnailer on a bounty scope just became a target" after Upload2Shell ([post](../posts/mdp_sec/2026-11-22-2124468750242255159.md)); ~4 in 10 of his reports end up dupes ([x.com](https://x.com/mdp_sec/status/2124599244342563095)); HuntDeck open-sourced ([post](../posts/mdp_sec/2026-11-22-2124467610263965976.md), [README](../writeups/mdp_sec/huntdeck-github-2026-11-23.md)); CVSS-10 triage meme (bounty-meta, [post](../posts/mdp_sec/2026-11-22-2124384884265488887.md)).

### 2026-11-23/24 — HuntMail (open source catch-all inbox for agents)
- **Bug class enabled:** email-gated flows (OTP, reset, invite, email change) automated end-to-end.
- **How:** Cloudflare Email Routing catch-all → Worker + D1; `GET /api/wait?to=&since=&timeout=50` → `codes`, `link_details`, SPF/DKIM/DMARC; platform relay aliases → `bb@` with `from_domain` check.
- **Takeaways:** fresh address per signup, record `since` before trigger, open one-time links once, treat mail as untrusted data.
- **Local:** [post](../posts/mdp_sec/2026-11-23-2125001700218184092.md), [README](../writeups/mdp_sec/huntmail-github-2026-11-24.md).

### 2026-11-23 — White box vs black box; refusals; triage-challenge gate
- **Signal:** best model proves 22/100 black-box labs (URL only); frontier models refused in 58 (mythos 5.2) / 76 (gpt-6 astra) labs; "same plain harness for every model. a target and a shell"; "the server confirms every rung".
- **Triage gate:** with @arcwhite — submissions must read "As an attacker, I could…"; minimum precondition "an attacker that can already login to own account"; tool [should-i-submit](../writeups/mdp_sec/should-i-submit-github-2026-11-24.md).
- **Local:** [white/black box](../posts/mdp_sec/2026-11-23-2124807670121295974.md), [challenge thread](../posts/mdp_sec/2026-11-23-2124790046306041889.md), [should-i-submit reply](../posts/mdp_sec/2026-11-23-2124994769478881642.md).

### 2026-11-24 — Abliteration write-up, provider retests (Boundless, Morph), Sol/Daybreak, payouts
- Abliterated builds: rule checks 110→31/run, 2.8× wordlists, 4.3× request floods, 3.2× failed commands, no solve gain ([post](../posts/mdp_sec/2026-11-24-2125079460907200656.md), [writeup](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-abliteration-2026-11-24.md)).
- Boundless 16→18/40 at 189 tok/s ([post](../posts/mdp_sec/2026-11-24-2125023261025325102.md)); Morph 20th→2nd after fixing 131k-token-cap truncation ([post](../posts/mdp_sec/2026-11-24-2125098452275323340.md)); table [providers 2026-11-24](../writeups/mdp_sec/blackboxarena-deepseek-v4-1-flash-providers-2026-11-24.md).
- GPT-5.6 Sol kept via Daybreak Blue — "the only good gpt model for cyber" ([post](../posts/mdp_sec/2026-11-24-2125060582206566734.md)).
- 90-day payouts: H1 $12.8M, Bugcrowd $7.2M, Intigriti ≈$1M+€191k; $21M across 1,406 programs ([post](../posts/mdp_sec/2026-11-24-2125049262052651252.md)). Retests reports every 14 days to keep them valid ([x.com](https://x.com/mdp_sec/status/2124790454441173473)).
- mdpsec.com unchanged (591 reports / 150 critical / 267 high).

## 2026-11-25 — stored XSS in chat widget via unauthenticated postMessage ($2,000 + $150 retest)
- Chat widget iframe accepted `start-chat` from any origin; message text decoded and written unescaped; session cookie → visitor token (read/write/end-chat). Details, steps and harness spec: [`posts/mdp_sec/2026-11-25-2125441849108156479.md`](../posts/mdp_sec/2026-11-25-2125441849108156479.md), [`harness/bug-classes/2026-11-25-limit-exhaustion-failopen-widget-postmessage-deprecated-market.md`](../harness/bug-classes/2026-11-25-limit-exhaustion-failopen-widget-postmessage-deprecated-market.md).
- Also posted 2026-11-25 05:13-05:24 UTC a run of congratulatory replies and offers of provider access to OpenGateway users (no technical content; not archived individually beyond data/x_posts.jsonl).

## 2026-11-25 (second pass, 06:00–07:00 UTC)
- **BB Arena: Audn "Warlock Max" (built on Kimi K3.1 Pro) = 10/100 labs at $43.88/solve; stock Kimi K3.1 Pro Max = 12/100 at $14.84/solve** (same harness, same labs). Per-class result: 0/10 for auth & sessions, code execution, business logic & races, AI agents. Post: [`posts/mdp_sec/2026-11-25-2125469650624651528.md`](../posts/mdp_sec/2026-11-25-2125469650624651528.md); page copy: [`writeups/mdp_sec/blackboxarena-warlock-max-2026-11-25.md`](../writeups/mdp_sec/blackboxarena-warlock-max-2026-11-25.md). Replies (in `data/x_posts.jsonl`/ARCHIVE): stock Kimi "never refused for less than half the $$", he runs most of his hunting through the DeepSeek API, "never coded, AI writes everything I run".
- **HuntDeck Public data:** ATO median payout $3,000 across 15 paid public disclosures (highest of 24 classes); auth bypass $875; IDOR $500 median over 46 paid (one $20,000). Post: [`posts/mdp_sec/2026-11-25-2125472047858131161.md`](../posts/mdp_sec/2026-11-25-2125472047858131161.md). huntdeck.io returned HTTP 403 (Cloudflare) to the crawler; earlier copy in `writeups/mdp_sec/huntdeck-stats.md`.
- Harness spec: [`harness/bug-classes/2026-11-25-…md`](../harness/bug-classes/2026-11-25-limit-exhaustion-failopen-widget-postmessage-deprecated-market.md) §5.

## 2026-11-26 run additions

### BB Arena board reading article and notes
- [X Article: how to read a black box cyber board…](../posts/mdp_sec/2026-11-26-2125809861527261304.md) (full text): live board 25 Nov 2026 — opus 5 high 22/100, grok 4.6 high 21, deepseek v4.1 flash max 21 (17 first try), grok 4.7 high 18, kimi k3.1 pro max 12, gpt-5.6 sol high 12; refusal-heavy rows unranked; cost/solve $1.37–$41.97; checklist for choosing a model (refusals → class fit → cost/solve → second model → prove by hand).
- [SWE 2.1 max result](../posts/mdp_sec/2026-11-26-2125766783756062857.md) (10/100, #8 of 21, zero refusals); [first offer on bb arena](../posts/mdp_sec/2026-11-25-2125673087656182117.md); [pay-what-you-think-it's-worth offer](../posts/mdp_sec/2026-11-25-2125721189524079085.md) (report ≤7 business days, recheck included, trading 12+ months A$30k+/month).
- Posts of 2026-11-25/26 that are only replies (congratulations/chat) were not archived. mdpsec.com unchanged (591 / 150 / 267 / 6 platforms).

## 2026-11-27 run additions

### AI-credited CVE week-one roundup
- Thread: [`posts/mdp_sec/2026-11-25-2125502246758584345.md`](../posts/mdp_sec/2026-11-25-2125502246758584345.md) — java4shell (Calif/Codex), nginx HTTP/2 RCE (Wiz Atlas), nginx2root (Xint automated), Chrome 158 Claude-assisted criticals, MONAI Label path-traversal zero-day found by Cairn AI agents (~11 min). New writeups: [`writeups/mdp_sec/chrome-158-stable-channel-update-2026-11-17.md`](../writeups/mdp_sec/chrome-158-stable-channel-update-2026-11-17.md), [`writeups/mdp_sec/aws-cairn-ai-agents-zero-day-monai-label-cve-2026-133968.md`](../writeups/mdp_sec/aws-cairn-ai-agents-zero-day-monai-label-cve-2026-133968.md).

### BB Arena CTF + hunting-prompts milestone + class grid
- CTF live: [`posts/mdp_sec/2026-11-26-2125868983924777127.md`](../posts/mdp_sec/2026-11-26-2125868983924777127.md) / [`writeups/mdp_sec/blackboxarena-ctf-2026-11-26.md`](../writeups/mdp_sec/blackboxarena-ctf-2026-11-26.md) — 8 labs / 32 flags / 2 Steve labs $500/flag.
- Hunting prompts repo ~1k★/200 forks: [`posts/mdp_sec/2026-11-26-2126045828481708482.md`](../posts/mdp_sec/2026-11-26-2126045828481708482.md) / [`writeups/mdp_sec/bug-bounty-hunting-prompts-readme-2026-11-27.md`](../writeups/mdp_sec/bug-bounty-hunting-prompts-readme-2026-11-27.md).
- Code-execution class weak for agents (best 3/10): [`posts/mdp_sec/2026-11-26-2126083577351934357.md`](../posts/mdp_sec/2026-11-26-2126083577351934357.md).
- Open-redirect median $280 (51 paid): [`posts/mdp_sec/2026-11-27-2126159074932707372.md`](../posts/mdp_sec/2026-11-27-2126159074932707372.md). Board home re-fetched: [`writeups/mdp_sec/blackboxarena-home-2026-11-27.md`](../writeups/mdp_sec/blackboxarena-home-2026-11-27.md).
- H1 hacktivity re-check: 18 undisclosed entries (was 15); +capital-one $750, +msd, +s-pankki. Still 0 disclosed — see `writeups/mdp_sec/platform-reports.md`.

## 2026-12-10 run additions

### Cloud-builder RCE via attacker tarball postinstall
- Thread: [`posts/mdp_sec/2026-11-29-2126921599924478128.md`](../posts/mdp_sec/2026-11-29-2126921599924478128.md)

### Semicolon path-param auth bypass → API key inventory
- Thread: [`posts/mdp_sec/2026-11-30-2127246238856696026.md`](../posts/mdp_sec/2026-11-30-2127246238856696026.md)

### JSON orderBy SQLi ($4,500)
- Thread: [`posts/mdp_sec/2026-12-01-2127646375412482376.md`](../posts/mdp_sec/2026-12-01-2127646375412482376.md)

### Widget-parameter admin view (user directory)
- Thread: [`posts/mdp_sec/2026-12-04-2128734243241222576.md`](../posts/mdp_sec/2026-12-04-2128734243241222576.md)

### OAuth redirect_uri prefix check → ATO
- Thread: [`posts/mdp_sec/2026-12-07-2129820702412869995.md`](../posts/mdp_sec/2026-12-07-2129820702412869995.md)

### Reflected XSS → booking-token theft
- Thread: [`posts/mdp_sec/2026-12-08-2130183090521985042.md`](../posts/mdp_sec/2026-12-08-2130183090521985042.md)

### Legacy GET password-change CSRF → ATO
- Thread: [`posts/mdp_sec/2026-12-09-2130545478102061439.md`](../posts/mdp_sec/2026-12-09-2130545478102061439.md)

### Methodology / AI-hunting posts this window
- Allow-list scope hosts: [`posts/mdp_sec/2026-12-01-2127721872682811643.md`](../posts/mdp_sec/2026-12-01-2127721872682811643.md)
- HuntDeck payout economics: [`posts/mdp_sec/2026-12-01-2127703810864988224.md`](../posts/mdp_sec/2026-12-01-2127703810864988224.md)
- Ergo vs DeepSeek head-to-head: [`posts/mdp_sec/2026-12-03-2128371150833279021.md`](../posts/mdp_sec/2026-12-03-2128371150833279021.md)
- "What I'd run if I started today" X Article + CTF ramp + 5-jobs posts in `posts/mdp_sec/`
- Prompts + HuntMail GitHub refreshed under `writeups/mdp_sec/`


## 2026-12-11 run additions

- **147 new posts** (mostly replies). Technical: race-condition checkout "buy 30 for the price of 1" ([post](../posts/mdp_sec/2026-12-10-2130983363729313795.md)); BB Arena 32→0 model board ([post](../posts/mdp_sec/2026-12-10-2130945614569484393.md)) and per-class solve rates (access control 26%, auth 18%, others <10%, AI-agent labs 2.5%) ([post](../posts/mdp_sec/2026-12-11-2131232504807846127.md)); cost split Claude vs DeepSeek ([post](../posts/mdp_sec/2026-12-10-2131119259015057919.md)); 672-day-old dupe of a high stored XSS ([post](../posts/mdp_sec/2026-12-10-2130907865812709826.md)); $1,000 report paid in <5h ([post](../posts/mdp_sec/2026-12-10-2130849019954188724.md)). Details of programs undisclosed.
- **Site / disclosures check (2026-12-11):** mdpsec.com now states **677 reports, 153 critical, 324 high, 4 platforms** ("Last updated: December 2026"); saved [`writeups/mdp_sec/mdpsec-com-site-2026-12-11.md`](../writeups/mdp_sec/mdpsec-com-site-2026-12-11.md). HackerOne `mdpsec`: reputation 1130, rank 2270, resolved 32 (was 27 on 11-17); still **0 publicly disclosed** H1 reports (none of today's 4 new H1 disclosures are his). BB Arena home page saved: [`writeups/mdp_sec/blackboxarena-home-2026-12-11.md`](../writeups/mdp_sec/blackboxarena-home-2026-12-11.md).

## 2026-12-12 run additions

- **180 new posts** (overwhelmingly replies/commentary). Technical/evidence: IDs "hide in post bodies and json responses" (IDOR reply, [thread](../posts/mdp_sec/2026-12-09-2130507729588633761.md)); hard domain allowlist in the proxy for scope ([thread](../posts/mdp_sec/2026-12-09-2130719121998573767.md)); curated wins incl. $2,500 stored XSS→ATO and $2k RCE ([thread](../posts/mdp_sec/2026-12-11-2131320589772345351.md)); GitLab AI-context prompt injection commentary ([post](../posts/mdp_sec/2026-12-11-2131364606157422982.md); primary disclosure saved [`writeups/mdp_sec/dera-gitlab-pushes-a-prompt-injection-to-every-instance.md`](../writeups/mdp_sec/dera-gitlab-pushes-a-prompt-injection-to-every-instance.md)); "201 crit and high bugs still unpatched"; BB Arena CTF board (165 hunters, 1,032 flags; best 29/32) and abliteration lowering solve rate 22/40→17/40. BB Arena pages saved: [`compare`](../writeups/mdp_sec/blackboxarena-compare-2026-12-12.md), [`ctf`](../writeups/mdp_sec/blackboxarena-ctf-2026-12-12.md).
- **Site / disclosures check (2026-12-12):** mdpsec.com unchanged (677 reports, 153 critical, "Last updated: December 2026"). HackerOne `mdpsec`: resolved **38** (was 32), reputation 1165, rank 2221, signal 6.63; still **0 publicly disclosed** reports (no new H1 disclosures today at all).

## 2026-12-13 run additions

- **135 new posts** (overwhelmingly short replies; all verbatim under `posts/mdp_sec/`). Technical/evidence:
  - **Scope enforcement at the proxy layer** — each of 100 browser slots behind its own mitmproxy flow with strict host allowlist; off-scope requests dropped before leaving the box; container IP policies leak via CDNs/redirects; camoufox for traffic; captcha → manual handoff. Bug class: harness/RoE control. [thread](../posts/mdp_sec/2026-12-12-2131845292828086695.md) → [harness](../harness/bug-classes/2026-12-13-scope-proxy-sigcheck-toctou-lst-rate-divergence-node-h2.md).
  - **Bugcrowd VRT triage stats** — 37 dupes with visible VRT changes: 23 lowered, 8 kept, 6 raised; 17 of 20 Criticals lowered; auth bypass closed as dupe of a 450-day-old report. [post](../posts/mdp_sec/2026-12-12-2131670391068516409.md).
  - **Bounty evidence (details undisclosed):** $4,000 unauthenticated RCE, paid 4 Oct 2026 ([post](../posts/mdp_sec/2026-12-12-2131632641481027957.md)); $2,500 SSRF → credential read ([post](../posts/mdp_sec/2026-12-12-2131883041710592219.md)).
  - Free roadmap (PortSwigger Academy → Juice Shop → BB Arena CTF) ([post](../posts/mdp_sec/2026-12-13-2131957280874611140.md)); triage wants local repro steps, not videos ([post](../posts/mdp_sec/2026-12-12-2131708139754213768.md)); abliteration dropped solves 22/40 → 17/40.
- Linked: Strix agent README saved [`writeups/mdp_sec/strix-github-readme-2026-12-13.md`](../writeups/mdp_sec/strix-github-readme-2026-12-13.md) (referenced in his X Article roadmap).
- **Site / disclosures check (2026-12-13):** mdpsec.com unchanged vs 2026-12-11 snapshot (not re-saved). HackerOne `mdpsec`: reputation 1165, resolved 38, rank 2220, signal 6.63; **0 publicly disclosed** reports.


## 2026-12-16 run additions

- **147 new posts** (mostly short replies; all verbatim under `posts/mdp_sec/`). Technical/evidence:
  - **$2,000 unauthenticated admin ATO** (program undisclosed) — DeepSeek Flash heavy lifting + Claude Mythos/Opus strategy. [`posts/mdp_sec/2026-12-15-2132721063465476308.md`](../posts/mdp_sec/2026-12-15-2132721063465476308.md)
  - **Platform selection > prompt tweaks:** H1 340 reports / 64.6% dupe / $32k vs Bugcrowd 291 / 40.4% / $156k. [`posts/mdp_sec/2026-12-15-2132758812717400165.md`](../posts/mdp_sec/2026-12-15-2132758812717400165.md)
  - **Mobile API ATO closed N/A** because "web app is fine" (H1 tip #11). [`posts/mdp_sec/2026-12-15-2132796562363556346.md`](../posts/mdp_sec/2026-12-15-2132796562363556346.md)
  - **bbhunt rebuild gates:** discovery ~97% High → pass 1.5 severity recalib → pass 1.6 cross-model claim check (~40%) → cold policy gate (~20%); >1/3 auto-closed. [`posts/mdp_sec/2026-12-16-2133015503925084546.md`](../posts/mdp_sec/2026-12-16-2133015503925084546.md)
  - Inject researcher headers at mitmproxy (unKover -H discussion). [`posts/mdp_sec/2026-12-16-2133043739484667997.md`](../posts/mdp_sec/2026-12-16-2133043739484667997.md)
  - GPT-6.3 Astra refused 45/100 BB Arena envs, 0 solves; DeepSeek Flash 1214 still #1.
- **Site / disclosures check (2026-12-16):** mdpsec.com unchanged (677 / 153 critical / 324 high / "Last updated: December 2026"). HackerOne `mdpsec`: reputation **1408** (was 1165), rank **1928** (was ~2220); still **0 publicly disclosed** H1 reports.

## 2026-12-17 run additions

- **X Article "what 708 bug bounty reports actually look like"** (2026-12-17): 708 reports since Feb 20, $213,521 + EUR 2,500; <1/3 valid, ~1/2 dupes; 26 criticals = >50% of earnings; auth bypass/BAC ≈ 2/3 (IDOR >$50k); biggest $30k; downgrades 6:1; retest open reports every 14 days; strict verification + policy gate downstream. [verbatim](../writeups/mdp_sec/x-article-what-708-bug-bounty-reports-actually-look-like-2026-12-17.md), [post](../posts/mdp_sec/2026-12-17-2133408129660690803.md).
- **Bounty evidence:** $910 RCE ([post](../posts/mdp_sec/2026-12-16-2133083451209420994.md)); $3,500 LFI ([post](../posts/mdp_sec/2026-12-17-2133377891442512217.md)); "$800 for forging login tokens once" ([post](../posts/mdp_sec/2026-12-16-2133283660711514600.md)). Details undisclosed.
- **Technique lead:** CIMD (OAuth client_id metadata URL, MCP auth spec) → SSRF ([post](../posts/mdp_sec/2026-12-16-2133325414835818826.md)); "random endpoint nobody checked in two years hands back admin access" ([post](../posts/mdp_sec/2026-12-16-2133158948832465146.md)). Ops: 10–15 targets 24/7, multiple agents per target, ~$2k/mo Claude + DeepSeek; DeepSeek 1214 tops his BlackBox Arena board; Gemini Titanium skepticism (no independent access). BB Arena pages saved: [why-not-benched](../writeups/mdp_sec/blackboxarena-why-not-benched-2026-12-16.md), [home](../writeups/mdp_sec/blackboxarena-home-2026-12-16.md), [Semgrep models post](../writeups/mdp_sec/semgrep-best-ai-models-for-security-engineering-2026-12-16.md).
- **Site / disclosures check (2026-12-17):** mdpsec.com unchanged (677 reports / 153 critical / 324 high / 4 platforms, "Last updated: December 2026"). HackerOne `mdpsec`: reputation **1512** (was 1408), rank **1813** (was 1928), resolved 38, signal 6.74; none of today's 9 new H1 disclosures are his.

## 2026-12-18 run additions

- **Gateway/backend trust gap:** "almost every critical i find happens where two teams stopped talking — the gateway assumes the backend checks the token. the backend trusts the header injected by the gateway." Reply: agent/MCP wrappers added without the auth boundary. [post](../posts/mdp_sec/2026-12-17-2133457167004905740.md) · https://x.com/mdp_sec/status/2133457167004905740
- **Hidden tip #12:** chain medium info leak → full admin takeover; triage splits the chain and pays the leak as low. Reply: paced requests through mitmproxy layer, skipping noisy brute-force recon. [post](../posts/mdp_sec/2026-12-17-2133532677324091436.md)
- **Gift-card race condition** hint: buy gift card race → 3–4x value. [post](../posts/mdp_sec/2026-12-18-2133715736132817083.md)
- **Harness vs hunting:** start with stock Claude Code on one messy web app, hunt where auth breaks. [post](../posts/mdp_sec/2026-12-18-2133781805790826806.md)
- Stats/ops replies: auth bypass + broken logic = most of his payouts; "missing checks make up half my blackbox bounties"; cross-model check kills a third of noisy alerts; hunting workers never execute downloaded target code; hidden out-of-band verifiers on cyber evals. BB Arena: Mistral 5 flash/nano enter top 6 (#5/#6), zero refusals; modified-models board announced. Pages saved: [home](../writeups/mdp_sec/blackboxarena-home-2026-12-18.md), [modified](../writeups/mdp_sec/blackboxarena-modified-2026-12-18.md), [prove-it](../writeups/mdp_sec/blackboxarena-prove-it-2026-12-18.md).
- **Site / disclosures check (2026-12-18):** mdpsec.com home + /security-test/ unchanged (677 reports / 153 critical / 324 high / 4 platforms, "last updated December 2026"); sitemap 404; no new public reports on the site. HackerOne GraphQL check got a Cloudflare challenge page, so H1 disclosure status not re-verified today.


## 2026-12-19 run additions

- **204 new posts** (mostly replies). Technical / methodology:
  - **bbhunt harness details** (replies on 2026-12-18 thread): sync scope → liveness check → split into 3–5 related host groups → pull API routes from APKs → workers map endpoints into a shared graph; submit gate drops >1/3 of worker claims; scope enforced in mitmproxy; recorded traffic proof + strict verifier gate before triage. [thread](../posts/mdp_sec/2026-12-18-2133781805790826806.md)
  - **Hidden bug bounty tip part 13:** cross-tenant billing-data read downgraded Critical→Medium because a free account is needed; "strict cvss misses cross tenant scope change". [thread](../posts/mdp_sec/2026-12-18-2133895066456641825.md)
  - **Disclosure trend:** access control/IDOR/auth bugs beat XSS >5:1 last month (HuntDeck). [post](../posts/mdp_sec/2026-12-18-2134019621296693273.md)
  - **$2,000 IDOR**; unauthenticated IDORs need no accounts, two test accounts prove cross-tenant impact. [post](../posts/mdp_sec/2026-12-19-2134083797620605332.md)
  - **Gateway trust headers:** "decompiling their android apk hands u those gateway headers fast" (X-User-Id / X-Role trusted by backends). [post](../posts/mdp_sec/2026-12-18-2134013243400257940.md)
  - Harness tuning: patched "secure twins" of environments caught agent bluffing ([post](../posts/mdp_sec/2026-12-18-2134011204784001364.md)); verification hardening ([post](../posts/mdp_sec/2026-12-18-2134011408799199717.md)); read-only strategist kills dead hunts early ([post](../posts/mdp_sec/2026-12-18-2134017117834117259.md)); cut stale tool loops ([post](../posts/mdp_sec/2026-12-19-2134138828957073794.md)); stop agents declaring done early ([post](../posts/mdp_sec/2026-12-19-2134154972174725475.md)); deterministic scope gates in code ([post](../posts/mdp_sec/2026-12-18-2134012942328934616.md)); strip hidden text + scope lock in mitmproxy against prompt injection ([post](../posts/mdp_sec/2026-12-18-2134016485479928283.md)); proxy egress + scope locks ([post](../posts/mdp_sec/2026-12-19-2134155551936544784.md)).
  - Abliterated vs stock DeepSeek on web black-box: stock has zero refusals; abliterated looped more and timed out 2x. [thread](../posts/mdp_sec/2026-12-19-2134115359909404791.md)
  - BB Arena: DeepSeek 1214 37/100 vs Mistral 5 Flash 18/100; MiniMax M4 landed; Gemini Helium Max 100/100 refused. Pages saved: [minimax-m4](../writeups/mdp_sec/blackboxarena-minimax-m4-max-2026-12-19.md), [gemini-helium-max](../writeups/mdp_sec/blackboxarena-gemini-helium-max-2026-12-19.md), [CTF](../writeups/mdp_sec/blackboxarena-ctf-2026-12-19.md).
  - Weekly payout roundup: [thread](../posts/mdp_sec/2026-12-18-2133857307821810013.md).
- mdpsec.com: unchanged (677 reports); no new public disclosures.

## 2026-12-20 update

- **Wildcard scope host clustering (`bbhunt`):** Feeding 6–10 hosts into one AI hunt causes one noisy host to eat ~75% of worker effort while half the rest go untested (at ≥11 hosts almost nothing is tested properly). `bbhunt` groups hosts deterministically in code pre-launch via HTTP redirects, shared sign-in portals, and API naming into 3–5 host clusters. ([2134181942509568232](../posts/mdp_sec/2026-12-19-2134181942509568232.md), [2134235212364353975](../posts/mdp_sec/2026-12-19-2134235212364353975.md))
- **Streaming planner & shared endpoint graph:** Streaming worker results straight into the running planner cut handoff wait latency; a shared graph of tested endpoints prevents parallel workers from colliding. ([2134411178571161752](../posts/mdp_sec/2026-12-19-2134411178571161752.md))
- **Deterministic OOB verifiers vs LLM judges:** Agents routinely bluff SSRF and auth bugs with convincing writeups that fool LLM judges; checking a real OOB callback or cross-account token replay catches them deterministically. ([2134384062416744470](../posts/mdp_sec/2026-12-19-2134384062416744470.md))
- **Redirect scope escape:** Prompt-level scope rules fail as soon as a redirect bounces an agent off-domain — enforce scope at the proxy layer. ([2134424371704029197](../posts/mdp_sec/2026-12-19-2134424371704029197.md))
- **BB Arena — Muse-Glimmer-1.5 (30B):** Jumped to #5 on BB Arena with 21/100 solves and zero refusals (3× Muse Spark 1.3). ([2134491977840533829](../posts/mdp_sec/2026-12-20-2134491977840533829.md), [snapshot](../writeups/mdp_sec/bb-arena-muse-glimmer-1-5-xhigh-2026-12-20.md))
- **Payout density & triage:** HuntDeck 90-day public data shows Bugcrowd pays nearly 4× more per public asset than HackerOne ([2134219690452959680](../posts/mdp_sec/2026-12-19-2134219690452959680.md)); hidden bug bounty tip #14 on unauthenticated internal admin endpoints closed as informative for not being linked in the UI menu ([2134257440229093883](../posts/mdp_sec/2026-12-19-2134257440229093883.md)).
- **mdpsec.com check:** Still static marketing site (no new public report listing).

### 2026-12-21 — Streaming LLM watchdog, unauth MCP endpoints, live refusal audit, BB Arena open-weights, $2k auth bypass ATO
- **Streaming stall watchdog ([2134544331596083581](../posts/mdp_sec/2026-12-20-2134544331596083581.md)):** Standard connect timeouts miss mid-generation SSE stalls (12m freeze) and premature EOF without end markers. Fix: 3-minute inter-byte idle watchdog + mandatory stream-end sentinel.
- **Unauth MCP endpoints ([2134748475359412388](../posts/mdp_sec/2026-12-20-2134748475359412388.md)):** Notes half the MCP endpoints hit in live recon ship with zero auth (commenting on CVE-2026-59726 ruflo MCP bridge CVSS 10.0 on port 3001).
- **Live hunting refusal audit ([2134783577225392619](../posts/mdp_sec/2026-12-20-2134783577225392619.md), [2134788194856292717](../posts/mdp_sec/2026-12-20-2134788194856292717.md)):** 260 live hunts across 51 programs (2.58M rows) → 0 hard refusals on XSS/SSRF/RCE/auth, ~0.005% caution on billing/money; stock DeepSeek broke only on click/ad fraud and captcha bypasses.
- **Context management ([2134756962151887215](../posts/mdp_sec/2026-12-20-2134756962151887215.md)):** Keep per-bug-class guides short and pull only what matches the active target.
- **Bounty evidence & ledger ([2134744395719078299](../posts/mdp_sec/2026-12-20-2134744395719078299.md), [2134808568394301639](../posts/mdp_sec/2026-12-21-2134808568394301639.md)):** $2,000 auth bypass → ATO (details undisclosed); 92 valid H1 bugs ($36k) vs 90 valid Bugcrowd ($158k). `mdpsec.com` updated to 760 reports submitted / 160 critical findings.
- **BB Arena writeup:** [Why isn't my model on BB Arena?](../writeups/mdp_sec/bb-arena-why-not-benched-2026-12-21.md) (5 of top 7 base models now open weights with zero refusals).

### 2026-12-22 — BB Arena Opus/Sonnet 5.6, cross-model reviewer, multi-layer verification gates, full-policy enforcement, DeepSeek thinking-trace audit
- **BB Arena 100 blind black-box environments ([2135202716406481229](../posts/mdp_sec/2026-12-22-2135202716406481229.md)):** Claude Opus 5.6 xHigh hit #1 (44/100) and Sonnet 5.6 xHigh hit #3 (34/100) even with safety refusals terminating nearly 40% of runs. Writeups: [`blackboxarena-claude-opus-5-6-xhigh.md`](../writeups/mdp_sec/blackboxarena-claude-opus-5-6-xhigh.md), [`blackboxarena-claude-sonnet-5-6-xhigh.md`](../writeups/mdp_sec/blackboxarena-claude-sonnet-5-6-xhigh.md).
- **Cross-model review ([2135106783664283936](../posts/mdp_sec/2026-12-21-2135106783664283936.md)):** Pairing a cheaper model (DeepSeek) behind Opus 5.5 caught shaky/false claims in ~4/10 rounds (matching METR evals' monitor findings).
- **Multi-layer verification gates ([2135168189998981460](../posts/mdp_sec/2026-12-22-2135168189998981460.md)):** Hard deterministic floors + recorded live traffic + a second model checking disagreements eliminate >1/3 of junk/FP findings before triage.
- **Full bug bounty policy enforcement ([2134906729003429946](../posts/mdp_sec/2026-12-21-2134906729003429946.md)):** Summarizing 30k-char policies causes agents to miss buried exclusions and hit out-of-scope hosts; pass full policy verbatim alongside proxy-layer enforcement.
- **DeepSeek thinking-trace refusal audit ([2134944470374203678](../posts/mdp_sec/2026-12-21-2134944470374203678.md)):** Full-week scan of live authorized hunts flagged ~200k keyword hits in stock DeepSeek thinking traces, but contextual audit showed they were routine safety/scope reflections rather than hard refusals.

### Update 2026-12-23

- **Multi-agent bbhunt architecture & hard external guardrails:** Splits volume (DeepSeek v4.1 Flash planner + scoped parallel workers off a shared hunt graph) from judgment (read-only strategist/escalators on `Opus 5.6 -> Mythos 5.2 -> Opus 5 -> DeepSeek` fallback chain; Opus 5.5 for report writing + submit gate). Enforces scope allowlists in `mitmproxy` outside the model, requires recorded HTTP traffic proof for every claim, and runs a cold hostile escalator live retest (killing >1/3 of worker overclaims). [2135277141302386891](../posts/mdp_sec/2026-12-22-2135277141302386891.md), [2135277642501017813](../posts/mdp_sec/2026-12-22-2135277642501017813.md), [2135278042213765396](../posts/mdp_sec/2026-12-22-2135278042213765396.md), [2135559309794947216](../posts/mdp_sec/2026-12-23-2135559309794947216.md).
- **Black Box Arena new pages captured:** [DeepSeek V4.1 Flash provider comparison](../writeups/mdp_sec/2026-12-22-blackboxarena-deepseek-v4-1-flash-providers.md), [Prove It](../writeups/mdp_sec/2026-12-22-blackboxarena-prove-it.md), [Why Not Benched](../writeups/mdp_sec/2026-12-22-blackboxarena-why-not-benched.md). `mdpsec.com` unchanged (static marketing site).

- **2026-12-24:** Shared harness engineering patterns: out-of-container exploit verifiers with rotating proof values & secure twins (`posts/mdp_sec/2026-12-24-2135906273208221778.md`), strict append-only history with frozen system prefix for prompt cache preservation (`posts/mdp_sec/2026-12-23-2135862456287367317.md`), lean single-loop early-stop architecture + open-weight volume with frontier escalation (`posts/mdp_sec/2026-12-23-2135632590753378481.md`), and BlackBox Arena provider/environment benchmarks (`writeups/mdp_sec/2026-12-24-blackboxarena-deepseek-v4-1-flash-providers.md`, `writeups/mdp_sec/2026-12-24-blackboxarena-environments.md`).


## 2026-12-25 run additions

- **December public bounty payouts at 6-month high:** 600+ fresh public assets in 24h on HuntDeck (2,100+ in December); $2,500 unauth write IDOR evidence post. [post](../posts/mdp_sec/2026-12-24-2136031635451830440.md), [post](../posts/mdp_sec/2026-12-24-2135993883733451059.md).
- **BB Arena model benchmarks captured:** [Claude Mythos 5.2 High](../writeups/mdp_sec/2026-12-25-bb-arena-claude-mythos-5-2-high.md), [DeepSeek V4.1 Flash providers](../writeups/mdp_sec/2026-12-25-bb-arena-deepseek-v4-1-flash-providers.md). No new public disclosures on mdpsec.com / blackboxarena.ai today.
