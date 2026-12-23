# Harness Signals — 2026-12-23

Defensive detection signals, invariants, and verification controls derived from 2026-12-23 disclosures, writeups, and researcher notes.

---

## 1. Bubblewrap / Container Sandbox Missing `--unshare-ipc` (Lean 4 Web Editor)

**Source:** [@trailofbits](../posts/trailofbits/2026-12-22-2135348456361197726.md) · [writeups/trailofbits/2026-12-22-escaping-the-lean-web-editors-sandbox.md](../writeups/trailofbits/2026-12-22-escaping-the-lean-web-editors-sandbox.md).

**Root Cause:**
Lean's web editor (`live.lean-lang.org`) spawned per-session Bubblewrap (`bwrap`) sandboxes without `--unshare-ipc`. Concurrent user sessions shared the same System V / POSIX IPC namespace, allowing one session's Lean code to read IPC messages created by another user's session. Patched by adding `--unshare-ipc`.

**Automated Harness Checks:**
- On any online code runner, proof playground, CI worker, or multi-tenant `bwrap`/container sandbox, audit the exact sandbox launch flags for full Linux namespace isolation (`--unshare-ipc`, `--unshare-pid`, `--unshare-net`, `--unshare-uts`, `--unshare-cgroup`, `--unshare-user`).
- Run a two-session cross-tenant probe testing SysV IPC (`msgget`/`shmget`/`ipcs`), `/dev/shm`, and abstract Unix domain sockets (`\0...`) for cross-session visibility.

---

## 2. Parenthesis-less XSS via ES2025 `using` + `Symbol.dispose` (66-char Bypass)

**Source:** [@garethheyes](../posts/garethheyes/2026-12-22-2135373736463257842.md) · [writeups/garethheyes/2026-12-22-xss-golfing-with-ai.md](../writeups/garethheyes/2026-12-22-xss-golfing-with-ai.md).

**Technique:**
Abuses JavaScript's explicit resource management (`using x = { [Symbol.dispose]: fn }`) and class-extension array initialization (`new class extends Array{0=1}`) to invoke `alert(1)` in 66 characters with **no spaces, quotes, parentheses, square brackets, backticks, or arrow functions**.

**Automated Harness Checks:**
- Add `using` / `Symbol.dispose` / `Symbol.asyncDispose` and `new class extends Array{...}` primitives to XSS WAF/filter bypass wordlists when targets strip `()`, `[]`, `` ` ``, quotes, spaces, and `=>`.
- For multi-layer encoded parameters, mirror Hackvertor's Smart Paste workflow: auto-detect nested encodings (URL/base64/hex/JSON/gzip) and wrap fuzz payloads inside the reconstructed encoding stack.

---

## 3. EVM Account Delegation Lock-In & Web-to-Wallet Tx Alteration

**Sources:**
- [@pcaversaccio](../posts/pcaversaccio/2026-12-22-2135397353213530426.md) (EIP-8141 `set-delegate` / `SETSELFDELEGATE`)
- [@immunefi](../posts/immunefi/2026-12-22-2135404754495021273.md) ($49,988 Critical — web app bug altering transactions sent from connected wallets)
- Telegram `defendor_eng` [#2492](../telegram/defendor_eng/) (SynFutures V3 Base ~$306K USDC flash-loan exploit) & [#2493](../telegram/defendor_eng/) (Bancor LM FND ~$13.9K live-reserve share-pricing manipulation)

**Automated Harness Checks:**
- **Account-abstraction / delegation audits (EIP-7702 / EIP-8141):** Verify an unconditional, wallet-independent revocation/escape path back to `DEFAULT_ACCOUNT` (`SETSELFDELEGATE`); flag delegated implementations that can brick or gate revocation.
- **Web3 dApp frontend-to-wallet pipelines:** Inspect transaction/calldata construction, API-supplied tx payloads, `postMessage`/iframe bridges, and DOM XSS sinks feeding `eth_sendTransaction` / WalletConnect signers.
- **DeFi share pricing:** Flag any vault/LM pool computing share mint/burn rates from live spot pool reserves manipulable via single-block flash loans.

---

## 4. Multi-Agent Security Harness Controls (@mdp_sec)

**Sources:**
- [@mdp_sec](../posts/mdp_sec/2026-12-22-2135277141302386891.md), [2135277642501017813](../posts/mdp_sec/2026-12-22-2135277642501017813.md), [2135278042213765396](../posts/mdp_sec/2026-12-22-2135278042213765396.md), [2135559309794947216](../posts/mdp_sec/2026-12-23-2135559309794947216.md)
- [Black Box Arena: DeepSeek V4.1 Flash Providers](../writeups/mdp_sec/2026-12-22-blackboxarena-deepseek-v4-1-flash-providers.md) · [Prove It](../writeups/mdp_sec/2026-12-22-blackboxarena-prove-it.md) · [Why Not Benched](../writeups/mdp_sec/2026-12-22-blackboxarena-why-not-benched.md)

**Controls to Adopt:**
1. **Out-of-model scope enforcement:** Enforce scope allowlists in an inline `mitmproxy` layer outside the LLM so agents can never send out-of-scope traffic.
2. **Recorded-traffic-first evidence discipline:** Every agent HTTP request/response is captured by `mitmproxy`; any finding claim lacking recorded HTTP response proof is rejected automatically.
3. **Hostile separation + independent live retest:** Scoped parallel workers share a hunt graph (avoiding single-session context bloat/tunnel vision), while a cold hostile escalator with zero sunk cost independently retests live traffic and checks full program policy (eliminating >1/3 of worker overclaims).
4. **Volume vs. judgment model split + refusal fallback:** Run high-throughput workers on zero-refusal models, and give read-only strategists/escalators an ordered fallback chain so safety refusals never stall a live hunt.

---

## 5. Access-Control Fail-Open & Web Logic Signals (HackerOne + Telegram)

**Sources:**
- HackerOne [#4157556](../hackerone/reports/2026/4157556.md) (Weblate: blocked user can still create components via `POST /create/component/` because `User.managed_projects` queries raw team memberships without consulting `UserBlock`).
- Telegram `dailybountywriteup` writeups: HubSpot RCE via HubL Expression Language injection, Uber $10K ATO via reset token leak, Shopify $15K store takeover via email race condition.

**Automated Harness Checks:**
- **Blocklist/ban bypass parity:** When a user is blocked/revoked at the project/org level, test every write/create wizard endpoint (not just read/API endpoints) for querysets that join raw membership tables while omitting block/suspension filters.
- **Template / EL injection & email-change races:** Probe custom template engines (HubL, Jinja, Freemarker, SpEL) for server-side expression evaluation and race concurrent email-update / password-reset token flows.
