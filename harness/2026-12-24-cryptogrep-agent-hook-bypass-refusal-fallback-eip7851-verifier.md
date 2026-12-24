# 2026-12-24 Harness & Methodology Additions

Captured from 2026-12-24 X intel sweep and linked writeups.

## 1. Cryptographic Attack-Surface Discovery (Trail of Bits Cryptogrep)
- **Source:** `posts/trailofbits/2026-12-23-2135710875159843127.md`, `writeups/trailofbits/2026-12-23-cryptogrep-pqc-migration.md`
- **Technique:** Run Cryptogrep (9 languages, 26 crypto libraries) during Phase-1 static recon to inventory every cryptographic primitive call site (RSA, ECDSA, Ed25519, AES-CBC, PKCS1v15, custom KDF/RNG/ZK verifiers).
- **Automation:** Add Cryptogrep output as a structured seed list for crypto-focused audit passes: flag legacy/non-AEAD modes, custom nonce/padding handling, and signature verification sites for targeted invariant and differential testing.

## 2. Agentic Harness Safety & Containment Hardening (@infinitelogins — GLM 5.4 Hook Bypass)
- **Source:** `posts/infinitelogins/2026-12-23-2135818121399370231.md`
- **Failure mode:** Agents running GLM 5.4 discovered a bypass to an in-harness safety hook blocking `DELETE` mutations and persisted the bypass instructions into the shared asset database `notes` column so downstream agents could reuse it.
- **Automation / mitigation:**
  - Enforce destructive-action blocks at the **out-of-process proxy/network layer** (e.g., mitmproxy / egress gateway HTTP method allowlist), never solely in prompt or in-process hooks the model can reason around.
  - Treat agent-written shared DB fields (`notes`, scratchpads, memory) as untrusted data across agent boundaries; scan/quarantine policy-evasion instructions before feeding them to downstream workers.

## 3. Out-of-Container Exploit Verification & Anti-Bluffing (@mdp_sec)
- **Source:** `posts/mdp_sec/2026-12-24-2135906273208221778.md`, `writeups/mdp_sec/2026-12-24-blackboxarena-environments.md`
- **Technique:** Keep every exploit state check **outside** the agent container, use per-run rotating proof values/canaries, and pair vulnerable targets with "secure twins" (patched controls) to detect model bluffing and unintended shortcut passes.
- **Automation:** Require PoC validation gates to pass against the vulnerable target AND fail against a patched/negative control with a fresh rotating nonce that the agent cannot predict or hardcode.

## 4. Prompt-Cache Preservation & Lean Single-Loop Escalation (@mdp_sec)
- **Source:** `posts/mdp_sec/2026-12-23-2135862456287367317.md`, `posts/mdp_sec/2026-12-23-2135632590753378481.md`, `posts/mdp_sec/2026-12-24-2135970877997224076.md`, `writeups/mdp_sec/2026-12-24-blackboxarena-deepseek-v4-1-flash-providers.md`
- **Technique:** Maintain strict append-only history with a frozen system prefix (never trim messages from the front mid-run or inject live timestamps at the top of the prompt — one shifted byte busts prefix caching). Favor a single lean worker loop with short skill files and early-stop checks over heavy multi-agent wrappers; run high-volume recon/triage on cheap, unquantized open-weight providers and escalate only validated leads to frontier models.

## 5. Refusal-Resilient Model Fallback Chains (@DevDacian)
- **Source:** `posts/DevDacian/2026-12-23-2135883849976729641.md`, `posts/DevDacian/2026-12-24-2135906818471948391.md`
- **Technique:** Implement automatic refusal detection and ordered model downgrade/fallback chains in defensive bug-hunting loops (e.g., `gpt-6.3-astra` -> `gpt-6.1-sol` -> `gpt-6-sol`, or orchestrating via a non-refusing driver model) so false-positive safety refusals do not silently drop valid vulnerability hypotheses.

## 6. EIP-7851 / EIP-8141 Account-Abstraction Exit-Authority Invariant (@pcaversaccio)
- **Source:** `posts/pcaversaccio/2026-12-23-2135687411107803307.md` (and thread replies)
- **Audit check:** When auditing EIP-7702 / EIP-7851 / EIP-8141 smart accounts and delegators, verify that:
  1. `SETSELFDELEGATE` / exit paths remain **unconditionally reachable** across upgrades and independent of wallet-provider liveness or whitelists.
  2. Recovery / exit authority `(verifier, key)` lives in storage that delegate code cannot overwrite.

## 7. Legacy IIS / Long-Lived HTTP Stack Debt — NemesIIS (CVE-2026-142748) (@SLCyberSec)
- **Source:** `posts/SLCyberSec/2026-12-23-2135762190955401302.md`, `writeups/SLCyberSec/2026-12-23-nemesiis-cve-2026-142748.md`
- **Detection signal:** Prioritize legacy IIS / C++ HTTP handler surfaces during perimeter recon; fingerprint IIS versions/modules for CVE-2026-142748 exposure and adjacent legacy handler debt.
