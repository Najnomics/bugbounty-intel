# @kobigurk (Kobi Gurkan)

Compiled 23 Nov 2026 (WAT). Watched for the ZK / cryptography layer; full verbatim archive in [`posts/kobigurk/ARCHIVE.md`](../posts/kobigurk/ARCHIVE.md).

## 2026-11-23 — Formal verification of Rust crypto/encoding code in Lean
- Points to his "conjuring proofs for cryptographic code" thread (arkworks + EthLib Lean spec) in reply to the post "Proving Rust code in Lean with Aeneas" (Ethereum encoding library).
- **Takeaway:** Aeneas (Rust→Lean via Charon) + executable Lean specs can prove Rust crypto/encoding code equivalent to a spec; unsupported features (loops, trait objects, unsafe) mark where manual review must focus.
- **Local:** [posts/kobigurk/2026-11-23-2124712979723874790.md](../posts/kobigurk/2026-11-23-2124712979723874790.md), [writeups/kobigurk/aeneas-proving-rust-in-lean-ethereum-encoding.md](../writeups/kobigurk/aeneas-proving-rust-in-lean-ethereum-encoding.md)

## 2026-12-12 run additions

### BN254 declared insecure — migration guidance + zkGolf
- **Class:** ZK / pairing-curve security (proof forgery if DLog falls; toxic-waste recovery). **Takeaways:** BN254-only-in-proof-system → swap prover/verifier + new setup (Groth16 phase-2 per circuit); scalar-field-coupled primitives (Poseidon, Baby Jubjub, Grumpkin) need non-native migration; circomlib `Sign`/`CompConstant`/`AliasCheck`/`Num2Bits_strict` assume p<2^254 and `Sign` silently misbehaves on BLS12-381. BLS12-381 is a stop-gap.
- Verbatim: [`posts/kobigurk/2026-12-11-2131392388278992907.md`](../posts/kobigurk/2026-12-11-2131392388278992907.md), [`…2131543169242460595`](../posts/kobigurk/2026-12-12-2131543169242460595.md) · Writeup: [`writeups/kobigurk/zksecurity-migrating-from-bn254.md`](../writeups/kobigurk/zksecurity-migrating-from-bn254.md)

## 2026-12-13 run additions

- First optimized zkGolf circuit results for non-native Poseidon and Baby Jubjub on BLS12-381/Flock ("practical though heavy" — migration-only), plus follow-up progress image. Bug class: ZK curve migration (BN254 deprecation). [post](../posts/kobigurk/2026-12-12-2131744906943021513.md), [repost](../posts/kobigurk/2026-12-12-2131745477246984512.md), [progress](../posts/kobigurk/2026-12-13-2131926127040168162.md). Takeaway: flag BN254-pinned verifiers; audit non-native field gadgets (limb range checks/carries) in migrated circuits.


## 2026-12-19 run additions

- Non-technical / commentary (Leap quote, Paradigm swarm scaling laws reply). Linked arXiv 2610.07447 saved: [arxiv](../writeups/kobigurk/arxiv-2610.07447.md).

## 2026-12-23 run additions

- Linked Anthropic `crypto-notes` note 000019 ("Walking Out of Minicrypt" — linear code equivalence / LESS signature scheme). [post](../posts/kobigurk/2026-12-22-2135487046181597385.md) · [writeup](../writeups/kobigurk/2026-12-22-anthropics-crypto-notes-000019-walking-out-of-minicrypt.md).


## 2026-12-25 run additions

- **Lean checker soundness vs completeness caching divergence (con-leche, leap):** Notes soundness proofs can diverge on completeness due to caching implementation choices. [posts](../posts/kobigurk/2026-12-25-2136298713408581945.md), [2136283829673558338](../posts/kobigurk/2026-12-25-2136283829673558338.md), [2136257473082167620](../posts/kobigurk/2026-12-25-2136257473082167620.md).
- **Linked writeups fetched:** [Matthew Green — A Requiem for Cryptography Research](../writeups/kobigurk/2026-12-24-matthew-green-requiem-for-cryptography-research.md); [ZK Podcast Ep. 423 — 2026 recap (quantum / AI cryptanalysis)](../writeups/kobigurk/2026-12-24-zk-podcast-423-2026-recap.md).
