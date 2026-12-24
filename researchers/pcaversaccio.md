# @pcaversaccio

Index of captured posts and analysis (already-watched handle; index file created 17 Nov 2026). Verbatim posts: [`posts/pcaversaccio/`](../posts/pcaversaccio/).

## Daily update 2026-11-17

### EIP-8037 / EIP-8038: consensus compatibility ≠ application compatibility (gas invariants) (2026-11-16)

- Post: https://x.com/pcaversaccio/status/2122277228855836959 — verbatim: [`posts/pcaversaccio/2026-11-16-2122277228855836959.md`](../posts/pcaversaccio/2026-11-16-2122277228855836959.md)
- **Bug class:** Ethereum protocol change risk to immutable contracts (gas repricing, refunds, gasleft(), nested calls/reverts)
- **Root cause:** Glamsterdam gas-invariant review listed eight application assumptions affected; they were not first-class spec invariants and were reviewed late.
- **How it was found:** GitHub comment on ethereum/pm#2299 (saved: [writeups/pcaversaccio/ethereum-pm-2299-eip-8037-8038-discussion.md](../writeups/pcaversaccio/ethereum-pm-2299-eip-8037-8038-discussion.md)).
- **Takeaways / harness:** Flag contracts relying on gas stipends, `gasleft()` thresholds or refunds; fork-test under proposed schedules.

### 2026-11-21 — Zama FHE walkaway / CROPS critique
- **Signal:** Vendor-dependent FHE privacy fails walkaway when license grants no patent rights and commercial use needs vendor permission.
- **Takeaways:** Audit FHE/TEE privacy stacks for independent reimplementability, patent/license walkaway, maintainer succession, attestation independent of vendor keys.
- **Local:** [posts/pcaversaccio/2026-11-21-2124077434697846817.md](../posts/pcaversaccio/2026-11-21-2124077434697846817.md)

## 2026-12-10 run additions

### BN254 security warning (classical attackers) — Tornado Cash / privacy anonymity-set impact
- Thread: [`posts/pcaversaccio/2026-12-06-2129580532292002217.md`](../posts/pcaversaccio/2026-12-06-2129580532292002217.md)
- Advisory: [`projects/ethereum/advisories/bn254-security-warning-2026-12-06.md`](../projects/ethereum/advisories/bn254-security-warning-2026-12-06.md)

## 2026-12-12 run additions

### Ledger Bitcoin app < 2.6.0 Taproot nonce flaw (reply context)
- **Bug/class:** weak Schnorr nonce generation (TRNG-only, no BIP-340 synthetic nonce) → private keys of Taproot addresses with many signed inputs (~55+) recovered; drained in the wild Dec 1–10 2026. Fix commit e2efbae (silent in changelog). pcaversaccio criticises Ledger's security posture.
- Verbatim: [`posts/pcaversaccio/2026-12-11-2131332348746858933.md`](../posts/pcaversaccio/2026-12-11-2131332348746858933.md) · Sources: [`writeups/pcaversaccio/`](../writeups/pcaversaccio/) (Ledger advisory, full patch, Bitcoin Magazine, Cointelegraph, Crypto Briefing)


## 2026-12-19 run additions

- PQ account migration design for existing EOAs (EIP-7851/8141/8151, hybrid k1 AND leanSPHINCS): [post](../posts/pcaversaccio/2026-12-18-2133902101239738819.md); follow-up preferring simpler "bunker-mode EOAs": [post](../posts/pcaversaccio/2026-12-18-2133948011768140182.md). Linked [EIP PR 12932](../writeups/pcaversaccio/eip-pull-12932.md).

## 2026-12-20 update

- **Ethereum PQ migration complexity:** 5-post thread warning that post-quantum migration complexity is becoming a fundamental security risk for ordinary users, not merely an implementation detail. ([2134255990963138963](../posts/pcaversaccio/2026-12-19-2134255990963138963.md))

## 2026-12-23 run additions

- **EIP-8141 `set-delegate` / `SETSELFDELEGATE` lock-in risk:** Under current EIP-8141 specs, delegating an account to an arbitrary wallet transfers execution control without a protocol-guaranteed independent path to invoke `SETSELFDELEGATE` to return to `DEFAULT_ACCOUNT`. Also critiques bending account architecture around leanSPHINCS/leanPCS ID-based key binding. [post](../posts/pcaversaccio/2026-12-22-2135397353213530426.md).

- **2026-12-24:** Detailed EIP-7851/8141 irreversible wallet delegation lock-in and proposed an exit authority `(verifier, key)` in delegate-unwritable storage with unconditional `SETSELFDELEGATE` reachability. Post: `posts/pcaversaccio/2026-12-23-2135687411107803307.md`.
