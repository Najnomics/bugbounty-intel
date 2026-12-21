# Harness Note — 2026-12-21: Unauthenticated & DNS-Rebound MCP Servers, Streaming LLM Stall Watchdogs, Multi-Model Crypto Evals, and Cross-Chain Lending Regressions

Generated: 2026-12-21 (Africa/Lagos). Actionable detection signals, probes, and harness controls derived from today's X posts, HackerOne disclosures, and Telegram writeups.

---

## 1. MCP Server Attack Surface: Unauthenticated Endpoints & Localhost DNS Rebinding

**Sources:**
- HackerOne [#3803830](../hackerone/) — *DNS rebinding in Discourse MCP allows use of server-held Discourse API privileges* (Critical, CVSS 9.6, disclosed 2026-12-20, reporter `avishaigonen`).
- [@mdp_sec](../posts/mdp_sec/2026-12-20-2134748475359412388.md) replying on `CVE-2026-59726` (CVSS 10.0, `ruflo` MCP bridge default Docker setup on port 3001 with zero auth → container shell + all env API keys): *"half the mcp endpoints i hit lately ship with zero auth"*.

**Root Cause:**
1. Network-exposed MCP HTTP/SSE bridges frequently deploy with zero authentication on default ports (`3001`, `3000`, `8000`, `8080`).
2. Localhost-bound MCP HTTP transports (`127.0.0.1:<port>/mcp`) accept unauthenticated JSON-RPC requests without validating `Host` or `Origin` headers, enabling any malicious webpage to use DNS rebinding to invoke server-held MCP tools with the victim's configured API keys/tokens.

**Automated Harness Checks:**
- **External recon probe:** Fingerprint MCP endpoints (`/mcp`, `/sse`, `/messages`, `/v1/mcp`) on discovered hosts and common bridge ports. Issue an unauthenticated JSON-RPC `{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"probe","version":"0.1"}}}` followed by `tools/list`. Flag any 200 JSON-RPC response returning tool schemas without an `Authorization` header.
- **Local/source-code audit check:** In any MCP HTTP/SSE server codebase, flag HTTP handlers accepting `POST /mcp` or `GET /sse` that lack (a) strict `Host` header allowlisting (`localhost`, `127.0.0.1`), (b) strict `Origin` allowlisting, and (c) bearer/session token verification.

---

## 2. Agentic Harness Reliability: Inter-Chunk Streaming Watchdog & End-of-Stream Sentinel

**Source:** [@mdp_sec](../posts/mdp_sec/2026-12-20-2134544331596083581.md).

**Root Cause:**
- Standard HTTP connect/request timeouts do not fire once a streaming SSE response opens cleanly; a silent mid-generation stall hung a planner call for 12 minutes and froze the entire hunt.
- Streams that drop mid-turn without an explicit end marker were silently parsed as completed agent turns, corrupting downstream planning state.

**Harness Controls:**
1. Enforce a per-chunk idle read timeout (e.g., 180s of silence between SSE bytes) on every streaming LLM client call.
2. Require the provider's explicit stream-end sentinel (`[DONE]` / `message_stop` / `finish_reason`) before accepting a turn; treat premature EOF without sentinel as a retriable transport error, never as a valid model response.

---

## 3. Dynamic Per-Target Playbook Retrieval & Empirical Refusal Telemetry

**Sources:**
- [@mdp_sec](../posts/mdp_sec/2026-12-20-2134756962151887215.md) (context management).
- [@mdp_sec](../posts/mdp_sec/2026-12-20-2134783577225392619.md) & [2134788194856292717](../posts/mdp_sec/2026-12-20-2134788194856292717.md) (260 live hunts, 51 programs, 2.58M rows; stock vs abliterated DeepSeek).

**Harness Controls:**
- **Selective playbook injection:** Never load the full bug-class library into an agent's context window. Keep each bug-class guide concise and inject only guides matching fingerprinted surfaces (e.g., OAuth, GraphQL, MCP, Hermes/React Native).
- **Model routing:** Keep stock weights for standard web/appsec/smart-contract hunting (0 hard refusals across 2.58M live trace rows, ~0.005% caution on billing/money adjacent flows); route to abliterated fallbacks only for empirically verified refusal edge cases (captcha bypasses, click/ad-fraud).

---

## 4. Cryptography / ZK Auditing: Low-Cost Multi-Model Ensembling

**Source:** [@zksecurityXYZ](../posts/zksecurityXYZ/2026-12-20-2134791428299440390.md) & [zkao Cryptography Vulnerability Evals](../writeups/zksecurityXYZ/zkao-cryptography-vulnerability-evals-2026-12-21.md).

**Signal:**
- Across 50 real bugs in ZK circuits, MPC, signatures, encryption, side channels, and post-quantum code (3 epochs, 1h/attempt):
  - **Mistral 5 Flash:** 33/50 bugs for $41.51 (tying Grok 4.6 at $354.55; 62% ZK, 73% signatures, 86% encryption).
  - **Mistral 5 Nano:** 31/50 bugs for $37.92, found 1 bug no other model found, and led side-channels / PQ / privacy 33% vs 13% median.
  - **Combined ensemble** across models reached 84% (42/50) vs 70% best single model (DeepSeek V4.1 Flash 1214).

**Harness Controls:**
- For ZK, signature, MPC, and side-channel audits, run cheap orthogonal models (DeepSeek V4.1 Flash + Mistral 5 Flash + Mistral 5 Nano) across multiple epochs rather than spending the entire budget on one expensive model.

---

## 5. Cross-Chain DeFi Lending Regression Checklist (EVM → TON / Move / Solana)

**Source:** [@kankodu](../posts/kankodu/2026-12-20-2134565118860218377.md) (linking Dec 19, 2026 EVAA Main Pool $1.21M TON exploit to his 2023 $100k Silo Finance bug [1669833829203476480](https://x.com/kankodu/status/1669833829203476480)).

**Harness Controls:**
- Maintain a cross-ecosystem lending-pool invariant checklist (share inflation / rounding, collateral factor / liquidation accounting, oracle staleness & price manipulation, borrow-cap / interest-accrual edge cases) and run it automatically on every new non-EVM lending protocol (TON, Move, Solana) where classic EVM bugs routinely recur.
