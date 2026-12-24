# trailofbits — Trail of Bits (security research / audit firm)

Org account, in the watch list for OSS-vulnerability and Web3/crypto research. Not a bounty hunter per se, but a strong source of real-world bug patterns and tooling.

- Platforms / focus: OSS vulnerability research (Patch the Planet), audits, fuzzing, formal methods, Web3.

## Findings / notes

### Patch the Planet — 506 fixes / 100 CVEs across 75 OSS projects — 12 Nov 2026

- Posts: https://x.com/trailofbits/status/2120943246587392210 and https://x.com/trailofbits/status/2121009628855357931 — verbatim: [`posts/trailofbits/2026-11-12-2120943246587392210.md`](../posts/trailofbits/2026-11-12-2120943246587392210.md), [`posts/trailofbits/2026-11-12-2121009628855357931.md`](../posts/trailofbits/2026-11-12-2121009628855357931.md)
- Writeup (dashboard, full CVE list + recurring patterns): [`writeups/trailofbits/patch-the-planet-dashboard-2026-11.md`](../writeups/trailofbits/patch-the-planet-dashboard-2026-11.md)
- **Recurring patterns:** parser/capture DoS (truncated PDU closes whole session), unbounded-state memory exhaustion, vLLM multimodal amplification (request-controlled sizing before size guards), revision-pin drops (supply chain), curl cross-origin credential/cookie/TLS leakage, TLS state-machine bugs, AI-agent trust-boundary bugs (OpenClaw).
- Also released two open-source AI agent patch-generation plugins (distilled from Patch the Planet + Codex sessions).

## 2026-11-27 run additions

### Trailmark v0.9.0 — call-graph reachability for 8 verification languages
- Post: https://x.com/trailofbits/status/2125561387241857029 — [`posts/trailofbits/2026-11-25-2125561387241857029.md`](../posts/trailofbits/2026-11-25-2125561387241857029.md)
- Release / README: [`writeups/trailofbits/trailmark-v0-9-0-release.md`](../writeups/trailofbits/trailmark-v0-9-0-release.md), [`writeups/trailofbits/trailmark-readme.md`](../writeups/trailofbits/trailmark-readme.md)
- **Takeaway:** `uv tool install trailmark`; use `reachable_from` / `paths_between` (opt-in `edge_kinds`) to prioritise sinks fed by user input across Lean/Dafny/F*/Rocq/WhyML/TLA+/Tamarin/ProVerif + existing languages.

## 2026-12-11 run additions

### orjson unpatched criticals (heap OOB write RCE + key-cache poisoning priv-esc)
- **Bug:** CVE-2026-120505 / CVE-2026-120506 (OOB writes in `dumps()`), CVE-2026-111182 (key cache collision in `loads()`); orjson ≤3.13.0, no upstream fix; temporary fork `meteorjson`.
- **Root cause:** release-build-stripped `debug_assert!` bounds checks; 8-byte reservation for float64 JSON (≤24); weak-hash key cache without string compare persisting across calls.
- **How found:** Trail of Bits + OpenAI independently, using GPT-5.6 / GPT-6 / GPT-6 Cyber.
- **Takeaways:** audit native extensions for debug-only asserts; treat cross-request parser caches as poisoning surfaces.
- **Files:** [post](../posts/trailofbits/2026-12-10-2130999790867488824.md), [ToB writeup](../writeups/trailofbits/unpatched-critical-vulnerabilities-in-orjson.md), [CERT VU#691395](../writeups/trailofbits/cert-vu-691395-orjson-heap-oob-write.md), [CVE-2026-111182 page](../writeups/trailofbits/infrastack-cve-2026-111182-orjson-key-cache-collision.md), [python.org thread](../writeups/trailofbits/python-discuss-critical-unpatched-orjson.md).

## 2026-12-23 run additions

### Lean 4 web editor Bubblewrap sandbox escape (`--unshare-ipc` missing)
- **Bug class:** Container/sandbox isolation bypass (shared IPC namespace).
- **Root cause:** `live.lean-lang.org` launched per-session `bwrap` sandboxes without `--unshare-ipc`, letting one user's Lean session read IPC messages from another user's session. Fixed by adding `--unshare-ipc`. Found during Patch the Planet using GPT-5.6 Sol/Cyber.
- **Files:** [post](../posts/trailofbits/2026-12-22-2135348456361197726.md) · [writeup](../writeups/trailofbits/2026-12-22-escaping-the-lean-web-editors-sandbox.md).

- **2026-12-24:** Released **Cryptogrep** — scans code across 9 languages and 26 crypto libraries to map cryptographic usage for PQC migration and crypto attack-surface discovery. Post: `posts/trailofbits/2026-12-23-2135710875159843127.md`; writeup: `writeups/trailofbits/2026-12-23-cryptogrep-pqc-migration.md`.
