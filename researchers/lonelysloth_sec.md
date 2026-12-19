# @lonelysloth_sec — LonelySloth

- X: [https://x.com/lonelysloth_sec](https://x.com/lonelysloth_sec) (id `1735770300766183424`, created 15 Dec 2023)
- Bio (Nov 2026): "Animal Intelligence realist. Security Researcher. @Immunefi Elite All Star."
- Immunefi: [immunefi.com/profile/LonelySloth](https://immunefi.com/profile/LonelySloth)
- Platforms: Immunefi
- Focus: ZK circuits and verifiers (self-described); broader Web3

Elite-level consistency is well supported by his own long posts. Individual bug writeups and program names were mostly not public in this pass.

## Methodology and claimed body of work

### ZK circuit and verifier hunting (2023–2024)

- **Claim (5 Jun 2026 post about the Zcash bug):** He did not hunt Zcash because he did not know it had a bounty program. He says that in 2023 he found **three similar ZK bugs, plus three others in verifiers**, all with loss-of-TVL impact. He "read every single line of circuit code (multiple times) that had an Immunefi BBP with max bounty >= 1M between 2023 and early 2024 and earned more than 1M from that effort, in just one year," and "made even more later."
- **Takeaways:** For ZK programs, line-by-line circuit reading still works. Verifiers are a second, related hunting ground. Knowing which programs even exist (and their max bounty) is part of recon — he explicitly missed Zcash and Solana by not knowing they had BBPs.
- **Source:** 5 Jun 2026 16:17 WAT — [post](https://x.com/lonelysloth_sec/status/2062916729676648907)

### Income concentration (not a bug writeup)

On 7 Dec 2025 he wrote that he had been paid for **dozens of criticals**, that the single top bounty was about one-third of total income, and that the top five bounties alone would still have been two-thirds of income and an Immunefi top-20 finish. [post](https://x.com/lonelysloth_sec/status/1997709908834439182)

### Caution on AI-for-hunting

On 8 Mar 2026 he described planting a "very definitely critical," somewhat atypical bug that contradicted a nearby comment. The model missed it, then talked itself out of it, then needed heavy nudging, then under-severed it. [post](https://x.com/lonelysloth_sec/status/2030545303607329178)

**Takeaway:** Use models, but do not outsource judgment on atypical, comment-contradicting bugs.

No program-named, root-cause-level bounty writeup was found in this pass.

## 2026-11-22/23 — Proof checkers as attack surface (Lean RH "proof")
- A 17M-line machine proof could carry payloads for checker bugs across Lean versions; "There is no such thing as 'inert export of the proof'." **Takeaway (ZK/FV):** treat proofs/circuits as adversarial checker input; differential-check kernels. Local: [post](../posts/lonelysloth_sec/2026-11-22-2124592826969428054.md).

## 2026-11-23 — Proof of False accepted by two Lean implementations
- Different bugs in two independent checkers both accepted the same false proof; multiple verifiers ≠ safety against adversarial (agent-generated, obfuscated) proofs.
- **Local:** [posts/lonelysloth_sec/2026-11-23-2124889596848992260.md](../posts/lonelysloth_sec/2026-11-23-2124889596848992260.md)

## 2026-12-11 run additions
- Liquid sidechain hack attributed to a rushed fix of a non-critical AI-surfaced issue ([post](../posts/lonelysloth_sec/2026-12-10-2131171584400638341.md)) — re-audit hot-fixes. PQ Bitcoin design takes (two-leaf taproot: script vs hash-based sig + script) ([post](../posts/lonelysloth_sec/2026-12-10-2131144423954436529.md)); skepticism on Anthropic/NSA crypto claims ([post](../posts/lonelysloth_sec/2026-12-10-2131090003354861725.md)).


## 2026-12-19 run additions

- Quote post (Shakespeare on AI).
