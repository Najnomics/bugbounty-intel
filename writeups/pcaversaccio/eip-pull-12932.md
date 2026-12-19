# eip-pull-12932

- **Source URL:** https://github.com/ethereum/EIPs/pull/12932
- **Fetched:** 2026-12-19
- **Researcher:** pcaversaccio
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

## Repository navigation

## Conversation


**[lightclient](/lightclient)**
    
              reviewed

[Dec 17, 2026](#pullrequestreview-6397642520)
                  

### 
            **[lightclient](/lightclient)**
    
      
      
      left a comment


There was a problem hiding this comment.

Checked this against lean-sphincs@27c690a4 and leanVM `bindings-v0.24.0`: sizes, the 900/920 count, the signing limits and the security statements all match, and both signatures in the mixed vector verify (leanVM's verifier accepts it too).

Three things before it can go in:

- it needs a rebase, the first three commits already landed with [#12931](https://github.com/ethereum/EIPs/pull/12931) so only ee55b43 is left
- `mixed-signatures.json` signs the Keccak hashes, so it has to be regenerated once [#12954](https://github.com/ethereum/EIPs/pull/12954) (SHAKE256) is in
- Example 4 writes the hash with `TXPARAM(0x08)` / `TXPARAM(0x10)`, which [#12958](https://github.com/ethereum/EIPs/pull/12958) removes. With that it's just 40 zero bytes for `msg`

Happy to approve after that.

[jxom](/jxom)added a commit to wevm/ox that referenced this pull request

[Dec 17, 2026](#ref-commit-becbfd3)
    

Proof frame data is now k || m || key || message || proof, with keys and messages of 32 to
64 bytes. A message of 32 or 40 zero bytes claims the 32- or 40-byte signature hash;
FrameProof models the 40-byte one as \`wide\`.
getSignPayload returns the first 32 bytes of shake256(0x06 || rlp(elided), 40), or all 40
with \`wide\`. The identifying hash keeps keccak over the 32-byte signature hash and the
witness hash, slicing proofs after each claim.
leanSPHINCS takes the 40-byte public key as its key and the 6772-byte signature of the
40-byte signature hash as its proof, for 23,600 execution gas ([ethereum/EIPs#12932](https://github.com/ethereum/EIPs/pull/12932)). The
intrinsic cost and calldata floor start at 9,000 gas ([ethereum/EIPs#12966](https://github.com/ethereum/EIPs/pull/12966)).
The EIP-8141 and EIP-8250 hash vectors come from ethereum/EIPs e20631d0, and #12932's mixed
signature vector checks both protocol verifiers. The reth e2e suite is skipped until a
hegota-devnet-1 client image exists.
Co-authored-by: jxom \<7336481+jxom@users.noreply.github.com>
Amp-Thread-ID: [https://ampcode.com/threads/T-01a27777-f040-7157-8f2f-ab10b0f9656a](https://ampcode.com/threads/T-01a27777-f040-7157-8f2f-ab10b0f9656a)

[jxom](/jxom)added a commit to wevm/ox that referenced this pull request

[Dec 17, 2026](#ref-commit-e095af5)
    

Port of the main change. Proof frame data is now k || m || key || message || proof, with
keys and messages of 32 to 64 bytes. A message of 32 or 40 zero bytes claims the 32- or
40-byte signature hash; FrameProof models the 40-byte one as \`wide\`.
getSignPayload returns the first 32 bytes of shake256(0x06 || rlp(elided), 40), or all 40
with \`wide\`. The identifying hash keeps keccak over the 32-byte signature hash and the
witness hash, slicing proofs after each claim.
leanSPHINCS takes the 40-byte public key as its key and the 6772-byte signature of the
40-byte signature hash as its proof, for 23,600 execution gas ([ethereum/EIPs#12932](https://github.com/ethereum/EIPs/pull/12932)). The
intrinsic cost and calldata floor start at 9,000 gas ([ethereum/EIPs#12966](https://github.com/ethereum/EIPs/pull/12966)).
The EIP-8141 and EIP-8250 hash vectors come from ethereum/EIPs e20631d0, and #12932's mixed
signature vector checks both protocol verifiers. The reth e2e suite is skipped until a
hegota-devnet-1 client image exists.
Co-authored-by: jxom \<7336481+jxom@users.noreply.github.com>
Amp-Thread-ID: [https://ampcode.com/threads/T-01a27777-f040-7157-8f2f-ab10b0f9656a](https://ampcode.com/threads/T-01a27777-f040-7157-8f2f-ab10b0f9656a)

[soispoke](/soispoke)

[force-pushed](/ethereum/EIPs/compare/ee55b43689c992616afdf5c4f83bf369ebd63d88..4cebdca7c381465dfe83f761be46786e8c63489c)the frame-leansphincs-40 branch from

[`ee55b43`](/ethereum/EIPs/commit/ee55b43689c992616afdf5c4f83bf369ebd63d88)to

[`4cebdca`](/ethereum/EIPs/commit/4cebdca7c381465dfe83f761be46786e8c63489c)

[Compare](/ethereum/EIPs/compare/ee55b43689c992616afdf5c4f83bf369ebd63d88..4cebdca7c381465dfe83f761be46786e8c63489c)

[December 17, 2026 22:40](#event-39782142714)

| thanks [@lightclient](https://github.com/lightclient), should be good now | 

| A native data point for the 23,500, since the text says it is not a client benchmark. I wrote verifiers for this parameter set (6,772-byte signature, 900 Keccak-256 calls, 920 permutations) in Rust and Go from the Python reference, generic over the Keccak-256 library, and timed them against C libsecp256k1 ECRECOVER in paired rounds. Implied gas is 3000 times the median ratio, two runs per machine: The fastest library on each machine gives 21,800 to 26,500, so 23,500 is about right for a client that uses the best Keccak for its CPU, and 13% low on Haswell. No library is fastest everywhere: the two that win on x86 are the slowest on the Axion, and go-ethereum's hasher is 25,100 to 29,700 on the three servers. No input costs more than a valid signature. Of the 27 invalid vectors in the reference repo's tests, 21 run the full 900 calls and are rejected at the root comparison; the other 6 stop earlier. Limits: the verifiers are not reviewed and are for timing only. They follow lean-sphincs at [`d06a1ad`](https://github.com/ethereum/EIPs/commit/d06a1adbbfb369bbe4a97c9db1e4b4df3e8bb544), eight commits after the pinned [`27c690a`](https://github.com/ethereum/EIPs/commit/27c690abbc96e4bec1d2a5e7af816c16d514804b); `formal/Scheme` is unchanged between the two. The laptop was busy during its runs (run-to-run within 5%, servers within 1%). Code, vectors and result files: [https://github.com/andreolf/mldsa-gas-bench#leansphincs-verification-with-different-keccak-libraries-2026-12-17](https://github.com/andreolf/mldsa-gas-bench#leansphincs-verification-with-different-keccak-libraries-2026-12-17) Disclosure: I work at MetaMask (Consensys). This is my own measurement, not a company position. | 

| Keccak-256 implementation | Apple M5 Max | Sapphire Rapids | Haswell | Axion (Neoverse V2) | 
|---|---|---|---|---|
| keccak-asm 0.1.9 | \~21,800 | \~24,500 | \~26,500 | \~36,300 | 
| RustCrypto sha3 0.12 | \~23,500 | \~23,900 | \~26,600 | \~42,800 | 
| tiny-keccak 2 | \~30,100 | \~29,900 | \~34,400 | \~23,800 | 
| go-ethereum `NewKeccakState` | \~41,700 | \~29,400 | \~29,700 | \~25,100 | 

[jflo](/jflo)added a commit to jflo/besu that referenced this pull request

[Dec 18, 2026](#ref-commit-b658ab9)
    

[ethereum/EIPs#12932](https://github.com/ethereum/EIPs/pull/12932) regenerated assets/eip-8141/mixed-signatures.json
for the SHAKE256 signature hashes. The verifier-level test took a
hand-derived copy of the two resolved claims and proofs, so it went
stale with every regeneration and never touched decoding or hashing.
Take the asset verbatim at 4cebdca7 and check it through the
transaction: decode it, match sigHash, wideSigHash and txHash, resolve
the secp256k1 claim to the 32-byte hash and the leanSPHINCS claim to
the 40-byte one, and verify both proofs with the real protocol
verifiers. A flipped bit in the leanSPHINCS proof fails at frame 1.
Drop the derived copy and its verifier-level test.
Co-Authored-By: Claude Opus 5.5 (1M context) \<noreply@anthropic.com>
Signed-off-by: Justin Florentine \<justin+github@florentine.us>

[realcodywburns](/realcodywburns)added a commit to chippr-robotics/fukuii that referenced this pull request

[Dec 19, 2026](#ref-commit-7c1f3e7)
    

…ifier 23,500 gas (B-1011) ([#2418](https://github.com/chippr-robotics/fukuii/pull/2418))
\* test(crypto): 160-bit leanSPHINCS vectors at lean-sphincs 27c690a4 (B-1011)
hegota-devnet-1 moves EIP-8141's LEANSPHINCS\_VERIFIER to the 160-bit scheme
([ethereum/EIPs#12932](https://github.com/ethereum/EIPs/pull/12932), open, head 4cebdca7): lean-sphincs 27c690a4, n 20,
heights 5.5.20, FORS 17x10, WOTS+C 40 chains with digit sum 375, context
leanSPHINCS:160-v1, 40-byte key and message, 6,772-byte signature. The
verifier input is 40 || 40 || pk || msg || sig (6,854 bytes), no
key == keccak256(pk) check, 23,500 gas.
Vectors, each checked against lean-sphincs evm/sphincs.py (run unmodified)
and leanVM py-lean-pq 0.25.0 (bindings-v0.25.0), all agree:
- crypto: Spec.lean's 6 verify vectors and keygen parts, the 37
  LeanSphincs.t.sol vectors, a 178-case sphincs.py differential corpus;
- eip8141: the leanSPHINCS frame of the EIP's mixed-signatures.json, and a
  152-case leanVM verifier corpus in the new layout.
The 144-bit e03316d directories are replaced. The fixture-driven
leanSPHINCS end-to-end tests are ignored (or filtered) until variable-length
claims land (B-1008) and tests-hegota-devnet@v1.0.0 is tagged.
Co-Authored-By: Claude Opus 5.5 \<noreply@anthropic.com>
Claude-Session: [https://claude.ai/code/session\_018fAfLMDcavakiqUeTQng6Q](https://claude.ai/code/session_018fAfLMDcavakiqUeTQng6Q)
\* feat(crypto): port leanSPHINCS to the 160-bit scheme, verifier at 23,500 gas (B-1011)
LeanSphincsParams pins lean-sphincs 27c690a43fef4df2077002ab50bbbd0fd5c79f49
(formal/Scheme/Spec.lean): N 20, layers 5, 5, 20, K 17, A 10, V 40, T 375,
MSG\_LEN 40, CONTEXT "leanSPHINCS:160-v1" (18 bytes), automated profile 20.
\`digest\` is the only non-parametric change: the FORS indices come from the
first 22 bytes of the digest, and the index from the next 4 bytes modulo
2^25 above the low 5 bits of byte 26, as Spec.lean reads it; the widths are
derived from the parameters. A valid signature costs 900 Keccak-256 calls
(920 permutations).
ProtocolVerifiers (EIP-8141 with [ethereum/EIPs#12932](https://github.com/ethereum/EIPs/pull/12932)): LeanSphincs gas
21,200 -> 23,500; leanSphincs(input) takes exactly 6,854 bytes led by 40, 40,
then verifies (pk, msg, sig) with the message unchanged and no
key == keccak256(pk) check. proofInput and proofFrameClaim are unchanged:
their claim layout is B-1008's.
The benchmark reads Spec.lean's standard vector in the new layout; its
pool-stage scenario is flagged stale until B-1008 and B-1018.
Co-Authored-By: Claude Opus 5.5 \<noreply@anthropic.com>
Claude-Session: [https://claude.ai/code/session\_018fAfLMDcavakiqUeTQng6Q](https://claude.ai/code/session_018fAfLMDcavakiqUeTQng6Q)
\* chore(hegota-devnet): py-lean-pq 0.25.0 and the 160-bit leanSPHINCS facts; CBOM entry (B-1011)
scripts/hegota-devnet pins py-lean-pq 0.25.0 (leanVM bindings-v0.25.0).
frames.py takes the scheme facts of [ethereum/EIPs#12932](https://github.com/ethereum/EIPs/pull/12932) only: the key is the
40-byte public key, the 40-byte msg is signed unpadded, the proof is the
6,772-byte signature, and a leanSPHINCS frame needs 23,600 gas. The claim
layout, the 40-byte signature hash and the test wallet are B-1008, B-1009
and B-1012; the README says which commands cannot run on devnet-1 until then.
security/cbom/crypto-assets.yaml: the leansphincs entry names lean-sphincs
27c690a4, leanSPHINCS:160-v1, the 159-bit single-user bound and 23,500 gas.
check\_drift.py and test\_cbom.py pass locally.
Co-Authored-By: Claude Opus 5.5 \<noreply@anthropic.com>
Claude-Session: [https://claude.ai/code/session\_018fAfLMDcavakiqUeTQng6Q](https://claude.ai/code/session_018fAfLMDcavakiqUeTQng6Q)
\* style: apply scalafmt
---------
Co-authored-by: Claude Opus 5.5 \<noreply@anthropic.com>
Co-authored-by: realcodywburns \<13103499+realcodywburns@users.noreply.github.com>

### This branch has not been deployed

[Learn more about bidirectional Unicode characters](https://github.co/hiddenchars)

The leanSPHINCS verifier now takes a 40-byte public key and a 40-byte message directly, without padding. The pinned parameters specify a 6,772-byte signature. The scheme is under audit.

The mixed vector signs the first 32 bytes of the SHAKE256 signing hash with secp256k1 and all 40 bytes with leanSPHINCS. Example 4 passes 40 zero bytes to

`HASCLAIM`, which resolves them to the full signing hash.
A full verification takes 900 Keccak-256 calls and 920 permutations. The proposed price is 23,500 gas, or 23,600 with warm access, based on the draft’s marginal hash rate rather than a native client benchmark.
