# 2026-12-11 harness additions — orjson native-ext OOB + key-cache poisoning, IIS CVE-2026-105519, Zebra P2P stalls, Vyper ABI-decode gas burn, frontend-tx scope, AI-workflow regressions

## Native-extension memory safety: `debug_assert!` guards (orjson CVE-2026-120505/120506)
- **Check:** in Rust/C extensions (PyO3, napi-rs, cgo), grep for `debug_assert!`/`assert` used as the ONLY bounds/capacity check before a write — release builds compile them out. Also per-element `reserve(size_of::<T>())` when the textual encoding of T can exceed that width (float64 JSON ≤24 bytes).
- **Trigger inputs:** deeply nested arrays to a serializer (`[[[[...]]]]` ≥ a few hundred levels), large NumPy float64 arrays with long reprs (e.g. `-1.2345678901234567e-308`), run under ASAN build.
- **Citations:** `writeups/trailofbits/unpatched-critical-vulnerabilities-in-orjson.md`, `writeups/trailofbits/cert-vu-691395-orjson-heap-oob-write.md`, `posts/trailofbits/2026-12-10-2130999790867488824.md`.

## Parser key/string cache poisoning across requests (orjson CVE-2026-111182)
- **Check:** any JSON/YAML/msgpack decoder with a process-wide key cache keyed by a weak hash and no full-string compare. Fuzz for hash collisions offline, then send `{"<colliding_key>":true}` after a request that cached a privileged key (`admin`, `role`, `is_staff`) → decoded as the privileged key.
- **Web harness:** Python targets using orjson (FastAPI `ORJSONResponse`, JWT claim parsing with `orjson.loads`) — when you control any claim/key name inside signed JSON, test colliding names; compare `json.loads` vs `orjson.loads` locally.
- **Citations:** `writeups/trailofbits/infrastack-cve-2026-111182-orjson-key-cache-collision.md`.

## IIS path-equivalence bypass of Forms-auth `<location>` rules (CVE-2026-105519, KEV)
- **Preconditions:** ASP.NET Forms auth (`.ASPXAUTH`, `ReturnUrl=` redirects) + config-based `<authorization>` on a path.
- **Probe set (per protected path that 302s to login):** cookieless segments `/(S(x))/path`, `/(A(x))/path`, `/(F(x))/path`; 8.3 short name `PATHNA~1`; trailing `.`/`%20`; `::$INDEX_ALLOCATION`; `%2e`/double-encode; case flip; `;` param. Diff 302 vs 200.
- **Recon helpers:** IIS tilde/short-name enumeration — also try the `OPTIONS` verb (HTTP.sys parses in kernel); shorten long NemesIIS paths via 8.3 names. Post-exploitation note: rotate machine keys.
- **Citations:** `writeups/irsdl/msrc-oob-iis-cve-2026-105519-guidance.md`, `writeups/irsdl/cert-eu-2026-024-iis-dotnet-httpsys.md`, `posts/irsdl/2026-12-10-2131111828361195855.md`, `posts/irsdl/2026-12-10-2131130057817297324.md`, `posts/irsdl/2026-12-10-2131132131346960492.md`.

## L1/L2 node P2P liveness: advertise-and-withhold, oversized `notfound`, stale sent-hash cache, unbounded fallback verification (Zebra)
- **Checks for any blockchain node (chain-halt class):**
  1. Does the downloader prefer peers that *advertised* (`inv`) a block over all others? Then N cheap advertisers that never answer can monopolise downloads (GHSA-g9wm-xjq3-x3c2).
  2. Are `notfound`/reject lists truncated (e.g. first 1,000 entries) before attribution? Put the target hash after the cap (GHSA-65g4-c4v4-9rfq).
  3. Is a "sent/seen" cache keyed only by block hash populated before validation and not rolled back on failure? Send same-header/different-body variant (ZIP-244 auth_digest edge) (GHSA-4m69-67m6-prqp).
  4. Batch-verify → per-item fallback queued unbounded on a shared pool, nested on the same stack → stack overflow (GHSA-64rh-c68m-hq57).
  5. Read loops that drain the whole buffer without yielding (flooding unsolicited `addr`) (GHSA-pp38-3hgc-wcc3); syncing node behind an upgrade bans honest peers on branch-ID mismatch (GHSA-65jc-h9m4-f844).
- **Citations:** `projects/zcash/advisories/ghsa-*.md` (5 new 2026-12-10), `writeups/ipwning/zellic-poisoned-sync-zcash-zebra-part1.md`.

## Vyper bounded ABI decode: MLOAD before bounds check → callee burns caller gas (GHSA-mjxq-g4r3-cvjf)
- **Check:** `extcall X(...).f(gas=N)` returning bounded dynamic types (`String[N]`, `Bytes[N]`, `DynArray`) or `abi_decode` on memory — a malicious callee returns a huge offset word (`1<<64`), caller memory-expands and OOGs; wrapping `try/catch`/`raw_call(revert_on_failure=False)` still loses 63/64 gas → griefing of keepers/liquidators/routers.
- **Citations:** `projects/ethereum/advisories/ghsa-mjxq-g4r3-cvjf.md`.

## DeFi frontend tx-integrity as Critical scope (Yearn on Immunefi)
- **Check:** URL/query/state params that change vault address, spender, amount or calldata displayed vs signed; token-metadata injection; XSS → wallet prompt manipulation. A frontend bug that changes the transaction shown is Critical "even if the contracts work".
- **Citations:** `writeups/immunefi/yearn-bug-bounty-scope-2026-12-10.md`, `posts/immunefi/2026-12-10-2131029675782885602.md`.

## AI-hunting workflow controls (0xvivekd $1M, mdp_sec BB Arena)
- Git-history regression pass: for each past security fix, re-check the invariant on HEAD (the $1M bug came from a later change that made safe code vulnerable). Require runnable PoC, no mocks, full cross-contract traces; iterate many clean runs on one asset.
- Model routing: cheap model (DeepSeek Flash) for bulk, strong model for verification; access-control/auth classes have the highest AI solve rates (26% / 18% on BB Arena) — automate those first.
- **Citations:** `posts/0xvivekd/2026-12-09-2130670317483995271.md`, `posts/mdp_sec/2026-12-11-2131232504807846127.md`, `posts/mdp_sec/2026-12-10-2131119259015057919.md`.

## Token balance quirk → pool credits phantom input (PREDICT/BNB, Telegram defendor_eng #2444)
- **Check:** AMMs that compute `amountIn = balanceOf(pool) - reserve` with tokens whose `balanceOf` reports 0 below a threshold or is otherwise non-monotonic; one zero-value tx drained 14.6 BNB.
- **Citations:** `telegram/defendor_eng/` message 2444.
