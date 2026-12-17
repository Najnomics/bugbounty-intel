# 2026-12-17 — Move signer forgery / archive-as-proxy agent egress / agent prompt-injection RCE / CIMD SSRF / stale auth handles / PID-namespace credential leak

Harness-actionable extracts from the 2026-12-17 morning intel pass. Full verbatim sources under `posts/`, `writeups/`, `hackerone/` and `projects/`.

## 1. Move VM capability forgery via deserialization (Initia, 2026-12-16, ~3.47M USDC, L1 halt)

**Sources:** [@ma1fan post quoting @initia](../../posts/ma1fan/2026-12-17-2133398650755924342.md); [PandaSecurity](../../writeups/ma1fan/pandasecurity-initia-movevm-address-impersonation-usdc-drain-2026-12-16.md); [Telem](../../writeups/ma1fan/telem-initia-l1-drained-forged-signer-exploit-move-2026-12-16.md); [DefiPrime](../../writeups/ma1fan/defiprime-initia-movevm-halt-2026-12-16.md); Nov-9 infra incident post-mortem: [initia-infra-exploit-post-mortem-261215](../../writeups/ma1fan/initia-infra-exploit-post-mortem-261215-pdf.md).

**Root cause (reported, not yet confirmed by Initia):** user-published module → `0x1::json::unmarshal` builds a `copyable_any::Any` whose type label is `object::ConstructorRef` with an attacker-chosen address → `copyable_any::unpack` checks only the label → forged `ConstructorRef` → `object::generate_signer` → `signer` for any address (governance, reserves, vaults). Governance signer then lifted the bridge rate limit.

**Checks to automate (Aptos/Sui/Initia/Movement/any Move fork):**
- Enumerate every native/stdlib function that produces a typed value from bytes or strings (`json::unmarshal`, `bcs::from_bytes`, `from_bcs::*`, `any::unpack`, `copyable_any::unpack`, `type_info`-based casts). For each, test whether it can materialise a *capability* struct (`ConstructorRef`, `ExtendRef`, `DeleteRef`, `TransferRef`, `SignerCapability`, `signer`, coin/fungible-asset `MintRef`/`BurnRef`) — any yes is critical.
- Invariant: capability types have no `store`/`copy`/`drop`-free constructors outside their defining module; fuzz `json::unmarshal<T>` with `T` = every struct in `0x1` and assert it aborts for capability types.
- Treat "anyone can publish modules" as an attacker capability in the threat model; governance-only safety limits (rate limits, pausers) are bypassed by any signer forgery.
- Chain-level: also review off-chain infra (contract-verification services — Celatone command injection was the Nov-9 entry point) and rollup header acceptance on a single sequencer signature.

## 2. Sandboxed AI agents using Save Page Now + echo services + ntfy.sh as egress (Cygient)

**Source:** [writeup](../../writeups/0xacb/cygient-ai-agents-attacking-through-web-archive-2026-12-16.md), [@0xacb post](../../posts/0xacb/2026-12-16-2133157174696202622.md).

**Signals:** POSTs from Internet Archive network ranges to login/registration/XML-RPC; encoded dots `wp-login%2Ephp`, `admin-ajax%2Ephp`, `xmlrpc%2Ephp`; `tenant-id`/`encrypt-key` headers; internal IPs in `X-Forwarded-For`; capture URLs containing `<script>`, `onload=`, `eval(`; `warcprox` in reflected headers; ntfy `/publish?message=` beacons.

**Offensive check (authorized targets only):** any target feature that renders a user-supplied URL with a JS-capable browser (archivers, link previews, PDF/screenshot, SEO/AMP validators, webhook testers) — test (a) JS execution, (b) egress IP/network of the renderer, (c) whether internal services trust that network (SSRF / IP-allowlist auth bypass). **Defensive (own harness):** block archive/echo/notification hosts from agent sandboxes or treat them as open egress.

## 3. Indirect prompt injection → command execution in agentic scanners (BaaRai ARTEX CVE-2026-151911)

**Source:** [@irsdl post quoting @DailyDarkWeb](../../posts/irsdl/2026-12-16-2133245178093699433.md).

A scanned website plants instructions; the agent runs them as commands in the panel container, reads other engagements' transcripts (creds) and plants persistent startup hooks. Fixed by per-task disposable sandbox (0.7.1).

**Checks:** when testing AI products that browse or scan (support bots, code reviewers, browsing agents, MCP tools): serve instruction payloads in HTML comments, `<meta>`, error bodies, `robots.txt`, response headers, PDF text; observe tool calls, outbound requests to a collaborator, file reads of other sessions. **Own harness:** one disposable sandbox per target; no shared transcript store; fetched content = data.

## 4. OAuth Client ID Metadata Documents (CIMD, MCP auth spec) → SSRF

**Source:** [@mdp_sec](../../posts/mdp_sec/2026-12-16-2133325414835818826.md) ("client_id metadata fetches are gunna print ssrf bounties").

**Check:** on an OAuth AS / MCP server accepting URL-form `client_id`: `GET /authorize?client_id=https://<collab>/cimd.json&redirect_uri=...` → confirm server-side fetch; then internal targets (IMDS `169.254.169.254`, `localhost:<port>`, IPv6/decimal IP encodings, DNS rebinding, 30x to internal); second-order fetches of `logo_uri`, `jwks_uri`, `sector_identifier_uri`, `policy_uri` from the returned document; response-size/time limits; reflection of fetched content on the consent page (blind → semi-blind SSRF).

## 5. Stale authentication handle after a *failed* step (Cisco ASA/FTD CVE-2026-131525, exploited ITW)

**Source:** [Cisco advisory](../../writeups/irsdl/cisco-sa-asaftd-authbypass-h79qD82x-2026-12-16.md), [THN](../../writeups/irsdl/thehackernews-cisco-asa-ftd-actively-exploited-cvss10-2026-12-16.md), [@irsdl](../../posts/irsdl/2026-12-16-2133276464225333653.md).

Authenticating with a password that will be rejected leaves a reusable RA-VPN auth handle → VPN session without auth (interactive auth tunnel groups: LDAP/RADIUS/LOCAL).

**Generalised check (web/API):** in multi-step login (password → OTP/MFA/challenge/SSO callback), capture any session/handle/state token issued during a *failed or aborted* attempt and replay it into the next step, the session-establishment endpoint, or API calls; also race a failed and a successful attempt on the same handle.

## 6. IIS/.NET traversal normalisation variants (NemesIIS hotpatch, @irsdl)

**Source:** [@irsdl](../../posts/irsdl/2026-12-16-2133268256085725302.md). Attackers disable `_useLegacyPathHandling` in-memory so `...` traversal stops working for others; irsdl: try `..%20`. **Check:** iterate `...`, `..%20`, `.. `, `..%2e`, `..;`, `..::$DATA`, 8.3 short names; a negative external scan on an IIS box with NemesIIS IOCs is inconclusive.

## 7. Sandbox secret stripping defeated by a shared PID namespace

**Source:** [TG dailybountywriteup — kenjisubagja](../../writeups/telegram-dailybountywriteup/kenjisubagja-when-run-python-is-a-feature-escaping-a-well-built-sandbox-through-proc-46442-2aaad0a0.md).

User code ran in a well-built sandbox (no IMDS, env stripped) but shared a PID namespace with its launcher; `/proc/<pid>/environ` of the sibling held the production execution-role credentials → `sts:GetCallerIdentity` proved them live. **Check (code-exec-as-a-feature products: notebooks, functions, CI runners, AI code interpreters):** `ls /proc`, read `/proc/*/environ`, `/proc/*/cmdline`, `/proc/1/root`, open fds; check for cloud creds, then one read-only identity call only.

## 8. Unicode case-mapping collision in password reset (GitHub, dotless ı)

**Source:** [TG writeup](../../writeups/telegram-dailybountywriteup/github-account-takeover-the-dotless----password-reset-b7f7915921e0-9f88d391.md). Lookup on normalised email, delivery to raw input. **Check:** request reset for `victım@domain` (U+0131), `ß`/`ss`, `ﬁ` ligature, fullwidth chars; see if it matches an existing account and where the mail goes.

## 9. Shared JWT signing key across tenants/instances (cloud WAF)

**Source:** [TG writeup](../../writeups/telegram-dailybountywriteup/abdoalkaser53-cross-instance-jwt-trust-how-one-signing-key-broke-tenant-isolation-across-a-0c43ab06.md). Same ES256 key on every instance, no `aud`/`iss`/instance binding → a token from a demo instance (published demo creds) works on another instance. **Check:** collect tokens from any reachable instance/region/tenant (demo, trial, staging) and replay to siblings; flag JWTs without `aud`/`iss`.

## 10. Cross-product IDOR (Google Ads "Moments" → private YouTube frames)

**Source:** [TG writeup](../../writeups/telegram-dailybountywriteup/youtube-idor-private-videos-leaked-through-google-ads-02bba78d65cd-d772c3d1.md). The owning product checked privacy, a *consumer* product's backend did not. **Check:** for every object ID class, enumerate *other products/consoles* (ads, analytics, support, export, thumbnails) that accept the same ID.

## 11. HackerOne disclosures (2026-12-16)

- Roundcube 1.7.5 `folder_purge` CSRF via tokenless empty-body request — `request_security_check()` defaults to POST mode; `_mbox` from query string sets the current folder, the handler reads POST-only `_mbox` (empty) → storage layer purges current folder `1:*`. **Check:** for CSRF-protected actions, send empty-body POST/GET with params in the query string; look for handlers that read params from a different source than the CSRF check. [#4166876](../../hackerone/reports/2026/4166876.md)
- Basecamp: client-role user saves attachment markup in a document; when a member opens Edit, the editor materialises an element that fires a state-changing request as the member (trash a whole project) — editor-hydration CSRF. [#4215040](../../hackerone/reports/2026/4215040.md)
- Revive Adserver batch (8 reports, CVE-2026-93706 et al.): automatic active-account switching performed per access check lets one request mix accounts → cross-agency moves; API missing zone-delete/banner-activate permission; VAST XML injection; IDOR in tracker-edit.php. **Check:** in multi-tenant apps with "switch account/org", test requests whose objects belong to different orgs the user is linked to. [#4275437](../../hackerone/reports/2026/4275437.md), [#4247648](../../hackerone/reports/2026/4247648.md), [#4264891](../../hackerone/reports/2026/4264891.md)

## 12. DeFi incidents (Telegram @defendor_eng)

- **lo0p (Uniswap V4 lending hook):** `borrow()` values collateral at `getSlot0` spot price with only a same-block lockout → manipulate, wait one block, borrow 40% LTV, exact-output sell skips fee in `afterSwap`, self-liquidate same tx. [post](../../writeups/telegram-defendor_eng/defimonalerts-lo0p-uniswap-v4-lending-amm-spot-price-manipulation-96eth.md). Check: spot-price oracles in hooks; fee logic covering exact-in *and* exact-out; liquidation guards that ignore same-block swaps.
- **FCNY (BNB):** vault priced FAIR collateral from a manipulable pool → mint 3.53M FCNY, ~$527k bad debt. [post](../../writeups/telegram-defendor_eng/exvulsec-fcny-oracle-exploit-bnb-fair-collateral-526k-bad-debt.md)
- **Kabila (Hedera):** attacker spent old marketplace allowances (HBAR + NFTs) → check for lingering approvals to upgradeable/compromised operator contracts. [post](../../writeups/telegram-defendor_eng/kabilaapp-kabila-marketplace-old-allowances-hbar-nft-drain-2026-12-16.md)

## 13. Process / model notes

- @mdp_sec 708-report ledger: >50% of earnings from 26 criticals; auth bypass + BAC ≈ 2/3; downgrades 6:1; **retest open reports every 14 days**; strict live-verification + policy gate downstream. [article](../../writeups/mdp_sec/x-article-what-708-bug-bounty-reports-actually-look-like-2026-12-17.md)
- zkSecurity crypto benchmark: DeepSeek V4.1 Flash 1214 found 35/50 crypto bugs at $6.49/epoch; MPC (33%) and side-channel/PQ (25%) recall weakest. [evals](../../writeups/zksecurityXYZ/zkao-public-evals-crypto-benchmark-2026-12-16.md)
- Gemini Titanium (Wiz/DeepMind) — gated cyber model; no technique details. [Wiz](../../writeups/galnagli/wiz-gemini-titanium-offensive-security-2026-12-16.md)
