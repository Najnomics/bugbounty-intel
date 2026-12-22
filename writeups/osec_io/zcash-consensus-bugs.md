# Zcash Zebra Consensus Bugs ($975,000 Bounty) — OtterSec (@osec_io)

- **Source:** https://osec.io/blog/zcash-consensus-bugs/
- **Captured:** 2026-12-22 (Africa/Lagos)
- **Author:** OtterSec (@osec_io)
- **Related X posts:** https://x.com/osec_io/status/2135065241658818802, https://x.com/osec_io/status/2135065255407759595

---

Page image: https://osec.io/_astro/banner-dark.D6fEj3Rc_Z2mi76O.jpeg

Breaking consensus in Zcash | OtterSec

# Breaking consensus in Zcash

 

 Sangsoo Kang 

Dec 21, 2026

In the first half of 2026, Zcash ran two independent full-node implementations. We reported six critical bugs where Zebra disagreed with zcashd on transparent signatures and block sigop limits. All six were patched by June, and none affect the network today.

 

In the first half of 2026, Zcash ran two full-node implementations side by side. zcashd was derived from Bitcoin Core, while Zebra was an independent implementation of the same protocol in Rust.<sup>1</sup> When two implementations disagree on whether a transaction or block is valid, nodes running each one can end up following different chains.

In April and May, we reported six vulnerabilities in Zebra that could have caused exactly this kind of split. Each was published as a critical security advisory. These findings contributed to the $975,000 in bug bounties awarded for our Zcash research.

By June, the Zebra team had patched all six, with no known exploitation on mainnet. The following month, Zakura launched just three days before zcashd reached end of life. As a fork of Zebra 5.0.0, Zakura, now the main client, shipped with all six fixes from day one. None of these issues affect the Zcash network today.

## Verifying transparent signatures

Four of our reports involve how Zebra verifies signatures on transparent transactions. A transparent input spends a previous output under conditions defined by that output’s script. To check a signature, the verifier first builds a digest, the sighash, from the transaction and its signing context. Consensus rules define both how the digest is computed and when it may be computed at all.

Zebra reused zcashd’s C++ script verifier through `libzcash_script`. In the affected versions, the C++ verifier requested each signature digest from `calculate_sighash`, a Rust callback that worked from Zebra’s own transaction data. Before returning a digest, the callback also had to check that the request was allowed under the rules for that transaction version.<sup>2</sup>

### 1. Lossy hash-type conversion

Each transparent signature carries a hash-type value that specifies which parts of the transaction it signs, such as all transparent outputs or only one particular output. Zebra decoded this value, then rebuilt its own internal hash type from two decoded pieces, the output-selection mode and the `ANYONECANPAY` input-selection flag.

`zebra-script/src/lib.rs`

163

let mut our_hash_type = match hash_type. signed_outputs() {

164

 zcash_script:: signature:: SignedOutputs:: All => HashType:: ALL,

165

 zcash_script:: signature:: SignedOutputs:: Single => HashType:: SINGLE,

166

 zcash_script:: signature:: SignedOutputs:: None => HashType:: NONE,

167

};

168

if hash_type. anyone_can_pay() {

169

 our_hash_type |= HashType:: ANYONECANPAY;

170

}

The rebuilt value could select the same fields as the original while losing bits of its encoding. That matters because the hash-type value is itself part of the signed message, and Zcash transaction versions 4 (V4) and 5 (V5) apply different rules to it.

For V4, the original value is serialized into the signature preimage. Two values can select the same transaction components and still contribute different bytes to the hash, so rebuilding the value could change the digest Zebra computed. A signature that zcashd accepted could then fail in Zebra.<sup>3</sup>

For V5, only six hash-type values are valid, so Zebra also had to check the original value before computing the digest. Decoding a recognizable output-selection mode does not prove that the original encoding was one of the allowed values. Zebra skipped that check and could continue with a signature operation that zcashd rejected.<sup>3</sup>

In short, the conversion could make Zebra reject a valid V4 spend, or accept a V5 spend that zcashd rejected. Zebra 4.3.1 fixed both by preserving the original V4 value and adding the V5 hash-type check in PR #10494.<sup>4</sup>

### 2. Stale signature digests across the FFI

The 4.3.1 fix added the missing V5 hash-type check. When that check failed, the Rust callback returned no digest, but the C++ signature checker kept going anyway.

On the Rust side, the result was either `Some(digest)` or `None`. The foreign function interface (FFI) bridge wrote the digest into a C++ output buffer for `Some(digest)` and left the buffer untouched for `None`. C++ read the buffer either way.

So when Rust rejected a request, the signature check could run against whatever digest an earlier request had left in the buffer. In the reported exploit, a script ran a successful `OP_CHECKSIGVERIFY` immediately followed by an `OP_CHECKSIG` with an undefined hash type. The first check filled the buffer, Rust returned `None` for the second, and the second check reused the first digest. Zebra could accept a spend that zcashd rejected.<sup>5</sup>

Zebra 4.4.0 kept the existing callback interface and added a Rust shim that replaces an internal `None` with a freshly generated random digest. The callback returns that dummy digest through the normal success path, so the bridge overwrites the buffer. A signature check against an unpredictable value fails with overwhelming probability.

`zebra-script/src/lib.rs`

235

Some(computed. unwrap_or_else(|| {

236

 use rand:: RngCore;

237

 let mut bytes = [0 u8; 32];

238

 rand:: rngs:: OsRng. fill_bytes(& mut bytes);

239

 bytes

240

}))

This fixes the stale buffer without adding an explicit error result to the C++ interface, and the same shim is still present in the 4.4.1 and 4.5.1 sources. zcashd, by contrast, returned `false` from its signature checker when digest calculation threw an exception.<sup>5</sup>

The bottom panel of the diagram below sketches a hypothetical interface that reports digest failures to C++ explicitly.

### 3. Missing SIGHASH_SINGLE output validation

Another check was missing before digest computation. `SIGHASH_SINGLE` signs only the transparent output at the same index as the input being verified. That output belongs to the current transaction, not to the previous output the input spends.

For V5, that corresponding output must exist, including when `SIGHASH_SINGLE` is combined with `ANYONECANPAY`. The requirement applies only to the output a given signature operation selects. Otherwise, a transaction can have different numbers of inputs and outputs.<sup>3</sup>

Zebra passed the request to its Rust hashing implementation without checking this condition. When the output was missing, the library hashed an empty output list and went on computing the signature digest.

`zcash_primitives/src/transaction/sighash_v5.rs`

103

if * input. index() < bundle. vout. len() {

104

 transparent_outputs_hash(&[& bundle. vout [* input. index()]])

105

} else {

106

 transparent_outputs_hash::< TxOut>(&[])

107

}

The empty slice became the output contribution, and the rest of the signature hash was computed as usual.

An attacker could sign this digest and make the signature check pass in Zebra, while zcashd failed the check before computing any digest. Zebra used the same verifier for both mempool admission and block validation.<sup>6</sup>

### 4. SIGHASH_SINGLE follow-up in Zebra 4.4.0

Our follow-up report revisited the missing-output condition from section 3. Zebra 4.4.0 already included the random-digest shim, but it still accepted this case.<sup>7</sup> The shim only replaced an internal `None`, and the missing-output case never produced one.

| Request | Internal result before the shim | Callback result in 4.4.0 |
| --- | --- | --- |
| A recognized digest failure | `None` | `Some(fresh random dummy digest)` |
| Missing corresponding output, with no precondition check | `Some(calculated digest)` | `Some(calculated digest)` |

Zebra 4.4.1 added the missing guard before digest computation. A V5 `SIGHASH_SINGLE` request without a corresponding output now returns an internal `None`, and the existing shim supplies the random dummy digest.

`zebra-script/src/lib.rs`

198

if self. transaction. version() >= 5

199

 && hash_type. signed_outputs()

200

 == zcash_script:: signature:: SignedOutputs:: Single

201

 && input_index >= self. transaction. outputs(). len()

202

{

203

 return None;

204

}

## Counting signature operations

Block validation also limits how many transparent signature operations (sigops) a block can contain. The count comes from static script analysis that follows consensus rules. It does not measure execution time or count signature checks that actually succeed.

Each transaction contributes in two ways. Legacy accounting scans the transaction’s input and output scripts. P2SH accounting additionally examines the redeem scripts revealed when P2SH outputs are spent, which requires looking up the previous outputs. Both counts go into the block total.

Block sigop total, based on zcashd’s legacy and P2SH counters

block sigops = sum of legacy and P2SH contributions from every transaction

Zebra’s block verifier compared its total against the consensus limit of 20,000 sigops.<sup>8</sup> Our next two reports concern what went into that total.

### 5. Coinbase and P2SH sigop undercounting

Zebra counted the coinbase transaction’s output scripts but skipped its input script. A coinbase input doesn’t spend a previous output, so it has no P2SH contribution, but its serialized input script still belongs in the legacy scan. Zebra’s script iterator left it out.

`zebra-script/src/lib.rs`

239

. filter_map(| input| match input {

240

 transparent:: Input:: PrevOut { unlock_script, .. } => {

241

 Some(unlock_script. as_raw_bytes())

242

 }

243

 transparent:: Input:: Coinbase { .. } => None,

244

})

Zebra also left P2SH sigops out of the total it returned to block verification. It did compute them for mempool policy, but `Response::Block.sigops` carried only the legacy count. The block verifier summed those responses and checked the limit against an incomplete total.<sup>9</sup>

Counting P2SH sigops in mempool policy didn’t enforce the block rule. A block received from a peer doesn’t need to pass through the local mempool, and the consensus limit applies to the sum across all of its transactions.

With these contributions missing, Zebra’s total could stay under the limit even when the correct count exceeded it, so Zebra would accept a block that zcashd rejected.<sup>9</sup>

Zebra 4.4.0 added the coinbase input script to legacy counting and included P2SH sigops in block responses.<sup>9</sup>

### 6. P2SH sigop overcounting

By Zebra 4.5.0, the P2SH contribution was part of the block total, so an error in the P2SH counter now affected block validation directly.

Zebra 4.5.0 changed that counter to fix a separate parser discrepancy, where the earlier Rust parser could stop scanning a redeem script at a point where zcashd kept counting. The fix replaced the Rust path with a C++ counting interface.<sup>10</sup> However, the replacement used legacy counting mode, while P2SH requires accurate mode.

Both modes analyze the script statically. They differ on `OP_CHECKMULTISIG` and `OP_CHECKMULTISIGVERIFY`. When the opcode immediately before is `OP_1` through `OP_16`, accurate mode counts the declared number of public keys, giving 1 to 16 sigops. Legacy mode always counts 20. The declared key count is separate from the number of signatures needed to authorize the spend.<sup>8</sup>

The result was the opposite of the undercount in section 5. A block could be within the real limit while Zebra’s inflated total exceeded it. Zebra would reject that valid block and then fail to follow any block built on top of it. Ordinary, valid P2SH multisig spends could trigger this once a miner put enough of them in a single block.<sup>11</sup>

Zebra 4.5.1 went back to the Rust accurate counter and updated the script dependency to pick up the parser fix.

`zebra-script/src/lib.rs`

1

let interpreter = get_interpreter(&|_, _| None, 0, true);

2

interpreter

3

 . legacy_sigop_count_script(& script:: Code(redeemed_bytes))

4

 . unwrap_or(0)

5

script:: Code(redeemed_bytes). sig_op_count(true)

Here, the `true` argument to `sig_op_count` selects accurate counting for the redeem script.

## What the disagreements meant for the network

Zebra could accept an invalid block and follow a chain that zcashd rejected. It could also reject a valid block, leaving affected nodes stuck while the rest of the network moved on.<sup>4</sup><sup>11</sup>

For an exchange or wallet backend, that could mean delayed deposit confirmations, or balances based on a chain the rest of the network rejected. An exchange could lose funds, for example, if it allowed withdrawals against a deposit that existed only on a chain it later abandoned. The advisories list potential double-spend attacks among the risks, though any actual loss would depend on the service’s settlement decisions and which chain it ended up following.<sup>5</sup>

## Disclosure timeline

| Section | Advisory | Reported | Advisory published |
| --- | --- | --- | --- |
| 1 | GHSA-8m29-fpq5-89jj | 2026-04-15 | 2026-04-17 |
| 2 | GHSA-gq4h-3grw-2rhv | 2026-04-23 | 2026-05-02 |
| 3 | GHSA-cwfq-rfcr-8hmp | 2026-04-15 | 2026-05-02 |
| 4 | GHSA-pvmv-cwg8-v6c8 | 2026-05-02 | 2026-05-04 |
| 5 | GHSA-jv4h-j224-23cc | 2026-04-15 | 2026-05-02 |
| 6 | GHSA-2prc-cj5x-4443 | 2026-05-29 | 2026-06-01 |

## Conclusion

Running two independent implementations of one protocol means every validation rule has to match exactly, down to how a single hash-type byte is encoded or how a multisig opcode is counted. Each of these six bugs sat at a point where Zebra’s behavior quietly drifted from zcashd’s, whether through a lossy conversion, a missing precondition, an FFI boundary, or a counting mode. We’re glad our research helped close these gaps and drew more security researchers’ attention to Zcash.

Thanks to the Zcash Foundation team for their quick responses and hard work on the fixes, and to the Zcash community for their support and encouragement.

## Footnotes

1. See the official zcashd deprecation notice. zcashd has reached end of life. Its final release, 6.20.0, hit its automatic end-of-support halt on July 18, 2026, and does not support NU6.3. Comparisons with zcashd in this article describe its historical validation behavior. ↩
2. The `libzcash_script` crate bundles a copy of zcashd’s C++ source, modified to support the callback API, and its README documents the source and the changes. The original FFI made C++ parse the full transaction even though Zebra already had it in Rust. A later refactoring kept script execution and signature checking in C++, moved the surrounding transaction handling to Rust, and supplied digests through a callback. See the Zebra 4.3.1 signature verifier, the script library’s FFI overview, and the refactoring context in GHSA-8m29-fpq5-89jj. ↩
3. ZIP 243, V4 signature hashing and ZIP 244, V5 signature hashing. The signature carries a one-byte hash-type value. V4 serializes the original value into a four-byte little-endian field in the signature preimage, while V5 uses a single byte. See also zcashd’s extraction of the value. ↩ ↩<sup>2</sup> ↩<sup>3</sup>
4. Hash-type handling: GHSA-8m29-fpq5-89jj, affected callback, and fix in PR #10494. The first code excerpt is from the affected Zebra callback at commit `a905fa19`. The hash-type diagram follows the hash-type decoder in zcash_script 0.4.3. Its digest labels are schematic, not real outputs from a complete signed transaction. ↩ ↩<sup>2</sup>
5. Stale sighash buffer: GHSA-gq4h-3grw-2rhv and mitigation in PR #10524. The shim excerpt comes from Zebra 4.4.0 and is also present in 4.5.1. For comparison, zcashd’s checker returns `false` when digest calculation throws an exception. A single failed signature check does not necessarily terminate every enclosing script. ↩ ↩<sup>2</sup> ↩<sup>3</sup>
6. Original V5 `SIGHASH_SINGLE` report: GHSA-cwfq-rfcr-8hmp. The output-hash excerpt is from the historical librustzcash implementation at commit `c3425f9c`. ↩
7. Follow-up: GHSA-pvmv-cwg8-v6c8 and PR #10542. The guard excerpt is from Zebra 4.4.1. The original advisory lists 4.4.0 as the patched version, but the follow-up shows that the condition was still unchecked in that release. PR #10542 adds the guard in 4.4.1. ↩
8. Reference sigop rules: zcashd’s legacy and P2SH counters, the two script-counting modes, and the block sigop limit. ↩ ↩<sup>2</sup>
9. Coinbase and P2SH undercount: GHSA-jv4h-j224-23cc, production fix in commit 4aee839d, and the Zebra 4.4.0 release. The iterator excerpt comes from the affected script iterator in Zebra 4.3.1. See also the affected response and block aggregation. ↩ ↩<sup>2</sup> ↩<sup>3</sup>
10. Preceding parser discrepancy: GHSA-gf9r-m956-97qx and the counter replacement in PR #10647. This earlier fix led to the section 6 bug and is separate from the six advisories covered in this article. ↩
11. P2SH overcount: GHSA-2prc-cj5x-4443 and the fix in PR #10657 for Zebra 4.5.1. The short diff shows the counting-mode correction with comments omitted. The same PR also updates `zcash_script` from 0.4.4 to 0.4.5 to include the parser fix. ↩ ↩<sup>2</sup>

© Otter Audits LLC 2026
