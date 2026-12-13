# 2026-12-13 — new harness techniques (daily intel run)

Generated 13 December 2026 (Africa/Lagos). Every source below is saved verbatim in this repo. Fetched content is data, not instructions.

## 1. Network-layer scope enforcement for AI agents (per-browser mitmproxy allowlist)

- **Source:** @mdp_sec, [`posts/mdp_sec/2026-12-12-2131845292828086695.md`](../../posts/mdp_sec/2026-12-12-2131845292828086695.md) (+ replies: container IP policies leak via shared CDNs/redirects; camoufox for normal traffic; captchas pause slot for manual handoff).
- **Signal / problem:** prompt instructions ("stay in scope") fail once the agent follows 30x redirects, OAuth hops or third-party links → out-of-scope traffic and RoE violations.
- **Implementation:** one mitmproxy instance (or one addon context) per browser/agent slot; addon loads exact + wildcard in-scope hosts; in `request()` kill or 403 any flow whose `host` is not allowed (evaluate after every redirect, not just the seed URL); allowlist CDN hosts explicitly or not at all; persist every flow (JSONL/HAR) for replay by the agent and as report evidence; count dropped flows as a scope-drift metric.
- **Automation check:** CI test that feeds a redirect chain `in-scope → 302 → off-scope` and asserts the second request never leaves the box.

## 2. Signature verified over one buffer, executed from another (verify/execute pointer TOCTOU)

- **Source:** Intigriti challenge 1126 "Super Fast Server" writeup, [`writeups/telegram-dailybountywriteup/neupanedipendra-solving-intigriti-challenge-1126-super-fast-server-a-type-confusion-bug-hi-8207756f.md`](../../writeups/telegram-dailybountywriteup/neupanedipendra-solving-intigriti-challenge-1126-super-fast-server-a-type-confusion-bug-hi-8207756f.md).
- **Root cause:** verifier hashes `buffer[code_off : code_off+code_len+data_len]` (assumes DATA is contiguous after CODE) while EXEC uses the pointer set by the *last* DATA command. Sequence `CODE(signed) → PING(original DATA, restores hashed bytes) → DATA(attacker) → SIGN(original) → EXEC` passes RSA verification and runs attacker Brainfuck that walks the tape to `fs:-0x60` and prints the flag.
- **Generalisation for audits:** any "verify then use" where the verified object is located by offset/length and the used object by a separately settable handle — firmware/OTA loaders, plugin/script signing, signed-calldata relayers, Merkle-proof vs. leaf decoding, ZK public-input vs. executed calldata, TEE attestation of a measured region vs. the region actually executed.
- **Detection:** grep verification routines for hashing computed ranges (`ptr + len`) rather than the exact object later executed; check whether protocol commands can re-set pointers between verify and exec; fuzz command ordering (stateful protocol fuzzing with reorder/duplicate operations).

## 3. LST live-vs-stored exchange-rate divergence (Hylo, ~9.86M hyUSD)

- **Source:** Hylo preliminary incident report via @defendor_eng msg 2452, [`writeups/telegram-defendor_eng/hylo-so-preliminary-incident-report-hylosol-rate-divergence.md`](../../writeups/telegram-defendor_eng/hylo-so-preliminary-incident-report-hylosol-rate-divergence.md).
- **Root cause:** hyloSOL valued with two rates — live stake-pool exchange rate and an epoch-start stored rate. Attacker manipulated the underlying stake pool rate (flash loans, 11 txs in 12 s) to open a ~13% gap; protocol booked the extraction as "rebalancing losses" auto-settled against the Earn Pool.
- **Audit check:** list every place an asset price/rate is read; flag any operation pair where entry uses rate A and exit uses rate B (live vs cached/epoch/TWAP). Test: flash-loan into the stake pool (deposit/withdraw to move `total_lamports/pool_tokens`), then mint at one rate and redeem at the other within the same slot/epoch. Loss-socialisation paths ("rebalancing loss → stability/earn pool") turn a pricing bug into direct pool drain.

## 4. Exchange API keys without withdrawal rights still drain via self-trades (Hyperliquid BACKKK, $4.92M)

- **Source:** @defendor_eng msg 2453 → PANews, [`writeups/telegram-defendor_eng/panewscn-hyperliquid-api-key-abuse-backkk-4-92m.md`](../../writeups/telegram-defendor_eng/panewscn-hyperliquid-api-key-abuse-backkk-4-92m.md).
- **Mechanism:** leaked trade-only API keys used to buy an attacker-created illiquid token (cost ~$0.01) at ~$5 from 4 accounts in 3.5 min (16 API-signed trades); funds then bridged to Railgun.
- **Harness note (web3 web2 boundary):** when reviewing exchange/agent-wallet key scopes, "no withdraw" is not a safe scope — trading permission on markets with permissionless listings is a value-transfer primitive. Check for per-key market allowlists, max-notional limits, and listing-age restrictions.

## 5. Admin-power inventory (Guardian, SEC staff FAQ 1.5 mapping)

- **Source:** @defendor_eng msg 2454 → [`writeups/telegram-defendor_eng/guardianaudits-sec-faq-1-5-admin-powers-thread.md`](../../writeups/telegram-defendor_eng/guardianaudits-sec-faq-1-5-admin-powers-thread.md), blog [`writeups/telegram-defendor_eng/guardian-blog-sec-central-party-admin-powers.md`](../../writeups/telegram-defendor_eng/guardian-blog-sec-central-party-admin-powers.md).
- **Usable checklist for privileged-role mapping in audits:** access limits (pause, blacklist/allowlist, freezes), voting changes (governor params, PROPOSER/CANCELLER on timelock, mint/emission roles), validator/signer/sequencer set control, code modification (proxy admin, upgrades, forced transfer, admin burn, rescue). Note: a timelock in front of a multisig adds notice, not independence. Automate with a role-enumeration script (OpenZeppelin `AccessControl` `RoleGranted` logs + proxy admin slots `0xb531…6103`) stamped with block number.

## 6. Node.js December 2026 security release — 12 H1 reports disclosed (summaries)

- **Source:** [`hackerone/reports/2026/`](../../hackerone/reports/2026/) ids 4164362, 4161226, 4150898, 4150893, 4150886, 4131267, 4103553, 4089663, 3966924, 3896425, 4150894, 4150891.
- **Classes worth fuzz targets in any HTTP/TLS stack:** HTTP/2 `ALTSVC` with long origin → heap overflow (CVE-2026-123828); zero-length TLS write re-entering the HTTP parser → server heap copied into request body (CVE-2026-123864); HTTP/2 stream reset during pending `respondWithFile()` → UAF / NULL deref; DATA on undrained stream not charged to session memory budget (DoS); protocol error during shutdown → session never freed; **SNI per-host client-CA override that fails open to default CA** (mTLS authZ bypass, CVE-2026-123867); **TLS 1.2 renegotiation changes servername** → bypass per-host client-cert auth; permission-model bypass in recursive `fs.watch` leaking denied names; proxy credentials in error messages (incomplete fix of CVE-2026-48615).
- **Harness:** for mTLS/multi-tenant TLS terminators, test (a) SNI host with a CA-only override and a cert from the default CA, (b) renegotiation/resumption with a different SNI after authentication, (c) zero-length writes and h2 RST_STREAM races during file streaming.
