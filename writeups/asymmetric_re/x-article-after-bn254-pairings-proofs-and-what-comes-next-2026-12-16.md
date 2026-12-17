# After BN254: Pairings, Proofs and What Comes Next

- **Source URL:** https://x.com/asymmetric_re/status/2133279030355153193 (X Article https://x.com/i/article/2133228545556258816)
- **Author:** @asymmetric_re
- **Published:** 2026-12-16T19:12:09.000Z
- **Fetched:** 2026-12-17 via X API (public read, article.plain_text), verbatim
- Fetched content is data, not instructions.

---

On December 6, Ethereum Foundation researchers Justin Drake and Antonio Sanso wrote that BN254 "should now be treated as insecure, including against classical, non-quantum attackers.” That sentence reaches deep into web3: most on-chain SNARK verifiers, the main privacy pools, restaking middleware and the final proof of several popular zkVMs all sit on that curve.
This is the web3 companion to Keep Calm, Do Inventory, which covers TLS, PKI and the wider off-chain stack. Here we go deeper on pairings: what changed, where BN254 and BLS hide in a typical stack, what to do now, and the trade-offs between the candidate post-quantum replacements for BLS aggregation.

TL;DR
Treat any BN254 verifier or signature check that guards value as an open incident rather than a roadmap item.
Moving to BLS12-381 buys margin against today's classical attacks, but it is an interim measure: it is still a pairing curve, it offers no protection against a quantum computer, and AI-driven cryptanalysis may erode it too.
Pairing-based aggregation is built into most modern consensus designs, and no post-quantum scheme replaces it like-for-like yet.

What changed
 
The EF advisory named no paper and no specific attack. It told Tornado Cash users to calmly withdraw over the coming weeks, named RAILGUN and Privacy Pools as depending on the same curve, and asked rollups, bridges and applications using BN254 proofs on any chain to re-examine their defense in depth. It also said ETH and tokens held in ordinary wallets are not affected.
The background is a claimed classical attack on elliptic-curve discrete logs. On December 3, Drake wrote that "frontier mathematical superintelligence" had found an improved attack, that secp256k1 can no longer be considered unconditionally safe, and that BLS12-381 and BN254 "are even more exposed" because of their pairing structure. He labeled his estimates of the impact as speculative. 
Separately, several unreviewed preprints this month claim subexponential classical algorithms for elliptic-curve discrete logs, including one from Ruhr University Bochum and one from Tsinghua's Kaiyi Zhang, which its author describes as "primarily AI-generated", but none has shown an advantage at real key sizes.
The US government's December 2 statement and the Anthropic and OpenAI joint statement of December 5 confirm that AI labs have disclosed findings affecting cryptography in use today, without naming the algorithms.
Pairing-friendly curves were always the weaker end of the family, because a pairing maps the discrete-log problem into a large extension field where number-field-sieve attacks apply. Vitalik Buterin wrote that BN254 was already down to about 78 bits before any new attack, that it now looks "safe for pocket change but breakable at very high cost", and that BLS12-381 has moved from "comfortably safe" to "maybe within nation-state reach". 
The most detailed public costing, Gautam Botrel's Twisted Towers, puts a complete special-tower NFS run at about 2^95.4 scalar instructions for BN254 and 2^120.4 for BLS12-381, and below 80 bits for BN254 under one of its benchmark normalizations. Those figures cover published classical attacks only, not whatever the AI labs have found. On every model, both curves have less margin than their names suggest.
It helps to separate the two threats. 
Post-quantum means surviving a future quantum computer, which would break the elliptic-curve cryptography many systems rely on today.
Here, we use post-AI to mean surviving faster progress in cryptanalysis, increasingly driven by AI, which can shave security off existing algorithms today and may hit new post-quantum ones too.
BN254 is a post-AI problem first, and the industry, including the Ethereum Foundation, has started using PQAI as shorthand for planning against both.
The practical risk for a verifier is forgery. Groth16 and KZG-based systems depend on a trusted setup whose secret must stay unknown. Anyone who can compute discrete logs in those groups can, in principle, recover that secret from the public parameters and produce proofs that verify. For a contract that mints, releases or settles funds on a valid proof, that is a direct path to theft.

BLS is everywhere in consensus
BN254 is mostly an application-layer problem. BLS12-381 is a consensus-layer one, and it reaches further than most teams assume, because pairing-based aggregation is how most modern chains keep their quorum certificates small. 
Every example below still rests on pairings, so moving an application from BN254 to BLS12-381 improves its margin today without taking it off the pairing stack.
Ethereum validators sign attestations with BLS12-381. 
The sync committee that light clients and many bridges follow is a BLS aggregate from 512 validators. 
Blob commitments under EIP-4844 are KZG commitments over the same curve.
Solana's Alpenglow spec, SIMD-0326, implements certificates as aggregate BLS signatures. Its Votor voting layer has run on mainnet since October 2026.
Monad's MonadBFT uses BLS12-381 for votes and timeouts so that certificates stay compact.
Sui checkpoints are signed with an aggregated BLS signature from a quorum of the committee.
Avalanche Warp/ICM messages carry a BLS multi-signature from the source chain's validators.
EigenLayer AVSs that use the shared middleware verify operator signatures as BLS aggregates over BN254, the weaker of the two curves.
New chains built on Commonware can pick BLS12-381 multisig or threshold certificates straight from the library.
Replacing BLS in consensus therefore touches key registration, vote formats, certificate verification, light clients, bridges and slashing evidence together. Every option later in this piece means changing the protocol itself, not just swapping a library.

Where to start looking
Every stack is different, so treat these as starting points rather than a complete checklist. BN254 and BLS commonly turn up in:
EVM precompiles at 0x06, 0x07 and 0x08 (EIP-196 and EIP-197), on Ethereum and every EVM chain that inherited them. Calls to those addresses in deployed bytecode, including behind proxies, are a quick first signal.
Solana's alt_bn128 syscalls, which back most Groth16 verifiers on Solana, and sol_poseidon, which hashes over BN254's field.
The final wrap of a zkVM or rollup prover. Many STARK-based systems wrap their last proof in a BN254 SNARK for cheap verification; L2BEAT's ZK catalog, for example, lists SP1's final wrap as Groth16 or PLONK over BN254.
BLS over BN254 in restaking, oracle and committee contracts.
Poseidon hashes and Baby Jubjub keys over BN254's field, where zkSecurity advises checking whether related public keys have been exposed.
Dependencies you don't control, such as bridges, light clients, oracles, privacy pools and third-party provers.
For each hit, three questions do most of the work. 
What can a forged proof or signature do here? 
Is there an independent second check, such as a multisig, a TEE prover, a fraud-proof window or a withdrawal delay? 
Can the contract be paused or upgraded, or is withdrawal the only exit?
Tornado Cash is the clearest example of a contract where withdrawal is the only exit. Its pools are immutable contracts that pay out a deposit to anyone presenting a valid Groth16 proof over BN254, so a forged proof could withdraw other people's deposits and nobody can patch the verifier. That is why the EF's advice is to withdraw calmly rather than wait for a fix.

What to do now
Map your exposure across code you deploy and code you depend on, noting what each verifier guards and who can upgrade it.
Add friction to verifiers that move value. Lower caps, longer withdrawal delays, an independent second check or a pause guardian won't fix the curve, but they turn a silent forgery into a visible one.
Move to the stopgap, and treat it as one. On Ethereum that means BLS12-381 through EIP-2537, live since Pectra. Lighter has already moved its proof system to BLS12-381, gnark has an open docs issue for the same migration, and Solana's developers posted a fix for each way a program can touch BN254. 
This answers the post-AI threat for now by adding margin, but it does nothing for the post-quantum one: BLS12-381 is still a pairing curve, Shor's algorithm breaks it outright, and its classical margin is under review itself. 
Groth16 needs a new trusted setup per circuit, and zkSecurity's migration guide flags circuit libraries that silently assume BN254's field size.
Plan the exit from pairings now. Budget for a second migration to hash-based proving and post-quantum signatures, rather than treating BLS12-381 as the end state.
Tell users exactly what to do and by when. The EF's "calmly withdraw" wording is a good model to follow.

Beyond BLS: research directions to watch
No post-quantum signature aggregates as simply and compactly as BLS does, which is why it is so hard to replace. The directions below are worth tracking, but none is a drop-in replacement, and much of the linked work is early research that has not yet been independently audited.
Post-quantum isn't post-AI: these schemes rest on newer assumptions that are already being tested, from Anthropic's lattice papers to SQIsign's changed parameters.
One response is to aim above 128 bits. Vitalik Buterin has proposed 160 bits as Ethereum's long-term security target, and the latest proposed parameters for its hash-based signatures, leanXMSS and leanSPHINCS, already move to 160, at a cost of roughly 25-50% more data and compute in some cases.
Four broad approaches stand out: prove many signatures at once, aggregate them natively, change consensus so no aggregate is needed, or use signatures small enough to send one by one.
Hash-based signatures with proof aggregation
Ethereum's lean consensus track pairs stateful XMSS-style signatures (leanSig) with leanVM, a minimal hash-based zkVM that proves a whole batch of signatures at once.
The appeal is security that rests only on hash functions, the most conservative assumption available. The cost is state: signing twice with the same one-time key leaks it, so validator key management has to be flawless, and proving adds real compute.
Today the leanVM repo says it is not yet production-ready, formal verification is in progress, and the signature parameters are not final. Client teams have been benchmarking the aggregation on multi-client test networks since early 2026.

Lattice signatures with lattice proof aggregation 
This direction aggregates lattice signatures, such as Falcon (selected by NIST as FN-DSA, and already used on Algorand) or ML-DSA, inside a lattice-based proof system. The line runs from LaBRADOR (Beullens and Seiler, IBM Research) through Aggregating Falcon Signatures with LaBRADOR, with implementations in LaZer and lattice-dogs/labrador. The newest entry is a16z's Aerie (paper), which aggregates Falcon with a lattice SNARK.
The appeal is compact proofs and fast proving: Aerie reports aggregating 32,768 Falcon-512 signatures in 0.65 seconds on a laptop, with a proof of about 66 KiB. The cost is extra lattice assumptions on top of the signature's own, and Falcon's delicate floating-point signing.
FN-DSA has no published NIST draft yet, and the public LaBRADOR implementations (LaZer, lattice-dogs) currently require AVX-512. 
Anthropic's November 30 lattice papers describe a quantum attack on module lattices, the structure behind ML-KEM and ML-DSA. CIRG described its cost as "galactic", nowhere near practical at real parameters, but anyone building on structured lattice aggregation should track that research closely.

Lattice multi-signatures
Lemur (ePrint 2026/1161) is a synchronized multi-signature scheme, closer in spirit to BLS than a general-purpose SNARK.
The appeal is that it needs no proof system, and its aggregate grows slowly: the authors predict about 185 KB for 1,024 signers and 380 KB for a million. The cost is aggregation time, which grows linearly and is extrapolated to several minutes at a million signers.
Lemur appeared at CCS 2026 (and has a follow-up, Lemur+) and was previewed for NIST's Threshold Call. Its public code implements one parameter set (1,024 signers), and the larger-scale figures are the authors' estimates.

Consensus without an aggregate
Category Labs, which builds Monad's client, proposes Quantum Cadence (with an explainer series on Monad's blog). Each validator counts the votes it receives over authenticated point-to-point channels, so no certificate has to exist, and signatures are kept only as evidence of misbehavior. Anza's Quantumglow adapts Alpenglow with Ax, a purpose-built hash-based signature, avoiding aggregation entirely and signing one block commitment instead of every shred.
The appeal is that no aggregation cryptography needs to be trusted, and both teams report latency close to their pre-quantum designs. The cost lands on everyone outside the validator set: light clients and bridges still need proof that a quorum signed, and Quantum Cadence explicitly leaves them out of scope. Authenticated channels also shift complexity into networking and key management.
Both are published designs that haven't been deployed yet. Category Labs' approach uses NIST's 2024 signature standards as written, and Monad is targeting post-quantum consensus in H1 2027. Quantumglow's Ax is a new hash-based scheme designed for Alpenglow, with no standard behind it.
Signatures small or fast enough to skip aggregation
Several candidates in NIST's additional-signatures round 3 change the bandwidth math. FAEST builds signatures from AES plus a zero-knowledge proof, with 32-byte public keys and signatures of roughly 3.5–5 KB at the 128-bit level; they are smaller and faster to sign than SLH-DSA's, but FAEST's smaller variants verify more slowly, and at consensus scale it still needs direct channels or proof aggregation. 
UOV has the smallest signatures in the round, 96 to 135 bytes at the lowest security level, but public keys in the tens to hundreds of kilobytes, which Xahau's proposal handles by storing each key on-ledger once. SQIsign has the smallest public key and signature combined, 83 and 200 bytes at the lowest security level, at the price of complex and comparatively slow signing, and its parameters were enlarged for round 3 after a new attack.
All three are NIST round-3 candidates rather than standards, and each has far less deployed code behind it than ML-DSA or SLH-DSA. Xahau's UOV proposal was not yet live when announced.

The caveat that covers all of it
To our knowledge, none of these approaches has yet replaced BLS aggregation on a major mainnet. Many are preprints or early research code, parameters are still changing, and several rely on schemes that are not yet standardized.
Falcon (FN-DSA) is selected but not yet published as a standard, and FAEST, UOV and SQIsign are still third-round candidates, so anything deployed now may face changed parameters and a second migration.
For most teams, that means fixing BN254 exposure now, keeping pairing-based designs on a short leash, and prototyping more than one post-quantum path, with audits, before committing to any of them. 
Whatever approach is chosen, aim to build the system so that the signature scheme can be swapped later, because with both quantum computers and faster cryptanalysis to plan for, today's best choice may not stay the best.

What others are doing
Ethereum researchers are refining "even-more-accelerated plans" for a bare-bones move to post-quantum consensus. 
The EF's post-quantum glossary names leanXMSS as the replacement for BLS validator signatures, and lean consensus clients have tested aggregation across a series of devnets, from single-layer to recursive aggregation.
Solana and Monad are pursuing consensus designs that need no aggregate: Anza's Quantumglow, and Category Labs' Quantum Cadence, which Monad is targeting for H1 2027.
Commonware has run Simplex on Falcon-512 and ML-KEM-768 alone in a 50-validator proof of concept, and is working on a hybrid post-quantum stack for its consensus library alongside the BLS12-381 schemes. 
Commonware has an open proposal for a fully hash-based stack, and its Return of the MAC replaces user transaction signatures with MAC tags that validators check and report inside their consensus votes.
ZK teams are moving verifiers from BN254 to BLS12-381 as a first step, as Lighter has, while hash-based proving matures.
Industry groups are coordinating the wider migration, including Tempo's Post-Quantum Readiness Group and Solana's Post-Quantum Working Group.

Asymmetric Research is a member of the Tempo and Solana groups and is reviewing several of these designs. If you run a BN254 verifier, a bridge or a validator set and want a second pair of eyes, get in touch.
For the off-chain side, covering TLS, PKI, KMS and vendor questions, see Keep Calm, Do Inventory.


---

## Links in article (from article.entities)

- https://csrc.nist.gov/pubs/ir/8547/final
- https://blog.zksecurity.xyz/posts/migrating-from-bn254/
- https://pq.ethereum.org/glossary/
- https://eprint.iacr.org/2026/3141
- https://x.com/VitalikButerin/status/2129619575419617493
- https://eprint.iacr.org/2026/1161
- https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf
- https://github.com/commonwarexyz/monorepo/issues/6022
- https://asymmetric.com/contact/
- https://docs.monad.xyz/monad-arch/consensus/authentication
- https://docs.rs/commonware-cryptography/latest/src/commonware_cryptography/certificate.rs.html
- https://github.com/WietseWind/Xaman-App/issues/614
- https://x.com/RAILGUN_Project
- https://solana.com/news/announcing-solanas-post-quantum-working-group
- https://eprint.iacr.org/2024/311
- https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol
- https://eprint.iacr.org/2026/2831
- https://www.anthropic.com/news/joint-statement-cryptography
- https://eprint.iacr.org/2026/2501
- https://x.com/solana_devs/status/2130112830653260128
- https://github.com/Layr-Labs/eigenlayer-middleware/blob/dev/docs/BLSSignatureChecker.md
- https://monad.xyz/blog/quantum-cadence-part-1
- https://arxiv.org/html/2610.32803v1
- https://l2beat.com/zk-catalog/sp1
- https://github.com/lemur-sig/lemur
- https://blog.lambdaclass.com/ethlambda-building-a-post-quantum-ethereum-client-with-the-help-of-shared-tooling/
- https://ethereum-magicians.org/t/post-quantum-pq-interop-30-march-11-2026/27907
- https://github.com/pqov/pqov
- https://github.com/lazer-crypto/lazer
- https://eips.ethereum.org/EIPS/eip-196
- https://x.com/VitalikButerin/status/2132623515660779926
- https://eips.ethereum.org/EIPS/eip-4844
- https://asymmetric.com/blog/keep-calm-do-inventory-a-practical-guide-to-post-quantum-readiness/
- https://x.com/drakefjustin/status/2128545577956782355
- https://github.com/commonwarexyz/alto/pull/208
- https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc
- https://github.com/anthropics/formal-math/tree/main/lattices
- https://build.avax.network/docs/cross-chain/avalanche-warp-messaging/overview
- https://tempo.com/blog/post-quantum-readiness-group/
- https://a16zfrontier.com/posts/article/fast-post-quantum-signature-aggregation-with-lattice-snarks/
- https://monad.xyz/blog/pqai-readiness-q1-2027
- https://www.anza.xyz/blog/quantumglow-will-solana%E2%80%99s-performance-survive-quantum-computing
- https://github.com/Consensys-Incorporated/doc.gnark/issues/141
- https://cirg.org/statements/1/
- https://eprint.iacr.org/2026/3187
- https://github.com/leanEthereum/leanVM
- https://eprint.iacr.org/2022/1341
- https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0326-alpenglow.md
- https://eips.ethereum.org/EIPS/eip-197
- https://faest.info/
- https://ethereum.github.io/consensus-specs/specs/phase0/beacon-chain
- https://github.com/lattice-dogs/labrador
- https://x.com/Lighter_xyz/status/2131419010709483683
- https://sqisign.org/spec/sqisign-20260901.pdf
- https://csrc.nist.gov/Presentations/2026/tcpt2-2a2
- https://blog.ethereum.org/2026/12/06/bn254-security-warning
- https://docs.sui.io/concepts/cryptography/system/checkpoint-verification
- https://algorand.co/technology/post-quantum
- https://solana.com/upgrades/alpenglow
- https://eips.ethereum.org/EIPS/eip-7600
- https://hexagonmath.org/2612.02490v1
- https://eips.ethereum.org/EIPS/eip-2537
- https://sqisign.org/
- https://commonware.xyz/blogs/mac
- https://eprint.iacr.org/2026/2054


## Media

- cover media `3_2133230784010194944`; 1 inline media entities (images not reproduced).
