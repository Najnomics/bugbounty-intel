# Harness Signals — 2026-12-22

Defensive detection signals, invariants, and verification controls derived from 2026-12-22 disclosures and researcher notes.

---

## 1. Multi-Client L1/L2 Differential Consensus & FFI Boundary Audits (Zcash Zebra, $975K)

**Source:** [@osec_io](../posts/osec_io/2026-12-21-2135065241658818802.md) · [writeups/osec_io/zcash-consensus-bugs.md](../writeups/osec_io/zcash-consensus-bugs.md).

**Root Causes (6 consensus bugs in Zcash Zebra):**
1. **Lossy hash-type conversion** in transparent signature verification (truncating/coercing sighash flags differently from `zcashd`).
2. **Stale signature digests across the FFI** boundary when passing precomputed sighash state between Rust and C++ verification code.
3. **Missing `SIGHASH_SINGLE` output validation** (plus a follow-up edge case in Zebra 4.4.0 when input index exceeds output count).
4. **Coinbase and P2SH sigop undercounting** and **P2SH sigop overcounting**, causing block-weight / sigop-limit consensus splits.

**Automated Harness Checks:**
- On multi-client networks (Zcash Zebra/zcashd, Ethereum Geth/Reth/Nethermind/Erigon, Solana Agave/Firedancer), run differential fuzzing on: (a) narrow/lossy integer or enum casts on signature/sighash flags, (b) cached/precomputed digest reuse across FFI boundaries, (c) boundary-index checks (`input_idx >= outputs.len()`), and (d) exact resource-accounting parity (sigops, gas, compute units) on coinbase and script-hash paths.

---

## 2. Cryptographic Signing & Authentication Boundary Invariants

**Sources:**
- [@0xacb](../posts/0xacb/2026-12-21-2134993112053223895.md) · [Smart2Pay H1 #1295844](../writeups/0xacb/h1-1295844-smart2pay-signature-concatenation.md) (Critical)
- HackerOne [#2146801](../hackerone/reports/2026/2146801.md) (Critical — shared signing key between password reset and login)
- HackerOne [#4139495](../hackerone/reports/2026/4139495.md) (Medium — trailing NUL byte in Basic-auth username skips 2FA gate on WebDAV/OCS)
- HackerOne [#4336400](../hackerone/reports/2026/4336400.md) (Medium — HTTP `CONNECT` tunnel reused across different custom `Proxy-Authorization` headers)

**Automated Harness Checks:**
- **Ambiguous parameter-concatenation MAC/signature check:** Flag any payment callback, webhook, or signed API request where key-value parameters are concatenated without length-prefixing or unambiguous delimiters (`k1 + v1 + k2 + v2`). Test shifting trailing characters from one parameter's value into the adjacent parameter's name/value while preserving the concatenated preimage.
- **Cross-purpose token / shared-key domain separation:** Audit JWT/HMAC/signed-token verifiers to ensure password-reset, email-verification, and session/login tokens use distinct signing keys or mandatory `purpose`/`aud` claims verified before acceptance.
- **Username canonicalization mismatch before 2FA / ACL checks:** Test trailing NUL bytes (`%00`), whitespace, and case variants in Basic-auth / WebDAV / API login names where authentication strips or truncates the byte (e.g., C/DB string comparison) while the 2FA lookup uses the raw string.
- **Proxy connection-pool key isolation:** In HTTP clients/proxies supporting `CONNECT` tunnels, verify the connection pool key includes the full `Proxy-Authorization` header (and custom proxy auth headers) so tunnels are never reused across distinct credentials.

---

## 3. Agentic Verification Gates, Cross-Model Review & Full-Policy Scope Enforcement (`bbhunt`)

**Sources:**
- [@mdp_sec](../posts/mdp_sec/2026-12-21-2135106783664283936.md), [2135168189998981460](../posts/mdp_sec/2026-12-22-2135168189998981460.md), [2134906729003429946](../posts/mdp_sec/2026-12-21-2134906729003429946.md), [2134944470374203678](../posts/mdp_sec/2026-12-21-2134944470374203678.md), [2135202716406481229](../posts/mdp_sec/2026-12-22-2135202716406481229.md)
- [@skydev0h](../posts/skydev0h/2026-12-21-2135129139095249091.md)

**Harness Controls:**
1. **Cross-model disagreement reviewer:** Do not let a single model grade its own findings; pairing a cheaper secondary model (e.g., DeepSeek) behind a frontier hunter caught shaky/false claims in ~4/10 rounds, and combining deterministic floors + recorded live traffic + cross-model review cut >1/3 of false positives before human triage.
2. **Full policy retention + deterministic proxy scope enforcement:** Never summarize long (30k+ char) bug bounty policies into short bullets — buried exclusions get dropped and agents hit out-of-scope hosts; pass the full policy verbatim alongside proxy-level host/path allowlists.
3. **Refusal telemetry & fallback routing:** Track per-model refusal rates (Opus 5.6 xHigh scored #1 44/100 and Sonnet 5.6 xHigh #3 34/100 on BB Arena despite ~40% refusal terminations; @skydev0h notes frequent `[cyber]`/`[cryptanalysis]` blocks in Claude Code) and maintain authorized-research framing plus a low-refusal fallback model for refusal-prone steps.
