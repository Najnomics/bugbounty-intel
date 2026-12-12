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
