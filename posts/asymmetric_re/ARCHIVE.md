# @asymmetric_re — full verbatim X archive (security-relevant posts)

_Generated 2026-12-19 from the X API (full-archive search + timeline). Every post below is copied word-for-word; t.co links are expanded; quoted posts are inlined in full; media are listed with alt text when the author provided it. Posts are grouped by conversation (a thread = the author's root post followed by their own replies, oldest first). Groups are newest first. An agent without X access can rely on this file._

- Posts in this file: 150
- Conversations/threads: 76
- Oldest post captured: 2024-01-29
- Newest post captured: 2026-12-17


---

## 2026-12-17 · Thread · Is post-quantum all over your feed lately, but you’re not sure where to start?


### Post — @asymmetric_re — 2026-12-17 16:33 UTC (2026-12-17 17:33 WAT)

- URL: https://x.com/asymmetric_re/status/2133601410986229966
- Metrics (at fetch): bookmark 4, impression 1108, like 20, quote 3, reply 1, retweet 2

> Is post-quantum all over your feed lately, but you’re not sure where to start?
>
> Lead Security Engineer Magnus Woodgate (@u_0x8888) explains what happened and breaks down steps your team can take from today onward. [pic.x.com/LnK9imtsG0]

**Media:**
- photo: https://pbs.twimg.com/media/HZwQ4aSbEAEbXcy.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-12-17 16:33 UTC (2026-12-17 17:33 WAT)

- URL: https://x.com/asymmetric_re/status/2133601414010257528
- Metrics (at fetch): bookmark 1, impression 157, like 4, quote 0, reply 1, retweet 0

> https://asymmetric.com/blog/keep-calm-do-inventory-a-practical-guide-to-post-quantum-readiness/

**Links in post:** https://asymmetric.com/blog/keep-calm-do-inventory-a-practical-guide-to-post-quantum-readiness/


### Thread part 3 — @asymmetric_re — 2026-12-17 16:33 UTC (2026-12-17 17:33 WAT)

- URL: https://x.com/asymmetric_re/status/2133601415197294641
- Metrics (at fetch): bookmark 0, impression 141, like 2, quote 0, reply 0, retweet 0

> For more from Magnus, check out his recent talk at DSS in Mumbai:
> https://x.com/u_0x8888/status/2128438455206072451

**Links in post:** https://x.com/u_0x8888/status/2128438455206072451

**Quoted post (full text):**

    #### Quoted post — @u_0x8888 — 2026-12-03 10:37 UTC (2026-12-03 11:37 WAT)
    
    - URL: https://x.com/u_0x8888/status/2128438455206072451
    - Metrics (at fetch): bookmark 2, impression 731, like 9, quote 1, reply 0, repost 3
    
    > With all the recent crypto scares, a lot of people are taking a fresh look at hash-based PQC.
    >
    > Here's my talk at DSS this year on reviewing SLH-DSA (and JARDIN), covering what security practitioners should watch for in Ethereum's PQC migration and elsewhere:
    >
    > https://www.youtube.com/watch?v=m6GAHXkNEs8
    
    **Links in post:** https://www.youtube.com/watch?v=m6GAHXkNEs8
    


---

## 2026-12-16 · Post · ✍️ Written by @u_0x8888


### Post — @asymmetric_re — 2026-12-16 19:59 UTC (2026-12-16 20:59 WAT)

- URL: https://x.com/asymmetric_re/status/2133290978136191388
- Metrics (at fetch): bookmark 0, impression 79, like 2, quote 0, reply 0, retweet 0

> ✍️ Written by @u_0x8888


---

## 2026-12-16 · Post · https://x.com/i/article/2133228545556258816


Tags (automatic): Blockchain / L1-L2 / bridge, ZK, TEE / enclave, Memory corruption / native, AI-assisted hunting, Platform: HackerOne


### Post — @asymmetric_re — 2026-12-16 19:12 UTC (2026-12-16 20:12 WAT)

- URL: https://x.com/asymmetric_re/status/2133279030355153193
- Metrics (at fetch): bookmark 12, impression 2419, like 25, quote 5, reply 2, repost 5

> https://x.com/i/article/2133228545556258816
>
> [X Article — After BN254: Pairings, Proofs and What Comes Next — full text follows]
>
> On December 6, Ethereum Foundation researchers Justin Drake and Antonio Sanso wrote that BN254 "should now be treated as insecure, including against classical, non-quantum attackers.” That sentence reaches deep into web3: most on-chain SNARK verifiers, the main privacy pools, restaking middleware and the final proof of several popular zkVMs all sit on that curve.
> This is the web3 companion to Keep Calm, Do Inventory, which covers TLS, PKI and the wider off-chain stack. Here we go deeper on pairings: what changed, where BN254 and BLS hide in a typical stack, what to do now, and the trade-offs between the candidate post-quantum replacements for BLS aggregation.
>
> TL;DR
> Treat any BN254 verifier or signature check that guards value as an open incident rather than a roadmap item.
> Moving to BLS12-381 buys margin against today's classical attacks, but it is an interim measure: it is still a pairing curve, it offers no protection against a quantum computer, and AI-driven cryptanalysis may erode it too.
> Pairing-based aggregation is built into most modern consensus designs, and no post-quantum scheme replaces it like-for-like yet.
>
> What changed
>  
> The EF advisory named no paper and no specific attack. It told Tornado Cash users to calmly withdraw over the coming weeks, named RAILGUN and Privacy Pools as depending on the same curve, and asked rollups, bridges and applications using BN254 proofs on any chain to re-examine their defense in depth. It also said ETH and tokens held in ordinary wallets are not affected.
> The background is a claimed classical attack on elliptic-curve discrete logs. On December 3, Drake wrote that "frontier mathematical superintelligence" had found an improved attack, that secp256k1 can no longer be considered unconditionally safe, and that BLS12-381 and BN254 "are even more exposed" because of their pairing structure. He labeled his estimates of the impact as speculative. 
> Separately, several unreviewed preprints this month claim subexponential classical algorithms for elliptic-curve discrete logs, including one from Ruhr University Bochum and one from Tsinghua's Kaiyi Zhang, which its author describes as "primarily AI-generated", but none has shown an advantage at real key sizes.
> The US government's December 2 statement and the Anthropic and OpenAI joint statement of December 5 confirm that AI labs have disclosed findings affecting cryptography in use today, without naming the algorithms.
> Pairing-friendly curves were always the weaker end of the family, because a pairing maps the discrete-log problem into a large extension field where number-field-sieve attacks apply. Vitalik Buterin wrote that BN254 was already down to about 78 bits before any new attack, that it now looks "safe for pocket change but breakable at very high cost", and that BLS12-381 has moved from "comfortably safe" to "maybe within nation-state reach". 
> The most detailed public costing, Gautam Botrel's Twisted Towers, puts a complete special-tower NFS run at about 2^95.4 scalar instructions for BN254 and 2^120.4 for BLS12-381, and below 80 bits for BN254 under one of its benchmark normalizations. Those figures cover published classical attacks only, not whatever the AI labs have found. On every model, both curves have less margin than their names suggest.
> It helps to separate the two threats. 
> Post-quantum means surviving a future quantum computer, which would break the elliptic-curve cryptography many systems rely on today.
> Here, we use post-AI to mean surviving faster progress in cryptanalysis, increasingly driven by AI, which can shave security off existing algorithms today and may hit new post-quantum ones too.
> BN254 is a post-AI problem first, and the industry, including the Ethereum Foundation, has started using PQAI as shorthand for planning against both.
> The practical risk for a verifier is forgery. Groth16 and KZG-based systems depend on a trusted setup whose secret must stay unknown. Anyone who can compute discrete logs in those groups can, in principle, recover that secret from the public parameters and produce proofs that verify. For a contract that mints, releases or settles funds on a valid proof, that is a direct path to theft.
>
> BLS is everywhere in consensus
> BN254 is mostly an application-layer problem. BLS12-381 is a consensus-layer one, and it reaches further than most teams assume, because pairing-based aggregation is how most modern chains keep their quorum certificates small. 
> Every example below still rests on pairings, so moving an application from BN254 to BLS12-381 improves its margin today without taking it off the pairing stack.
> Ethereum validators sign attestations with BLS12-381. 
> The sync committee that light clients and many bridges follow is a BLS aggregate from 512 validators. 
> Blob commitments under EIP-4844 are KZG commitments over the same curve.
> Solana's Alpenglow spec, SIMD-0326, implements certificates as aggregate BLS signatures. Its Votor voting layer has run on mainnet since October 2026.
> Monad's MonadBFT uses BLS12-381 for votes and timeouts so that certificates stay compact.
> Sui checkpoints are signed with an aggregated BLS signature from a quorum of the committee.
> Avalanche Warp/ICM messages carry a BLS multi-signature from the source chain's validators.
> EigenLayer AVSs that use the shared middleware verify operator signatures as BLS aggregates over BN254, the weaker of the two curves.
> New chains built on Commonware can pick BLS12-381 multisig or threshold certificates straight from the library.
> Replacing BLS in consensus therefore touches key registration, vote formats, certificate verification, light clients, bridges and slashing evidence together. Every option later in this piece means changing the protocol itself, not just swapping a library.
>
> Where to start looking
> Every stack is different, so treat these as starting points rather than a complete checklist. BN254 and BLS commonly turn up in:
> EVM precompiles at 0x06, 0x07 and 0x08 (EIP-196 and EIP-197), on Ethereum and every EVM chain that inherited them. Calls to those addresses in deployed bytecode, including behind proxies, are a quick first signal.
> Solana's alt_bn128 syscalls, which back most Groth16 verifiers on Solana, and sol_poseidon, which hashes over BN254's field.
> The final wrap of a zkVM or rollup prover. Many STARK-based systems wrap their last proof in a BN254 SNARK for cheap verification; L2BEAT's ZK catalog, for example, lists SP1's final wrap as Groth16 or PLONK over BN254.
> BLS over BN254 in restaking, oracle and committee contracts.
> Poseidon hashes and Baby Jubjub keys over BN254's field, where zkSecurity advises checking whether related public keys have been exposed.
> Dependencies you don't control, such as bridges, light clients, oracles, privacy pools and third-party provers.
> For each hit, three questions do most of the work. 
> What can a forged proof or signature do here? 
> Is there an independent second check, such as a multisig, a TEE prover, a fraud-proof window or a withdrawal delay? 
> Can the contract be paused or upgraded, or is withdrawal the only exit?
> Tornado Cash is the clearest example of a contract where withdrawal is the only exit. Its pools are immutable contracts that pay out a deposit to anyone presenting a valid Groth16 proof over BN254, so a forged proof could withdraw other people's deposits and nobody can patch the verifier. That is why the EF's advice is to withdraw calmly rather than wait for a fix.
>
> What to do now
> Map your exposure across code you deploy and code you depend on, noting what each verifier guards and who can upgrade it.
> Add friction to verifiers that move value. Lower caps, longer withdrawal delays, an independent second check or a pause guardian won't fix the curve, but they turn a silent forgery into a visible one.
> Move to the stopgap, and treat it as one. On Ethereum that means BLS12-381 through EIP-2537, live since Pectra. Lighter has already moved its proof system to BLS12-381, gnark has an open docs issue for the same migration, and Solana's developers posted a fix for each way a program can touch BN254. 
> This answers the post-AI threat for now by adding margin, but it does nothing for the post-quantum one: BLS12-381 is still a pairing curve, Shor's algorithm breaks it outright, and its classical margin is under review itself. 
> Groth16 needs a new trusted setup per circuit, and zkSecurity's migration guide flags circuit libraries that silently assume BN254's field size.
> Plan the exit from pairings now. Budget for a second migration to hash-based proving and post-quantum signatures, rather than treating BLS12-381 as the end state.
> Tell users exactly what to do and by when. The EF's "calmly withdraw" wording is a good model to follow.
>
> Beyond BLS: research directions to watch
> No post-quantum signature aggregates as simply and compactly as BLS does, which is why it is so hard to replace. The directions below are worth tracking, but none is a drop-in replacement, and much of the linked work is early research that has not yet been independently audited.
> Post-quantum isn't post-AI: these schemes rest on newer assumptions that are already being tested, from Anthropic's lattice papers to SQIsign's changed parameters.
> One response is to aim above 128 bits. Vitalik Buterin has proposed 160 bits as Ethereum's long-term security target, and the latest proposed parameters for its hash-based signatures, leanXMSS and leanSPHINCS, already move to 160, at a cost of roughly 25-50% more data and compute in some cases.
> Four broad approaches stand out: prove many signatures at once, aggregate them natively, change consensus so no aggregate is needed, or use signatures small enough to send one by one.
> Hash-based signatures with proof aggregation
> Ethereum's lean consensus track pairs stateful XMSS-style signatures (leanSig) with leanVM, a minimal hash-based zkVM that proves a whole batch of signatures at once.
> The appeal is security that rests only on hash functions, the most conservative assumption available. The cost is state: signing twice with the same one-time key leaks it, so validator key management has to be flawless, and proving adds real compute.
> Today the leanVM repo says it is not yet production-ready, formal verification is in progress, and the signature parameters are not final. Client teams have been benchmarking the aggregation on multi-client test networks since early 2026.
>
> Lattice signatures with lattice proof aggregation 
> This direction aggregates lattice signatures, such as Falcon (selected by NIST as FN-DSA, and already used on Algorand) or ML-DSA, inside a lattice-based proof system. The line runs from LaBRADOR (Beullens and Seiler, IBM Research) through Aggregating Falcon Signatures with LaBRADOR, with implementations in LaZer and lattice-dogs/labrador. The newest entry is a16z's Aerie (paper), which aggregates Falcon with a lattice SNARK.
> The appeal is compact proofs and fast proving: Aerie reports aggregating 32,768 Falcon-512 signatures in 0.65 seconds on a laptop, with a proof of about 66 KiB. The cost is extra lattice assumptions on top of the signature's own, and Falcon's delicate floating-point signing.
> FN-DSA has no published NIST draft yet, and the public LaBRADOR implementations (LaZer, lattice-dogs) currently require AVX-512. 
> Anthropic's November 30 lattice papers describe a quantum attack on module lattices, the structure behind ML-KEM and ML-DSA. CIRG described its cost as "galactic", nowhere near practical at real parameters, but anyone building on structured lattice aggregation should track that research closely.
>
> Lattice multi-signatures
> Lemur (ePrint 2026/1161) is a synchronized multi-signature scheme, closer in spirit to BLS than a general-purpose SNARK.
> The appeal is that it needs no proof system, and its aggregate grows slowly: the authors predict about 185 KB for 1,024 signers and 380 KB for a million. The cost is aggregation time, which grows linearly and is extrapolated to several minutes at a million signers.
> Lemur appeared at CCS 2026 (and has a follow-up, Lemur+) and was previewed for NIST's Threshold Call. Its public code implements one parameter set (1,024 signers), and the larger-scale figures are the authors' estimates.
>
> Consensus without an aggregate
> Category Labs, which builds Monad's client, proposes Quantum Cadence (with an explainer series on Monad's blog). Each validator counts the votes it receives over authenticated point-to-point channels, so no certificate has to exist, and signatures are kept only as evidence of misbehavior. Anza's Quantumglow adapts Alpenglow with Ax, a purpose-built hash-based signature, avoiding aggregation entirely and signing one block commitment instead of every shred.
> The appeal is that no aggregation cryptography needs to be trusted, and both teams report latency close to their pre-quantum designs. The cost lands on everyone outside the validator set: light clients and bridges still need proof that a quorum signed, and Quantum Cadence explicitly leaves them out of scope. Authenticated channels also shift complexity into networking and key management.
> Both are published designs that haven't been deployed yet. Category Labs' approach uses NIST's 2024 signature standards as written, and Monad is targeting post-quantum consensus in H1 2027. Quantumglow's Ax is a new hash-based scheme designed for Alpenglow, with no standard behind it.
> Signatures small or fast enough to skip aggregation
> Several candidates in NIST's additional-signatures round 3 change the bandwidth math. FAEST builds signatures from AES plus a zero-knowledge proof, with 32-byte public keys and signatures of roughly 3.5–5 KB at the 128-bit level; they are smaller and faster to sign than SLH-DSA's, but FAEST's smaller variants verify more slowly, and at consensus scale it still needs direct channels or proof aggregation. 
> UOV has the smallest signatures in the round, 96 to 135 bytes at the lowest security level, but public keys in the tens to hundreds of kilobytes, which Xahau's proposal handles by storing each key on-ledger once. SQIsign has the smallest public key and signature combined, 83 and 200 bytes at the lowest security level, at the price of complex and comparatively slow signing, and its parameters were enlarged for round 3 after a new attack.
> All three are NIST round-3 candidates rather than standards, and each has far less deployed code behind it than ML-DSA or SLH-DSA. Xahau's UOV proposal was not yet live when announced.
>
> The caveat that covers all of it
> To our knowledge, none of these approaches has yet replaced BLS aggregation on a major mainnet. Many are preprints or early research code, parameters are still changing, and several rely on schemes that are not yet standardized.
> Falcon (FN-DSA) is selected but not yet published as a standard, and FAEST, UOV and SQIsign are still third-round candidates, so anything deployed now may face changed parameters and a second migration.
> For most teams, that means fixing BN254 exposure now, keeping pairing-based designs on a short leash, and prototyping more than one post-quantum path, with audits, before committing to any of them. 
> Whatever approach is chosen, aim to build the system so that the signature scheme can be swapped later, because with both quantum computers and faster cryptanalysis to plan for, today's best choice may not stay the best.
>
> What others are doing
> Ethereum researchers are refining "even-more-accelerated plans" for a bare-bones move to post-quantum consensus. 
> The EF's post-quantum glossary names leanXMSS as the replacement for BLS validator signatures, and lean consensus clients have tested aggregation across a series of devnets, from single-layer to recursive aggregation.
> Solana and Monad are pursuing consensus designs that need no aggregate: Anza's Quantumglow, and Category Labs' Quantum Cadence, which Monad is targeting for H1 2027.
> Commonware has run Simplex on Falcon-512 and ML-KEM-768 alone in a 50-validator proof of concept, and is working on a hybrid post-quantum stack for its consensus library alongside the BLS12-381 schemes. 
> Commonware has an open proposal for a fully hash-based stack, and its Return of the MAC replaces user transaction signatures with MAC tags that validators check and report inside their consensus votes.
> ZK teams are moving verifiers from BN254 to BLS12-381 as a first step, as Lighter has, while hash-based proving matures.
> Industry groups are coordinating the wider migration, including Tempo's Post-Quantum Readiness Group and Solana's Post-Quantum Working Group.
>
> Asymmetric Research is a member of the Tempo and Solana groups and is reviewing several of these designs. If you run a BN254 verifier, a bridge or a validator set and want a second pair of eyes, get in touch.
> For the off-chain side, covering TLS, PKI, KMS and vendor questions, see Keep Calm, Do Inventory.
>
> [Links in article: https://csrc.nist.gov/pubs/ir/8547/final, https://blog.zksecurity.xyz/posts/migrating-from-bn254/, https://pq.ethereum.org/glossary/, https://eprint.iacr.org/2026/3141, https://x.com/VitalikButerin/status/2129619575419617493, https://eprint.iacr.org/2026/1161, https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf, https://github.com/commonwarexyz/monorepo/issues/6022, https://asymmetric.com/contact/, https://docs.monad.xyz/monad-arch/consensus/authentication, https://docs.rs/commonware-cryptography/latest/src/commonware_cryptography/certificate.rs.html, https://github.com/WietseWind/Xaman-App/issues/614, https://x.com/RAILGUN_Project, https://solana.com/news/announcing-solanas-post-quantum-working-group, https://eprint.iacr.org/2024/311, https://ethereum.github.io/consensus-specs/specs/altair/light-client/sync-protocol, https://eprint.iacr.org/2026/2831, https://www.anthropic.com/news/joint-statement-cryptography, https://eprint.iacr.org/2026/2501, https://x.com/solana_devs/status/2130112830653260128, https://github.com/Layr-Labs/eigenlayer-middleware/blob/dev/docs/BLSSignatureChecker.md, https://monad.xyz/blog/quantum-cadence-part-1, https://arxiv.org/html/2610.32803v1, https://l2beat.com/zk-catalog/sp1, https://github.com/lemur-sig/lemur, https://blog.lambdaclass.com/ethlambda-building-a-post-quantum-ethereum-client-with-the-help-of-shared-tooling/, https://ethereum-magicians.org/t/post-quantum-pq-interop-30-march-11-2026/27907, https://github.com/pqov/pqov, https://github.com/lazer-crypto/lazer, https://eips.ethereum.org/EIPS/eip-196, https://x.com/VitalikButerin/status/2132623515660779926, https://eips.ethereum.org/EIPS/eip-4844, https://asymmetric.com/blog/keep-calm-do-inventory-a-practical-guide-to-post-quantum-readiness/, https://x.com/drakefjustin/status/2128545577956782355, https://github.com/commonwarexyz/alto/pull/208, https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc, https://github.com/anthropics/formal-math/tree/main/lattices, https://build.avax.network/docs/cross-chain/avalanche-warp-messaging/overview, https://tempo.com/blog/post-quantum-readiness-group/, https://a16zfrontier.com/posts/article/fast-post-quantum-signature-aggregation-with-lattice-snarks/, https://monad.xyz/blog/pqai-readiness-q1-2027, https://www.anza.xyz/blog/quantumglow-will-solana%E2%80%99s-performance-survive-quantum-computing, https://github.com/Consensys-Incorporated/doc.gnark/issues/141, https://cirg.org/statements/1/, https://eprint.iacr.org/2026/3187, https://github.com/leanEthereum/leanVM, https://eprint.iacr.org/2022/1341, https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0326-alpenglow.md, https://eips.ethereum.org/EIPS/eip-197, https://faest.info/, https://ethereum.github.io/consensus-specs/specs/phase0/beacon-chain, https://github.com/lattice-dogs/labrador, https://x.com/Lighter_xyz/status/2131419010709483683, https://sqisign.org/spec/sqisign-20260901.pdf, https://csrc.nist.gov/Presentations/2026/tcpt2-2a2, https://blog.ethereum.org/2026/12/06/bn254-security-warning, https://docs.sui.io/concepts/cryptography/system/checkpoint-verification, https://algorand.co/technology/post-quantum, https://solana.com/upgrades/alpenglow, https://eips.ethereum.org/EIPS/eip-7600, https://hexagonmath.org/2612.02490v1, https://eips.ethereum.org/EIPS/eip-2537, https://sqisign.org/, https://commonware.xyz/blogs/mac, https://eprint.iacr.org/2026/2054]

**Links in post:** https://x.com/i/article/2133228545556258816


---

## 2026-12-09 · Post · Happy to be among the first members of this effort. Lots of conversations so far about how to tackle


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-12-09 15:42 UTC (2026-12-09 16:42 WAT)

- URL: https://x.com/asymmetric_re/status/2130689602981892406
- Metrics (at fetch): bookmark 4, impression 582, like 22, quote 0, reply 0, repost 2

> Happy to be among the first members of this effort. Lots of conversations so far about how to tackle the actual migration work, so we’re looking forward to it. https://twitter.com/solana/status/2130665286491672655

**Links in post:** https://twitter.com/solana/status/2130665286491672655

**Quoted post (full text):**

    #### Quoted post — @solana — 2026-12-09 14:06 UTC (2026-12-09 15:06 WAT)
    
    - URL: https://x.com/solana/status/2130665286491672655
    - Metrics (at fetch): bookmark 170, impression 299798, like 2758, quote 235, reply 381, repost 552
    
    > Announcing Solana’s Post-Quantum Working Group.
    >
    > Bringing developers, cryptographers, wallets, and institutions together to prepare Solana for a post-quantum future.
    >
    > The initial members of the Post-Quantum Working Group:
    >
    > Alchemy, Anchorage Digital, Anza, Arcium, Asymmetric Research, Backpack, Bastion, Binance, BitGo, Blockdaemon, Blueshift, Brale, Bridge, Bullish, BVNK, Certora, Chainlink, Circle, Coinbase, Crossmint, DFNS, Figment, Fireblocks, Firedancer, Formation (Orca), Forward Industries, Google Cloud, Helius, Jito, Jupiter, Kamino, Kraken (Payward), Ledger, Mastercard, Meteora, OKX, OtterSec, Paxos, Phantom, Privy, Project Eleven, Pyth, Qedit, Quicknode, Raydium, Safeheron, Sanctum, Silence Laboratories, Solana Company, Solana Mobile, Solflare, Sombra, Squads, Stripe, Temporal, Tether, Trezor, Triton One, Turnkey, Unruggable, Utila, Zakura.
    
    **Media:**
    - video: https://pbs.twimg.com/amplify_video_thumb/2130664305334890496/img/oOxWKaQoTft6R3G7.jpg — no alt text provided by author
    


---

## 2026-12-08 · Post · Our team is trusted with sensitive information about some of the world's most consequential systems,


### Post — @asymmetric_re — 2026-12-08 18:59 UTC (2026-12-08 19:59 WAT)

- URL: https://x.com/asymmetric_re/status/2130376712106168631
- Metrics (at fetch): bookmark 4, impression 593, like 13, quote 0, reply 0, repost 0

> Our team is trusted with sensitive information about some of the world's most consequential systems, so we want to hold ourselves to the standard we expect from others. 
>
> Our CEO @claudijd on why we decided to go through this process. https://twitter.com/claudijd/status/2130372838892720418

**Links in post:** https://twitter.com/claudijd/status/2130372838892720418

**Quoted post (full text):**

    #### Quoted post — @claudijd — 2026-12-08 18:43 UTC (2026-12-08 19:43 WAT)
    
    - URL: https://x.com/claudijd/status/2130372838892720418
    - Metrics (at fetch): bookmark 7, impression 1764, like 26, quote 2, reply 1, repost 3
    
    > https://x.com/i/article/2130362538302853120
    >
    > [X Article — Boring, on purpose. Here's why we did SOC 2 and ISO 27001. — full text follows]
    >
    > Compliance certifications often get a groan in security circles, mainly from people who actually know what they're doing, and I get it. Having spent 20 years in this industry, I've seen my share of "security theater." Companies that hang a SOC 2 report on their wall, but meanwhile they're running a complete mess underneath it. We're not into performative certifications or paperwork, so I wanted to share why AR decided to go ahead and get our SOC 2 and ISO 27001.
    > We hold our clients to high standards, so we think we should be held to them too. Our work at AR involves protecting some of the world's most consequential systems and taking an embedded, layered approach to every engagement. Our scopes are open-ended: we're in strategy sessions with our clients, and trusted with sensitive code, architecture, and vulnerabilities before they get patched. In my view, if you're sitting that close to a client's most critical systems, it would be pretty hypocritical not to hold ourselves to the same high bar.
    > SOC 2 and ISO 27001 aren't self-reported; they're an independent third party verifying that what we claim is actually happening. Our SOC 2 Type II came back with no findings. ISO 27001: no nonconformities. SOC 2 took over a year of effort and involved almost our entire team. ISO 27001 came faster because the controls were already in place, but it adds an accountability layer that keeps us reviewing them.
    > Everything that keeps a project out of trouble is boring. Policy. Requiring 2FA on GitHub. Ensuring 2 people merge the repo. Shipping hardware keys to your developers before you hire them. Policy might seem unimportant when you're trying to move fast, but it can be one of the most expensive things to miss.
    > Often, incidents are actually coming from right now, it's developers downloading a bad package or opening a recruiting PDF that promised them 10x their salary, and their laptop becomes the way in. A compromised CI or unit test causes multiple devs to be impacted at once. These aren't particularly novel methods, and a lot of them are preventable by implementing controls we've understood for 20 years. SOC 2 and ISO 27001 are an external way of validating that we're actually doing the unglamorous work.
    > During my time at Mozilla, I got to see April King build the Mozilla Observatory, a tool that measured whether websites were actually adopting standards like CSP and HSTS. I was skeptical. Coming from a pentest background, a scoring tool felt pretty shallow next to real adversarial work. What I underrated is that finding problems and getting them fixed at scale are very different things. When developers could see their grade and compare themselves to peers, they made progress quickly. The standards didn't change, but visibility. And when you give people a scoreboard, they often rise to the occasion.
    > That's why we built Solana STRIDE and support SEAL's certification work. Standards and visibility give teams direction and help their customers ask better questions. SOC 2 and ISO 27001 are us applying the same thinking to ourselves.
    > We work with teams responsible for the world's most consequential systems, and SOC 2 and ISO 27001 are the boring, load-bearing part of that effort. It's not glamorous, but neither is trust. If you're considering SOC 2 or ISO 27001 and deciding whether it's worth the effort, my DMs are open.
    >
    > Documentation available at asymmetric.com/certifications.
    >
    > [Links in article: asymmetric.com/certifications, http://asymmetric.com/certifications]
    
    **Links in post:** https://x.com/i/article/2130362538302853120
    


---

## 2026-12-08 · Post · Glad to be working with @tempo and such a strong group of ecosystem partners on post-quantum readine


### Post — @asymmetric_re — 2026-12-08 01:15 UTC (2026-12-08 02:15 WAT)

- URL: https://x.com/asymmetric_re/status/2130109086570324061
- Metrics (at fetch): bookmark 2, impression 1486, like 29, quote 0, reply 0, repost 3

> Glad to be working with @tempo and such a strong group of ecosystem partners on post-quantum readiness. https://twitter.com/tempo/status/2130102462300459192

**Links in post:** https://twitter.com/tempo/status/2130102462300459192

**Quoted post (full text):**

    #### Quoted post — @5814 — 2026-12-08 00:49 UTC (2026-12-08 01:49 WAT)
    
    - URL: https://x.com/5814/status/2130102462300459192
    - Metrics (at fetch): bookmark 43, impression 64747, like 339, quote 52, reply 52, repost 64
    
    > We're excited to announce the Post-Quantum Readiness Group alongside founding partners.
    >
    > Stablecoin payments rely on many pieces of infrastructure on top of the chain. Members are aligning on standards and accelerating post-quantum migration on Tempo by Q1 2027. [pic.x.com/3ZHQcgsUAo]
    
    **Media:**
    - photo: https://pbs.twimg.com/media/HY-k5sIa8AAtqVZ.png — no alt text provided by author
    


---

## 2026-12-01 · Post · Glad to support Wormhole’s new self-hosted bug bounty. It’s great to see more programs giving resear


### Post — @asymmetric_re — 2026-12-01 17:52 UTC (2026-12-01 18:52 WAT)

- URL: https://x.com/asymmetric_re/status/2127823084925391068
- Metrics (at fetch): bookmark 12, impression 4492, like 60, quote 0, reply 1, repost 2

> Glad to support Wormhole’s new self-hosted bug bounty. It’s great to see more programs giving researchers a direct line to the team. https://twitter.com/wormhole/status/2127786244554068240

**Links in post:** https://twitter.com/wormhole/status/2127786244554068240

**Quoted post (full text):**

    #### Quoted post — @1417845872436547587 — 2026-12-01 15:25 UTC (2026-12-01 16:25 WAT)
    
    - URL: https://x.com/1417845872436547587/status/2127786244554068240
    - Metrics (at fetch): bookmark 372, impression 64230, like 447, quote 16, reply 39, repost 35
    
    > 1/ The Wormhole Bug Bounty is now live on our own platform.
    >
    > Every report goes straight to the engineers who build and fix Wormhole. No middleman.
    >
    > Submit: https://bounty.wormhole.com
    >
    > More Details: https://wormhole.com/blog/introducing-the-wormhole-bug-bounty-program
    >
    > Terms: https://bounty.wormhole.com/terms.html
    
    **Links in post:** https://bounty.wormhole.com, https://wormhole.com/blog/introducing-the-wormhole-bug-bounty-program, https://bounty.wormhole.com/terms.html
    


---

## 2026-11-24 · Post · @SolanaFndn Request an assessment


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-11-24 16:53 UTC (2026-11-24 17:53 WAT)

- URL: https://x.com/asymmetric_re/status/2125271679823966391
- Metrics (at fetch): bookmark 1, impression 103, like 0, quote 0, reply 0, retweet 0

> @SolanaFndn Request an assessment
> https://t.co/4v3lt84BpX


---

## 2026-11-24 · Post · Launching STRIDE with @SolanaFndn has been incredibly rewarding. Great to see teams coming to us ear


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-11-24 16:50 UTC (2026-11-24 17:50 WAT)

- URL: https://x.com/asymmetric_re/status/2125270961188659327
- Metrics (at fetch): bookmark 2, impression 1009, like 17, quote 0, reply 5, retweet 4

> Launching STRIDE with @SolanaFndn has been incredibly rewarding. Great to see teams coming to us earlier in the process and thinking about security across all 8 pillars. https://t.co/LIA29jmZkQ

**Quoted post (full text):**

    #### Quoted post — @2148686011 — 2026-11-23 20:12 UTC (2026-11-23 21:12 WAT)
    
    - URL: https://x.com/2148686011/status/2124959168528335334
    - Metrics (at fetch): bookmark 1, impression 5439, like 18, quote 2, reply 2, retweet 4
    
    > Solana Foundation's STRIDE program is working to strengthen security across the ecosystem.
    >
    > Michael Coates (@_mwc), CISO of @SolanaFndn, says STRIDE is a free, structured framework for crypto security, and that it has already assessed 74% of the ecosystem's TVL.
    >
    > He joins https://t.co/Y2KU9S1YvJ
    
    **Media:**
    - media `13_2124944472345632768` (details not returned by the API)
    


---

## 2026-11-13 · Thread · When technical defenses are strong, attackers go after the people.


### Post — @asymmetric_re — 2026-11-13 13:16 UTC (2026-11-13 14:16 WAT)

- URL: https://x.com/asymmetric_re/status/2121230747734556997
- Metrics (at fetch): bookmark 3, impression 1424, like 17, quote 2, reply 2, retweet 0

> When technical defenses are strong, attackers go after the people.
>
> In London for Breakpoint? Our protective services team put together some conference opsec basics. [pic.x.com/w0U4wOyQTc]

**Media:**
- photo: https://pbs.twimg.com/media/HXAa2LrWkAAB3SA.png — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-11-13 13:16 UTC (2026-11-13 14:16 WAT)

- URL: https://x.com/asymmetric_re/status/2121230751987298482
- Metrics (at fetch): bookmark 1, impression 285, like 2, quote 0, reply 0, repost 0

> https://asymmetric.com/blog/conference-week-opsec-a-guide/

**Links in post:** https://asymmetric.com/blog/conference-week-opsec-a-guide/


---

## 2026-10-30 · Post · Security Engineer Aarnav Bos (@aarnavrotten) will be heading to @summit_defi next week to share insi


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-10-30 10:05 UTC (2026-10-30 11:05 WAT)

- URL: https://x.com/asymmetric_re/status/2116109103382864306
- Metrics (at fetch): bookmark 3, impression 1309, like 31, quote 0, reply 0, retweet 5

> Security Engineer Aarnav Bos (@aarnavrotten) will be heading to @summit_defi next week to share insights on effectively testing the state space of Solana's new consensus protocol, Alpenglow. [pic.x.com/IAefqXAqxz]

**Media:**
- photo: https://pbs.twimg.com/media/HV0dk4cbYAAlf2f.jpg — no alt text provided by author


---

## 2026-10-29 · Post · Different implementations, same underlying vulnerabilities.


### Post — @asymmetric_re — 2026-10-29 16:24 UTC (2026-10-29 17:24 WAT)

- URL: https://x.com/asymmetric_re/status/2115842298563187037
- Metrics (at fetch): bookmark 3, impression 1298, like 26, quote 0, reply 1, retweet 6

> Different implementations, same underlying vulnerabilities.
>
> AR's Magnus Woodgate (@u_0x8888) will take the stage at @summit_defi on November 2 to share how vulnerabilities propagate through shared post-quantum codebases and how that can impact institutional risk. [pic.x.com/obS8meqHSn]

**Media:**
- photo: https://pbs.twimg.com/media/HVz7N6TbIAAYDmB.jpg — no alt text provided by author


---

## 2026-10-27 · Post · The Bridge is taking place in New York today, and we're sponsoring. Our team will be around all day,


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-10-27 16:28 UTC (2026-10-27 17:28 WAT)

- URL: https://x.com/asymmetric_re/status/2115118414717227316
- Metrics (at fetch): bookmark 3, impression 1285, like 21, quote 0, reply 1, retweet 3

> The Bridge is taking place in New York today, and we're sponsoring. Our team will be around all day, so if you're here, come say hi. [pic.x.com/MRGKynYRQa] https://twitter.com/TheTieIO/status/2114733792300867757

**Media:**
- photo: https://pbs.twimg.com/media/HVphmhWaUAAJTug.jpg — no alt text provided by author

**Links in post:** https://twitter.com/TheTieIO/status/2114733792300867757

**Quoted post** 2114733792300867757: not readable via the API (deleted, private, or withheld).


---

## 2026-10-22 · Post · The recent OpenAI case shows that a serious compromise doesn't take much: with an insider, it just n


### Post — @asymmetric_re — 2026-10-22 19:41 UTC (2026-10-22 20:41 WAT)

- URL: https://x.com/asymmetric_re/status/2113355177382351304
- Metrics (at fetch): bookmark 2, impression 848, like 19, quote 0, reply 0, retweet 2

> The recent OpenAI case shows that a serious compromise doesn't take much: with an insider, it just needs hardware that anyone can buy.
>
> AR's Protective Services lead, Tom Matthews, explains how bug sweeps and screening work together to address risks like these. https://twitter.com/fund_defi/status/2113279551069458486

**Links in post:** https://twitter.com/fund_defi/status/2113279551069458486

**Quoted post (full text):**

    #### Quoted post — @fund_defi — 2026-10-22 14:41 UTC (2026-10-22 15:41 WAT)
    
    - URL: https://x.com/fund_defi/status/2113279551069458486
    - Metrics (at fetch): bookmark 4, impression 2059, like 23, quote 3, reply 0, retweet 3
    
    > The FBI recently arrested an @OpenAI engineer, accusing him of planting a covert recording device in the company’s executive conference room.
    >
    > Today, the DEF team published an OPSeC security expert take from @asymmetric_re's Tom Matthews. He shares advice on how to defend your office's physical security.
    >
    > https://www.defieducationfund.org/physical-security-advice-from-an-opsec-security-expert/
    
    **Media:**
    - media `3_2113279150806937600` (details not returned by the API)
    
    **Links in post:** https://www.defieducationfund.org/physical-security-advice-from-an-opsec-security-expert/
    


---

## 2026-10-20 · Thread · The @fund_defi OPSeC Repository now includes controls from STRIDE, the security program we launched 


Tags (automatic): Dependency confusion / supply chain, Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-10-20 19:59 UTC (2026-10-20 20:59 WAT)

- URL: https://x.com/asymmetric_re/status/2112634767493751053
- Metrics (at fetch): bookmark 0, impression 1545, like 22, quote 2, reply 1, retweet 6

> The @fund_defi OPSeC Repository now includes controls from STRIDE, the security program we launched earlier this year with @SolanaFndn.
>
> Covering governance, infrastructure, supply chain, incident response, and more, they're searchable alongside various other open security [pic.x.com/hN74rPyOsS]

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/2112633799259660288/img/HGYXzUPGEv18qJGV.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-10-20 19:59 UTC (2026-10-20 20:59 WAT)

- URL: https://x.com/asymmetric_re/status/2112634769444069769
- Metrics (at fetch): bookmark 0, impression 292, like 2, quote 0, reply 0, retweet 0

> Check out the full repository ↓
> https://opsec.defieducationfund.org/repository

**Links in post:** https://opsec.defieducationfund.org/repository


---

## 2026-10-19 · Thread · For its first 6 weeks on mainnet, Solana's governance program had a bug: any validator could silentl


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-10-19 17:36 UTC (2026-10-19 18:36 WAT)

- URL: https://x.com/asymmetric_re/status/2112236410455597403
- Metrics (at fetch): bookmark 28, impression 8864, like 95, quote 11, reply 11, retweet 12

> For its first 6 weeks on mainnet, Solana's governance program had a bug: any validator could silently erase its delegators' dissenting votes.
>
> Without the fix, SGP-0002 would have failed by 0.02 percentage points.
>
> We found it with Crucible. Full writeup ↓ [pic.x.com/eBcCFor3qa]

**Media:**
- photo: https://pbs.twimg.com/media/HVArRRuaIAALES1.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-10-19 17:36 UTC (2026-10-19 18:36 WAT)

- URL: https://x.com/asymmetric_re/status/2112236412783505891
- Metrics (at fetch): bookmark 6, impression 694, like 8, quote 0, reply 0, retweet 0

> https://asymmetric.com/blog/fuzzing-for-a-solana-governance-bug

**Links in post:** https://asymmetric.com/blog/fuzzing-for-a-solana-governance-bug


---

## 2026-09-22 · Thread · The @SolanaFndn just open-sourced Microscope, a free monitoring &amp; alerting tool for Solana progr


Tags (automatic): Blockchain / L1-L2 / bridge, AI-assisted hunting


### Post — @asymmetric_re — 2026-09-22 14:01 UTC (2026-09-22 15:01 WAT)

- URL: https://x.com/asymmetric_re/status/2102397819386745185
- Metrics (at fetch): bookmark 104, impression 35864, like 231, quote 16, reply 11, retweet 45

> The @SolanaFndn just open-sourced Microscope, a free monitoring &amp; alerting tool for Solana programs.
>
> We've tested it out. Its skills map alerts to our STRIDE security framework so the responding team has context to start from during an incident.
> https://github.com/solana-foundation/solana-microscope

**Links in post:** https://github.com/solana-foundation/solana-microscope


### Thread part 2 — @asymmetric_re — 2026-09-22 14:01 UTC (2026-09-22 15:01 WAT)

- URL: https://x.com/asymmetric_re/status/2102397821060301013
- Metrics (at fetch): bookmark 0, impression 1276, like 6, quote 0, reply 1, retweet 0

> What do you need to use it:
>
> - a Yellowstone gRPC or generic Solana RPC endpoint
> your program's IDL
> - one config file microscope.toml (program id, multisigs, alert rules)


### Thread part 3 — @asymmetric_re — 2026-09-22 14:01 UTC (2026-09-22 15:01 WAT)

- URL: https://x.com/asymmetric_re/status/2102397822352146669
- Metrics (at fetch): bookmark 0, impression 851, like 6, quote 0, reply 1, retweet 0

> Everything else is generated from the config file.
>
> Run it locally with Docker Compose, or apply the Terraform for AWS or GCP (or ask your agent to use the deployment skill to do this all automatically). [pic.x.com/lKBNvCIAGu]

**Media:**
- photo: https://pbs.twimg.com/media/HS00_QjbQAA-ftp.jpg — no alt text provided by author


### Thread part 4 — @asymmetric_re — 2026-09-22 14:01 UTC (2026-09-22 15:01 WAT)

- URL: https://x.com/asymmetric_re/status/2102397824042455390
- Metrics (at fetch): bookmark 1, impression 597, like 6, quote 0, reply 1, retweet 0

> If you want to see it in action, here's a walkthrough with Jupiter Lend as a sample protocol:
> https://github.com/solana-foundation/solana-microscope/blob/main/docs/examples/jupiter-lend.md

**Links in post:** https://github.com/solana-foundation/solana-microscope/blob/main/docs/examples/jupiter-lend.md


---

## 2026-07-09 · Post · Anchor's release pipeline just got a major security upgrade.


Tags (automatic): TEE / enclave


### Post — @asymmetric_re — 2026-07-09 17:06 UTC (2026-07-09 18:06 WAT)

- URL: https://x.com/asymmetric_re/status/2075265472107556875
- Metrics (at fetch): bookmark 6, impression 3302, like 35, quote 0, reply 0, retweet 3

> Anchor's release pipeline just got a major security upgrade.
>
> Our engineers led the trusted publishing and attestation work in this update. Every release channel now runs without API keys, every artifact verifiable against its source. https://twitter.com/osec_io/status/2075264272419143984

**Links in post:** https://twitter.com/osec_io/status/2075264272419143984

**Quoted post (full text):**

    #### Quoted post — @osec_io — 2026-07-09 17:02 UTC (2026-07-09 18:02 WAT)
    
    - URL: https://x.com/osec_io/status/2075264272419143984
    - Metrics (at fetch): bookmark 13, impression 14767, like 45, quote 5, reply 7, retweet 6
    
    > http://x.com/i/article/2074567551846354944
    
    **Links in post:** http://x.com/i/article/2074567551846354944
    


---

## 2026-06-30 · Thread · 12 weeks into STRIDE, we're sharing a first look at the state of Solana security. [pic.x.com/cjqg1v8


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-06-30 19:47 UTC (2026-06-30 20:47 WAT)

- URL: https://x.com/asymmetric_re/status/2072044426223083795
- Metrics (at fetch): bookmark 11, impression 6300, like 57, quote 2, reply 4, retweet 14

> 12 weeks into STRIDE, we're sharing a first look at the state of Solana security. [pic.x.com/cjqg1v8eyr]

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/2072036553564831744/img/E4jzD5gSTNm8taXW.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-06-30 19:47 UTC (2026-06-30 20:47 WAT)

- URL: https://x.com/asymmetric_re/status/2072044427837894794
- Metrics (at fetch): bookmark 0, impression 1085, like 8, quote 0, reply 1, retweet 0

> The protocols stepping up to independent review are giving the entire ecosystem something rare: a true picture of where we stand and a north star for where we go next.


### Thread part 3 — @asymmetric_re — 2026-06-30 19:47 UTC (2026-06-30 20:47 WAT)

- URL: https://x.com/asymmetric_re/status/2072044429305950402
- Metrics (at fetch): bookmark 6, impression 3128, like 14, quote 2, reply 3, retweet 4

> This is the first in a series of updates as the program continues to evolve. Read the full report ↓
> https://stride.asymmetric.re/first-findings

**Links in post:** https://stride.asymmetric.re/first-findings


---

## 2026-06-24 · Thread · Fuzzing @commonwarexyz isn't a pile of one-off harnesses. It's engineered: deterministic runtime, co


### Post — @asymmetric_re — 2026-06-24 17:25 UTC (2026-06-24 18:25 WAT)

- URL: https://x.com/asymmetric_re/status/2069834310283403268
- Metrics (at fetch): bookmark 16, impression 10769, like 53, quote 3, reply 1, retweet 10

> Fuzzing @commonwarexyz isn't a pile of one-off harnesses. It's engineered: deterministic runtime, controlled randomness, reviewable fuzz targets, reproducible crashes, promoted regressions.
>
> The result: 60+ bugs found across its primitives, 90 targets running 24/7.
>
> Full post ↓ [pic.x.com/74OofQvEV6]

**Media:**
- photo: https://pbs.twimg.com/media/HLmHPLDaoAAgsXp.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-06-24 17:25 UTC (2026-06-24 18:25 WAT)

- URL: https://x.com/asymmetric_re/status/2069834312938393627
- Metrics (at fetch): bookmark 2, impression 1323, like 8, quote 0, reply 0, retweet 3

> https://blog.asymmetric.re/under-the-hood/

**Links in post:** https://blog.asymmetric.re/under-the-hood/


---

## 2026-06-23 · Thread · The Open Protocol Security Coalition (OPSeC) is a new initiative by @fund_defi, in partnership with 


### Post — @asymmetric_re — 2026-06-23 13:01 UTC (2026-06-23 14:01 WAT)

- URL: https://x.com/asymmetric_re/status/2069405607782965335
- Metrics (at fetch): bookmark 15, impression 21880, like 60, quote 4, reply 3, retweet 8

> The Open Protocol Security Coalition (OPSeC) is a new initiative by @fund_defi, in partnership with @_SEAL_Org and Asymmetric Research.
>
> What it does:
> → Curates existing, free cybersecurity resources
> → Hosts educational events
> → Engages with policymakers and regulators [pic.x.com/Ac1r9DKO6Y]

**Media:**
- photo: https://pbs.twimg.com/media/HLgAvs9b0AAOmgO.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-06-23 13:01 UTC (2026-06-23 14:01 WAT)

- URL: https://x.com/asymmetric_re/status/2069405610282795486
- Metrics (at fetch): bookmark 2, impression 1114, like 8, quote 0, reply 0, retweet 2

> Join the pledge here ↓
> https://www.defieducationfund.org/opsecpledge

**Links in post:** https://www.defieducationfund.org/opsecpledge


---

## 2026-06-09 · Thread · The STRIDE site is live.


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-06-09 18:27 UTC (2026-06-09 19:27 WAT)

- URL: https://x.com/asymmetric_re/status/2064414016219631953
- Metrics (at fetch): bookmark 14, impression 26260, like 64, quote 7, reply 2, retweet 14

> The STRIDE site is live.
>
> Explore the framework, assessment process, and what protocols need to qualify ↓ [pic.x.com/ta1xuF5fDX]

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/2064410664622501888/img/_jcM98B5Hnlmu0oq.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-06-09 18:27 UTC (2026-06-09 19:27 WAT)

- URL: https://x.com/asymmetric_re/status/2064414017934983428
- Metrics (at fetch): bookmark 1, impression 1362, like 9, quote 0, reply 1, retweet 1

> Security failures aren't always about the code, but misconfigured multisigs, weak access controls, and operational risks.
>
> Along with @SolanaFndn, we launched STRIDE to address this gap and create a structured way to evaluate the security posture of Solana ecosystem projects.


### Thread part 3 — @asymmetric_re — 2026-06-09 18:27 UTC (2026-06-09 19:27 WAT)

- URL: https://x.com/asymmetric_re/status/2064414019440746651
- Metrics (at fetch): bookmark 2, impression 2086, like 12, quote 1, reply 1, retweet 1

> The response so far has been incredible, and every assessment strengthens our ecosystem. Learn more about STRIDE and how to take part.
> https://stride.asymmetric.re/

**Links in post:** https://stride.asymmetric.re/


---

## 2026-06-04 · Post · Crucible just got its first native integration: it now ships inside the Anchor CLI.


### Post — @asymmetric_re — 2026-06-04 18:06 UTC (2026-06-04 19:06 WAT)

- URL: https://x.com/asymmetric_re/status/2062596902806532397
- Metrics (at fetch): bookmark 7, impression 3588, like 30, quote 1, reply 0, retweet 9

> Crucible just got its first native integration: it now ships inside the Anchor CLI.
>
> Every command runs under anchor fuzz (init, run, tmin, show) with no separate setup needed. https://twitter.com/asymmetric_re/status/2051378400900595730

**Links in post:** https://twitter.com/asymmetric_re/status/2051378400900595730

**Quoted post (full text):**

    #### Quoted post — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)
    
    - URL: https://x.com/asymmetric_re/status/2051378400900595730
    - Metrics (at fetch): bookmark 74, impression 50399, like 176, quote 11, reply 18, retweet 39
    
    > Today we're launching Crucible, a coverage-guided fuzzing framework for Solana programs. Built for Anchor, with v2 support from day one.
    >
    > Just one example of what Crucible can find: a years-old bug in Solana's stake program, surfaced in seconds ↓ [pic.x.com/4quxctCsKP]
    
    **Media:**
    - video: https://pbs.twimg.com/amplify_video_thumb/2051336471924162560/img/e2SaIAQP4hWtvo-A.jpg — no alt text provided by author
    


---

## 2026-06-02 · Thread · Pragma is one of Starknet's main oracles, pricing collateral and liquidations for lending protocols 


Tags (automatic): Smart contract / DeFi, Blockchain / L1-L2 / bridge, ZK


### Post — @asymmetric_re — 2026-06-02 16:02 UTC (2026-06-02 17:02 WAT)

- URL: https://x.com/asymmetric_re/status/2061840912549073390
- Metrics (at fetch): bookmark 10, impression 4864, like 37, quote 5, reply 3, retweet 12

> Pragma is one of Starknet's main oracles, pricing collateral and liquidations for lending protocols holding tens of millions on-chain.
>
> @u_0x8888 explains how a missing access-control check could have let anyone disable its core price feeds for a few cents. [pic.x.com/oHqdXRBwC2]

**Media:**
- photo: https://pbs.twimg.com/media/HJ0Xo6VacAAk3WN.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-06-02 16:02 UTC (2026-06-02 17:02 WAT)

- URL: https://x.com/asymmetric_re/status/2061840914495189064
- Metrics (at fetch): bookmark 1, impression 821, like 8, quote 0, reply 1, retweet 0

> Full breakdown ↓
> https://blog.asymmetric.re/all-roads-lead-to-panic-a-starknet-oracle-story/

**Links in post:** https://blog.asymmetric.re/all-roads-lead-to-panic-a-starknet-oracle-story/


### Thread part 3 — @asymmetric_re — 2026-06-02 16:20 UTC (2026-06-02 17:20 WAT)

- URL: https://x.com/asymmetric_re/status/2061845386847994031
- Metrics (at fetch): bookmark 0, impression 493, like 3, quote 0, reply 0, retweet 0

> Thanks to the @PragmaOracle team for their quick response and collaboration here.


---

## 2026-05-28 · Post · We're joining @TheHUB as a @Fogo validator. Colocated infrastructure optimized for low latency and d


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-05-28 16:05 UTC (2026-05-28 17:05 WAT)

- URL: https://x.com/asymmetric_re/status/2060029680661786958
- Metrics (at fetch): bookmark 4, impression 3978, like 35, quote 2, reply 2, retweet 3

> We're joining @TheHUB as a @Fogo validator. Colocated infrastructure optimized for low latency and deterministic execution. [pic.x.com/OeMkosdnir]

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/2060029442639171584/img/AXveAn260YzFtByC.jpg — no alt text provided by author


---

## 2026-05-04 · Thread · Today we're launching Crucible, a coverage-guided fuzzing framework for Solana programs. Built for A


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378400900595730
- Metrics (at fetch): bookmark 74, impression 50399, like 176, quote 11, reply 18, retweet 39

> Today we're launching Crucible, a coverage-guided fuzzing framework for Solana programs. Built for Anchor, with v2 support from day one.
>
> Just one example of what Crucible can find: a years-old bug in Solana's stake program, surfaced in seconds ↓ [pic.x.com/4quxctCsKP]

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/2051336471924162560/img/e2SaIAQP4hWtvo-A.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378403270348806
- Metrics (at fetch): bookmark 0, impression 1400, like 10, quote 0, reply 1, retweet 0

> Under specific conditions, a 5-instruction sequence in the stake program could leave delegation.stake out of sync with the validator's actual deposited lamports.
>
> The result was a phantom stake that continued to accrue rewards without appropriate backing.


### Thread part 3 — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378405552066856
- Metrics (at fetch): bookmark 0, impression 1087, like 6, quote 0, reply 1, retweet 0

> The sequence:
>
> delegate_stake()   // X lamports delegated
> advance_epoch() // stake becomes effective
> deactivate()    // begin cooldown
> withdraw()      // drain to rent floor, lamports ↓
> delegate_stake()   // rescind — delegation.stake unchanged ←


### Thread part 4 — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378407661838384
- Metrics (at fetch): bookmark 0, impression 892, like 7, quote 0, reply 1, retweet 0

> Step 5 hits the rescind branch: same epoch, same voter. delegation.stake is never recalculated.
>
> SOL is withdrawn, yet stake weight remains. Validator earns real inflation against a balance they no longer hold.


### Thread part 5 — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378411294113857
- Metrics (at fetch): bookmark 0, impression 898, like 6, quote 0, reply 1, retweet 0

> You write a generic harness with this invariant:
>
> fuzz_assert!(delegation.stake &lt;= lamports);
>
> The Crucible backend handles the rest:
> → SBPF edge coverage: every program branch is a feedback signal
> → State coverage: full action space explored
> → Near-linear multi-core scaling


### Thread part 6 — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378413353517316
- Metrics (at fetch): bookmark 0, impression 1426, like 5, quote 0, reply 1, retweet 0

> This is the kind of bug coverage-guided fuzzing is built to find.
>
> Manual review eventually caught this one, but a generic invariant plus sequence exploration would have flagged it much earlier.


### Thread part 7 — @asymmetric_re — 2026-05-04 19:08 UTC (2026-05-04 20:08 WAT)

- URL: https://x.com/asymmetric_re/status/2051378415651938316
- Metrics (at fetch): bookmark 3, impression 1338, like 10, quote 0, reply 0, retweet 0

> Write the property. Run the fuzzer. Crucible is live ↓
> https://www.asymmetric.re/crucible

**Links in post:** https://www.asymmetric.re/crucible


---

## 2026-04-22 · Thread · On Solana, events are often reconstructed from transaction traces, and failed transactions still emi


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-04-22 16:28 UTC (2026-04-22 17:28 WAT)

- URL: https://x.com/asymmetric_re/status/2046989542054613194
- Metrics (at fetch): bookmark 34, impression 13131, like 65, quote 5, reply 3, retweet 8

> On Solana, events are often reconstructed from transaction traces, and failed transactions still emit data.
>
> @Dooflin5 details a bug in Across that could have allowed attackers to spoof deposit events and trick relayers into filling orders with no real deposit behind them. [pic.x.com/NiCN7gkGOV]

**Media:**
- photo: https://pbs.twimg.com/media/HGhd7xgaUAASMk7.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-04-22 16:28 UTC (2026-04-22 17:28 WAT)

- URL: https://x.com/asymmetric_re/status/2046989544437031388
- Metrics (at fetch): bookmark 7, impression 1150, like 4, quote 0, reply 0, retweet 0

> https://blog.asymmetric.re/across-solana-event-spoofing/

**Links in post:** https://blog.asymmetric.re/across-solana-event-spoofing/


---

## 2026-04-15 · Thread · CU optimizations come with risks.


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-04-15 16:13 UTC (2026-04-15 17:13 WAT)

- URL: https://x.com/asymmetric_re/status/2044449154781569298
- Metrics (at fetch): bookmark 41, impression 37013, like 128, quote 11, reply 5, retweet 20

> CU optimizations come with risks.
>
> @_fel1x discusses a critical bug we found in p-token before mainnet, subtle enough to survive in a heavily scrutinized codebase. [pic.x.com/3RSWUDiF2F]

**Media:**
- photo: https://pbs.twimg.com/media/HF9WWjzbQAAfqct.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-04-15 16:13 UTC (2026-04-15 17:13 WAT)

- URL: https://x.com/asymmetric_re/status/2044449157373698306
- Metrics (at fetch): bookmark 21, impression 4249, like 36, quote 1, reply 0, retweet 3

> https://blog.asymmetric.re/solana-p-token-catching-a-bug-before-mainnet/

**Links in post:** https://blog.asymmetric.re/solana-p-token-catching-a-bug-before-mainnet/


---

## 2026-04-09 · Thread · New post: Code coverage for coding agents, by @NearBeteigeuze


Tags (automatic): AI-assisted hunting


### Post — @asymmetric_re — 2026-04-09 14:57 UTC (2026-04-09 15:57 WAT)

- URL: https://x.com/asymmetric_re/status/2042255603142479954
- Metrics (at fetch): bookmark 28, impression 11894, like 59, quote 3, reply 2, retweet 11

> New post: Code coverage for coding agents, by @NearBeteigeuze
>
> When an agent audits your codebase, a common question is: what did it actually read and with what intent? Current tools don't answer that. We built a prototype and open-sourced it. [pic.x.com/lQwjTRZHF6]

**Media:**
- photo: https://pbs.twimg.com/media/HFeIk5AWMAAD0kk.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-04-09 14:57 UTC (2026-04-09 15:57 WAT)

- URL: https://x.com/asymmetric_re/status/2042255605772292310
- Metrics (at fetch): bookmark 7, impression 1468, like 11, quote 0, reply 0, retweet 1

> https://blog.asymmetric.re/understanding-agents-code-coverage-for-coding-agents/

**Links in post:** https://blog.asymmetric.re/understanding-agents-code-coverage-for-coding-agents/


---

## 2026-04-06 · Thread · With support from Solana Foundation, we're launching STRIDE, a comprehensive security program that s


Tags (automatic): Smart contract / DeFi, Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-04-06 20:08 UTC (2026-04-06 21:08 WAT)

- URL: https://x.com/asymmetric_re/status/2041246801328795748
- Metrics (at fetch): bookmark 18, impression 14005, like 122, quote 2, reply 13, retweet 26

> With support from Solana Foundation, we're launching STRIDE, a comprehensive security program that sets clear standards for @solana ecosystem projects.
>
> STRIDE will provide independent opsec evaluations with public findings for real transparency into protocol security posture. [pic.x.com/2F1uBeShZy]

**Media:**
- photo: https://pbs.twimg.com/media/HFPhO59aUAAFHEP.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-04-06 20:08 UTC (2026-04-06 21:08 WAT)

- URL: https://x.com/asymmetric_re/status/2041246803367264682
- Metrics (at fetch): bookmark 0, impression 623, like 10, quote 0, reply 1, retweet 0

> DeFi's biggest vulnerabilities aren't always in the code. Multisig misconfigurations, social engineering, and opsec failures are increasingly how protocols get hurt.
>
> We created STRIDE to address this systematically.


### Thread part 3 — @asymmetric_re — 2026-04-06 20:08 UTC (2026-04-06 21:08 WAT)

- URL: https://x.com/asymmetric_re/status/2041246805070082462
- Metrics (at fetch): bookmark 0, impression 1551, like 12, quote 0, reply 1, retweet 0

> We're also launching the Solana Incident Response Network (SIRN), a dedicated network with founding members including AR, @osec_io, @Neodyme, @multisig, @zeroshadow_io, &amp; more.
>
> Members will share threat intelligence, coordinate on active incidents, and help evolve the program.


### Thread part 4 — @asymmetric_re — 2026-04-06 20:08 UTC (2026-04-06 21:08 WAT)

- URL: https://x.com/asymmetric_re/status/2041246806449991772
- Metrics (at fetch): bookmark 1, impression 1173, like 5, quote 0, reply 1, retweet 0

> For qualifying protocols, the program will provide ongoing opsec and active threat monitoring, fully funded through Solana Foundation grants.
>
> Dedicated, round-the-clock incident-response capabilities at no cost.


### Thread part 5 — @asymmetric_re — 2026-04-06 20:08 UTC (2026-04-06 21:08 WAT)

- URL: https://x.com/asymmetric_re/status/2041246808115179981
- Metrics (at fetch): bookmark 2, impression 1868, like 4, quote 0, reply 0, retweet 0

> Learn how protocols can qualify, what an assessment covers, and what monitoring looks like in practice ↓
> https://blog.asymmetric.re/introducing-stride-a-security-program-for-the-solana-ecosystem

**Links in post:** https://blog.asymmetric.re/introducing-stride-a-security-program-for-the-solana-ecosystem


---

## 2026-03-12 · Thread · New post: The most persistent security misinformation doesn't come from obscure corners of the inter


Tags (automatic): Blockchain / L1-L2 / bridge, AI-assisted hunting


### Post — @asymmetric_re — 2026-03-12 16:03 UTC (2026-03-12 17:03 WAT)

- URL: https://x.com/asymmetric_re/status/2032125366534619401
- Metrics (at fetch): bookmark 12, impression 3126, like 24, quote 3, reply 4, retweet 2

> New post: The most persistent security misinformation doesn't come from obscure corners of the internet, but from official docs, learning resources, and popular LLMs.
>
> @johnsaigle breaks down the Solana vulnerabilities that aren't, and why they keep spreading. [pic.x.com/w0CbZ57QHM]

**Media:**
- photo: https://pbs.twimg.com/media/HDOGX1PaUAABYUE.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-03-12 16:03 UTC (2026-03-12 17:03 WAT)

- URL: https://x.com/asymmetric_re/status/2032125368942149882
- Metrics (at fetch): bookmark 2, impression 951, like 2, quote 0, reply 0, retweet 0

> https://blog.asymmetric.re/solana-vulnerabilities-that-arent-unpacking-common-misreports/

**Links in post:** https://blog.asymmetric.re/solana-vulnerabilities-that-arent-unpacking-common-misreports/


---

## 2026-03-03 · Thread · Asymmetric Research is joining @pyefinance as a beta validator partner.


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-03-03 19:14 UTC (2026-03-03 20:14 WAT)

- URL: https://x.com/asymmetric_re/status/2028911866987331954
- Metrics (at fetch): bookmark 2, impression 1528, like 21, quote 0, reply 2, retweet 1

> Asymmetric Research is joining @pyefinance as a beta validator partner.
>
> As long-running Solana validators, we're bringing our experience and perspective to shape how these markets are designed before they scale. https://t.co/kHctSSDz47

**Media:**
- animated_gif: https://pbs.twimg.com/tweet_video_thumb/HCgdQTtacAAPSQD.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-03-03 19:14 UTC (2026-03-03 20:14 WAT)

- URL: https://x.com/asymmetric_re/status/2028911868753088532
- Metrics (at fetch): bookmark 0, impression 684, like 2, quote 0, reply 0, retweet 0

> Pye is a protocol for managing and trading stake accounts on Solana, letting validators issue accounts with custom commercial terms and giving stakers a venue to trade them.
>
> We're especially focused on how programmable lockups will reshape validator economics.


---

## 2026-03-02 · Thread · AR's CEO @claudijd recently joined @TheCryptoMavs podcast. 


### Post — @asymmetric_re — 2026-03-02 20:10 UTC (2026-03-02 21:10 WAT)

- URL: https://x.com/asymmetric_re/status/2028563720410988781
- Metrics (at fetch): bookmark 3, impression 1852, like 15, quote 2, reply 1, retweet 1

> AR's CEO @claudijd recently joined @TheCryptoMavs podcast. 
>
> From explaining why AR only does long-term, embedded engagements to successfully navigating high-stakes incident response, Jonathan breaks down what it takes to build systems that hold. https://t.co/Tgk5fcvz46

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/2028563555310825472/img/8eB9u1psRsfVxxpO.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-03-02 20:10 UTC (2026-03-02 21:10 WAT)

- URL: https://x.com/asymmetric_re/status/2028563722747154829
- Metrics (at fetch): bookmark 0, impression 548, like 0, quote 0, reply 0, retweet 0

> Full episode ↓
> https://t.co/RMEQrVJPBL


---

## 2026-02-12 · Thread · Our intern program is back, now with the option to work in-person in NYC or Zurich.


Tags (automatic): Smart contract / DeFi, Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969721693024450
- Metrics (at fetch): bookmark 188, impression 60269, like 250, quote 6, reply 7, retweet 29

> Our intern program is back, now with the option to work in-person in NYC or Zurich.
>
> We're looking for security research types who are curious, skilled, and ready to work on security challenges that matter.
>
> Apply below ↓ https://t.co/E06PeRBYSI

**Media:**
- photo: https://pbs.twimg.com/media/HA95b6zbsAEtmWt.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969724012474855
- Metrics (at fetch): bookmark 0, impression 2563, like 12, quote 0, reply 1, retweet 0

> Last year, we launched AR’s intern program with the goal of giving talented security researchers real work, a sense of ownership, and exposure to important problems. The result exceeded our expectations.


### Thread part 3 — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969725291737481
- Metrics (at fetch): bookmark 0, impression 2290, like 12, quote 0, reply 1, retweet 0

> The program wrapped up with our interns joining us at DEF CON in Las Vegas, experiencing the security community in person and shipping work they were proud to put their names on.


### Thread part 4 — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969726864601353
- Metrics (at fetch): bookmark 0, impression 2086, like 10, quote 0, reply 6, retweet 0

> This year, we’re offering the option to work in-person at either our new NYC office or in Zurich (encouraged, not required).


### Thread part 5 — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969728013836627
- Metrics (at fetch): bookmark 2, impression 1993, like 13, quote 0, reply 2, retweet 0

> Example projects:
> -Applying fuzzing techniques to blockchain validators
> -Writing decompilers for novel architectures
> -Building real-time security monitoring systems
> -Developing static analysis tools for smart contract runtimes


### Thread part 6 — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969729452486764
- Metrics (at fetch): bookmark 2, impression 2876, like 14, quote 2, reply 1, retweet 0

> Our ideal intern is:
> -Deeply curious
> -Strong programmer in Rust, C, Go, or Python
> -Driven by integrity and technical rigor
>
> Bonus experience: CTFs, vulnerability research, or blockchain systems like Ethereum, Solana, Cosmos, or Move


### Thread part 7 — @asymmetric_re — 2026-02-12 15:28 UTC (2026-02-12 16:28 WAT)

- URL: https://x.com/asymmetric_re/status/2021969731113332827
- Metrics (at fetch): bookmark 14, impression 2721, like 18, quote 2, reply 1, retweet 0

> Work with a team that has built security programs at Google, Netflix, Mozilla, Stripe, Solana, and more.
>
> Last year showed us that this program draws integrity-driven people who are serious about security work.
>
> Excited to do it again, this time in person. Apply ↓


---

## 2025-12-10 · Thread · Our week at Breakpoint is already moving fast. If you're here in Abu Dhabi, we would love to see you


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634748026171425
- Metrics (at fetch): bookmark 3, impression 2883, like 10, quote 2, reply 1, retweet 1

> Our week at Breakpoint is already moving fast. If you're here in Abu Dhabi, we would love to see you. 
>
> A good mix of the AR team is on the ground: founders, security researchers, infra, comms, and recruiting.


### Thread part 2 — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634750496616932
- Metrics (at fetch): bookmark 1, impression 261, like 1, quote 0, reply 1, retweet 0

> Big news dropped yesterday: Asymmetric Research and @osec_io have formalized a shared leadership structure.
>
> We’re excited about this and know it will help us support the teams we work with even better.
>
> https://t.co/Y05BEfoQgr

**Quoted post (full text):**

    #### Quoted post — @asymmetric_re — 2025-12-08 18:18 UTC (2025-12-08 19:18 WAT)
    
    - URL: https://x.com/asymmetric_re/status/1998094768182890786
    - Metrics (at fetch): bookmark 11, impression 11882, like 116, quote 6, reply 36, retweet 12
    
    > Asymmetric Research and @osec_io have established a shared leadership structure that aligns both teams while each continues to operate independently.
    >
    > Full details below. https://t.co/WjQtwiD5Lb
    
    **Media:**
    - video: https://pbs.twimg.com/amplify_video_thumb/1998092909686734848/img/S-6AEH2QbB3PLPJ2.jpg — no alt text provided by author
    


### Thread part 3 — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634753097072987
- Metrics (at fetch): bookmark 0, impression 125, like 2, quote 0, reply 1, retweet 0

> Yesterday, @claudijd and @NotDeGhost also ran their yearly security overview at MEV Day. We love the format this event has become known for: community organized, no paid speakers, and no product shilling.


### Thread part 4 — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634756565848144
- Metrics (at fetch): bookmark 0, impression 227, like 2, quote 1, reply 1, retweet 0

> Block Zero just kicked off today. Community-run, validator-focused, and very oversubscribed.
>
> If you’re approved to attend, join us for the after-party at Lock, Stock and Barrel. Hosted by AR, @jump_firedancer, @temporal_xyz, @doublezero, and @CherryServers.


### Thread part 5 — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634759057248747
- Metrics (at fetch): bookmark 0, impression 181, like 2, quote 0, reply 1, retweet 0

> The Dev Cave opens Friday on the mezzanine at Breakpoint with Asymmetric Research, @anza_xyz, @jump_firedancer, @osec_io, and @raikucom.  Come work, meet other devs, participate in the community CTF, and grab swag.
> https://t.co/gTD7EUWD4p


### Thread part 6 — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634761267687707
- Metrics (at fetch): bookmark 2, impression 1116, like 5, quote 0, reply 1, retweet 0

> Also on Friday, AR’s CTO &amp; Cofounder Felix Wilhelm (@_fel1x) will be speaking on Solana program security and the patterns we still see repeating. 
>
> Drop by the Lock In stage at 4:55 to catch his talk. https://t.co/R6AiZwyeqX

**Media:**
- photo: https://pbs.twimg.com/media/G7yQfG7aMAAaj5x.jpg — no alt text provided by author


### Thread part 7 — @asymmetric_re — 2025-12-10 06:03 UTC (2025-12-10 07:03 WAT)

- URL: https://x.com/asymmetric_re/status/1998634763935166490
- Metrics (at fetch): bookmark 0, impression 842, like 2, quote 0, reply 0, retweet 0

> As the highest-attended Breakpoint so far, there’s a lot happening. If you are here in Abu Dhabi this week and haven’t crossed paths with us yet, come find us at an event or drop by the Dev Cave.


---

## 2025-12-08 · Thread · Asymmetric Research and @osec_io have established a shared leadership structure that aligns both tea


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-12-08 18:18 UTC (2025-12-08 19:18 WAT)

- URL: https://x.com/asymmetric_re/status/1998094768182890786
- Metrics (at fetch): bookmark 11, impression 11882, like 116, quote 6, reply 36, retweet 12

> Asymmetric Research and @osec_io have established a shared leadership structure that aligns both teams while each continues to operate independently.
>
> Full details below. https://t.co/WjQtwiD5Lb

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/1998092909686734848/img/S-6AEH2QbB3PLPJ2.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-12-08 18:18 UTC (2025-12-08 19:18 WAT)

- URL: https://x.com/asymmetric_re/status/1998094770523247007
- Metrics (at fetch): bookmark 0, impression 713, like 6, quote 0, reply 1, retweet 0

> This is an important step for our work. Security demands across blockchains have grown, and projects now operate on systems where design choices, runtime behavior, and operational decisions are tightly linked.


### Thread part 3 — @asymmetric_re — 2025-12-08 18:18 UTC (2025-12-08 19:18 WAT)

- URL: https://x.com/asymmetric_re/status/1998094773018857881
- Metrics (at fetch): bookmark 0, impression 459, like 5, quote 0, reply 1, retweet 0

> This new leadership structure strengthens how both groups support every layer of a project’s needs.
>
> Research, engineering, audits, monitoring, and incident response will move with clearer direction and better coordination.


### Thread part 4 — @asymmetric_re — 2025-12-08 18:18 UTC (2025-12-08 19:18 WAT)

- URL: https://x.com/asymmetric_re/status/1998094775531327694
- Metrics (at fetch): bookmark 0, impression 1126, like 6, quote 0, reply 2, retweet 0

> AR’s long-term, embedded model remains the same. We’re focused on guiding clients through full system design, ongoing development, and high-pressure situations.


### Thread part 5 — @asymmetric_re — 2025-12-08 18:18 UTC (2025-12-08 19:18 WAT)

- URL: https://x.com/asymmetric_re/status/1998094777821380635
- Metrics (at fetch): bookmark 0, impression 1052, like 6, quote 0, reply 0, retweet 0

> With two technical groups working in sync under one leadership direction, clients will get even better support across their entire security stack.


---

## 2025-11-25 · Post · A big moment and exciting milestone for the team at Fogo. Happy to be part of it. Congratulations on


### Post — @asymmetric_re — 2025-11-25 18:14 UTC (2025-11-25 19:14 WAT)

- URL: https://x.com/asymmetric_re/status/1993382755691065802
- Metrics (at fetch): bookmark 0, impression 3790, like 25, quote 1, reply 2, retweet 4

> A big moment and exciting milestone for the team at Fogo. Happy to be part of it. Congratulations on mainnet! https://t.co/CxPxJhWMBB

**Quoted post** 1993364659769118808: not readable via the API (deleted, private, or withheld).


---

## 2025-11-24 · Thread · Congrats to the Monad team on this milestone! We're now live on Monad as part of the mainnet validat


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-11-24 15:07 UTC (2025-11-24 16:07 WAT)

- URL: https://x.com/asymmetric_re/status/1992973274213650684
- Metrics (at fetch): bookmark 2, impression 5472, like 19, quote 2, reply 2, retweet 0

> Congrats to the Monad team on this milestone! We're now live on Monad as part of the mainnet validator cohort. https://t.co/D6L3paawwL

**Quoted post** 1992956417263935947: not readable via the API (deleted, private, or withheld).


### Thread part 2 — @asymmetric_re — 2025-11-24 15:07 UTC (2025-11-24 16:07 WAT)

- URL: https://x.com/asymmetric_re/status/1992973276109480415
- Metrics (at fetch): bookmark 1, impression 668, like 3, quote 0, reply 0, retweet 0

> It has been great being part of this journey on both the infrastructure and security side, and we’re excited to keep supporting the network as it grows.


---

## 2025-11-12 · Thread · Our CEO @claudijd recently joined Dirt (@exo_tech_) on The Latest Development podcast.


### Post — @asymmetric_re — 2025-11-12 18:35 UTC (2025-11-12 19:35 WAT)

- URL: https://x.com/asymmetric_re/status/1988677013629210855
- Metrics (at fetch): bookmark 7, impression 3359, like 54, quote 2, reply 20, retweet 1

> Our CEO @claudijd recently joined Dirt (@exo_tech_) on The Latest Development podcast.
>
> From leading Mozilla’s offensive security team to navigating one of web3’s biggest hacks, JC shares what it takes to operate through chaos, build trust, and stay consistent when it matters. https://t.co/sQwFkU2ZsS

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/1988675153879056384/img/iUsRgh6vdAJmXUh_.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-11-12 18:35 UTC (2025-11-12 19:35 WAT)

- URL: https://x.com/asymmetric_re/status/1988677015147573704
- Metrics (at fetch): bookmark 0, impression 683, like 1, quote 0, reply 0, retweet 0

> Full episode ↓
> https://t.co/SCx2TybtTM


---

## 2025-11-06 · Post · Big milestone coming up for @monad.


### Post — @asymmetric_re — 2025-11-06 16:16 UTC (2025-11-06 17:16 WAT)

- URL: https://x.com/asymmetric_re/status/1986467806733607331
- Metrics (at fetch): bookmark 0, impression 2379, like 15, quote 0, reply 1, retweet 0

> Big milestone coming up for @monad.
>
> Proud to be contributing on the infra and security side as they move toward mainnet. https://t.co/5O2xTbqZn7

**Quoted post** 1986087005386842568: not readable via the API (deleted, private, or withheld).


---

## 2025-10-18 · Post · Proud to help host the new Anchor bounty program with the @SolanaFndn. Focused on strengthening Anch


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-10-18 15:11 UTC (2025-10-18 16:11 WAT)

- URL: https://x.com/asymmetric_re/status/1979565927650955558
- Metrics (at fetch): bookmark 2, impression 8206, like 35, quote 1, reply 0, retweet 1

> Proud to help host the new Anchor bounty program with the @SolanaFndn. Focused on strengthening Anchor and supporting a more secure Solana ecosystem. https://t.co/ln1GZ7U8qv

**Quoted post (full text):**

    #### Quoted post — @SolanaFndn — 2025-10-17 15:13 UTC (2025-10-17 16:13 WAT)
    
    - URL: https://x.com/SolanaFndn/status/1979204100400038113
    - Metrics (at fetch): bookmark 51, impression 109890, like 288, quote 12, reply 54, retweet 50
    
    > We've launched a new security bounty program for Anchor, offering rewards of up to $100k for vulnerabilities that affect production code.
    >
    > If you think you’ve found an issue, we want to hear from you. Details on scope and eligibility below ↓ [pic.x.com/qUFPrMSekk]
    
    **Media:**
    - media `3_1979203918031708160` (details not returned by the API)
    


---

## 2025-10-02 · Thread · Celebrating the launch of @doublezero's mainnet.


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-10-02 16:07 UTC (2025-10-02 17:07 WAT)

- URL: https://x.com/asymmetric_re/status/1973781838188708213
- Metrics (at fetch): bookmark 6, impression 13736, like 64, quote 1, reply 4, retweet 12

> Celebrating the launch of @doublezero's mainnet.
>
> A step toward improved performance, reduced latency, and a faster, more efficient Solana.
>
> Why it matters ↓ https://t.co/WnbnWS3L32

**Media:**
- photo: https://pbs.twimg.com/media/G2Q42Rma8AArEpG.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-10-02 16:07 UTC (2025-10-02 17:07 WAT)

- URL: https://x.com/asymmetric_re/status/1973781839874842773
- Metrics (at fetch): bookmark 0, impression 274, like 5, quote 0, reply 1, retweet 0

> Since testnet:
> - 9 → 40+ points of presence
> - 10x capacity, many routes now 100 Gbps
> - Global reach: 8 → 18 locations
>
> Improvements at this layer expand what’s possible at the protocol and application layers.


### Thread part 3 — @asymmetric_re — 2025-10-02 16:07 UTC (2025-10-02 17:07 WAT)

- URL: https://x.com/asymmetric_re/status/1973781840986325154
- Metrics (at fetch): bookmark 1, impression 824, like 6, quote 0, reply 1, retweet 0

> A faster Solana unlocks new use cases:
> - Trading systems needing nanosecond responsiveness
> - Real-time apps that demand low latency
> - More complex contracts without throughput limits


### Thread part 4 — @asymmetric_re — 2025-10-02 16:07 UTC (2025-10-02 17:07 WAT)

- URL: https://x.com/asymmetric_re/status/1973781842127200700
- Metrics (at fetch): bookmark 1, impression 846, like 7, quote 0, reply 1, retweet 0

> For AR, this was about a shared vision: increase bandwidth and reduce latency (IBRL).
>
> Alongside our Cohort 0 partners, we’re glad to contribute to the future of high-performance blockchains.
>
> https://t.co/ME7xHAp5zO


---

## 2025-10-01 · Post · 0⃣0⃣ https://t.co/TVqKlF7hvE


### Post — @asymmetric_re — 2025-10-01 19:03 UTC (2025-10-01 20:03 WAT)

- URL: https://x.com/asymmetric_re/status/1973463901317767469
- Metrics (at fetch): bookmark 0, impression 1717, like 15, quote 0, reply 0, retweet 1

> 0⃣0⃣ https://t.co/TVqKlF7hvE

**Quoted post** 1973387434646794625: not readable via the API (deleted, private, or withheld).


---

## 2025-09-24 · Thread · GitHub Actions are a powerful automation tool, but also a prime target for supply-chain attacks.


### Post — @asymmetric_re — 2025-09-24 16:20 UTC (2025-09-24 17:20 WAT)

- URL: https://x.com/asymmetric_re/status/1970886189587759268
- Metrics (at fetch): bookmark 7, impression 2412, like 17, quote 1, reply 1, retweet 2

> GitHub Actions are a powerful automation tool, but also a prime target for supply-chain attacks.
>
> During @SEC_T_org, Security Researcher Simon Gerst (@intrigus_) broke down real vulnerabilities, defenses that work, and how to limit damage if an exploit occurs.
>
> Full talk below ↓


### Thread part 2 — @asymmetric_re — 2025-09-24 16:20 UTC (2025-09-24 17:20 WAT)

- URL: https://x.com/asymmetric_re/status/1970886190791623048
- Metrics (at fetch): bookmark 5, impression 1030, like 3, quote 0, reply 0, retweet 0

> https://t.co/sDXpCvumcz


---

## 2025-09-23 · Post · A solid start to the Ship Safely podcast. AR's CEO (@claudijd) reflects on insights from major DeFi 


Tags (automatic): Smart contract / DeFi


### Post — @asymmetric_re — 2025-09-23 16:31 UTC (2025-09-23 17:31 WAT)

- URL: https://x.com/asymmetric_re/status/1970526463721173342
- Metrics (at fetch): bookmark 1, impression 1633, like 10, quote 1, reply 0, retweet 0

> A solid start to the Ship Safely podcast. AR's CEO (@claudijd) reflects on insights from major DeFi hacks, parallels in web2 and web3 culture, and why layered defenses are non-negotiable. https://t.co/PFiCuV1GdS

**Quoted post** 1970469198204662095: not readable via the API (deleted, private, or withheld).


---

## 2025-09-22 · Thread · New post: @RelayProtocol’s contracts trusted Ed25519 verification without validating offsets, openin


### Post — @asymmetric_re — 2025-09-22 17:01 UTC (2025-09-22 18:01 WAT)

- URL: https://x.com/asymmetric_re/status/1970171583735243197
- Metrics (at fetch): bookmark 47, impression 39870, like 111, quote 12, reply 6, retweet 15

> New post: @RelayProtocol’s contracts trusted Ed25519 verification without validating offsets, opening the door to forged allocator signatures and potential double-spends.
>
> @_fel1x details the bug, the risks it posed to cross-chain liquidity, and how the issue was addressed. [pic.x.com/uyg4CKFpeA]

**Media:**
- photo: https://pbs.twimg.com/media/G1dxYFFaoAEMZ9i.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-09-22 17:01 UTC (2025-09-22 18:01 WAT)

- URL: https://x.com/asymmetric_re/status/1970171585672974341
- Metrics (at fetch): bookmark 3, impression 1459, like 1, quote 0, reply 0, retweet 0

> Read the full post ↓
> https://t.co/0KHV2IjRhj


### Thread part 3 — @asymmetric_re — 2025-09-22 18:58 UTC (2025-09-22 19:58 WAT)

- URL: https://x.com/asymmetric_re/status/1970201157109981348
- Metrics (at fetch): bookmark 0, impression 1146, like 4, quote 0, reply 0, retweet 0

> @RelayProtocol @_fel1x ICYMI: We disclosed the issue privately to the @RelayProtocol team, and it was quickly patched.
>
> No funds were lost or remain at risk.


---

## 2025-09-17 · Thread · Threat Contained: marginfi Flash Loan Vulnerability by @_fel1x  


### Post — @asymmetric_re — 2025-09-17 12:20 UTC (2025-09-17 13:20 WAT)

- URL: https://x.com/asymmetric_re/status/1968288978182050226
- Metrics (at fetch): bookmark 102, impression 35451, like 155, quote 11, reply 6, retweet 26

> Threat Contained: marginfi Flash Loan Vulnerability by @_fel1x  
>
> A new instruction broke the flash loan logic, creating a way to borrow without repaying and putting $160M at risk. 
>
> We explain the vulnerability, potential impact, and how it was fixed. Full post below ↓


### Thread part 2 — @asymmetric_re — 2025-09-17 12:20 UTC (2025-09-17 13:20 WAT)

- URL: https://x.com/asymmetric_re/status/1968288980132331559
- Metrics (at fetch): bookmark 21, impression 7270, like 23, quote 2, reply 1, retweet 2

> https://t.co/3BNeK5MI8Y


### Thread part 3 — @asymmetric_re — 2025-09-17 12:20 UTC (2025-09-17 13:20 WAT)

- URL: https://x.com/asymmetric_re/status/1968288982053302594
- Metrics (at fetch): bookmark 2, impression 2390, like 10, quote 0, reply 1, retweet 0

> Thank you to the @marginfi team for collaborating on this post 🤝


---

## 2025-09-16 · Post · This is one of the most significant audit competitions to date. Honored to support @category_xyz as 


### Post — @asymmetric_re — 2025-09-16 11:57 UTC (2025-09-16 12:57 WAT)

- URL: https://x.com/asymmetric_re/status/1967920810863067427
- Metrics (at fetch): bookmark 3, impression 23319, like 214, quote 2, reply 17, retweet 12

> This is one of the most significant audit competitions to date. Honored to support @category_xyz as a security partner to ensure everything runs smoothly. https://twitter.com/monad/status/1967692955814334633

**Links in post:** https://twitter.com/monad/status/1967692955814334633

**Quoted post (full text):**

    #### Quoted post — @monad — 2025-09-15 20:52 UTC (2025-09-15 21:52 WAT)
    
    - URL: https://x.com/monad/status/1967692955814334633
    - Metrics (at fetch): bookmark 129, impression 322989, like 5616, quote 468, reply 1379, retweet 1901
    
    > Monad client is now open source --&gt; time for an audit competition
    >
    > A $500k unconditional prize pool is live on @code4rena
    >
    > Open for the next 27 days
    >
    > Competition link below 👇 [pic.x.com/xSWyIAiUBr]
    
    **Media:**
    - media `3_1967692013869973504` (details not returned by the API)
    


---

## 2025-08-14 · Thread · Live: Asymmetric Research x @DoubleZero Co-Branded Validator on Solana


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-08-14 17:09 UTC (2025-08-14 18:09 WAT)

- URL: https://x.com/asymmetric_re/status/1956040478132199570
- Metrics (at fetch): bookmark 4, impression 8606, like 30, quote 1, reply 3, retweet 6

> Live: Asymmetric Research x @DoubleZero Co-Branded Validator on Solana
>
> We believe in a globally distributed network.
>
> DoubleZero’s Delegation Program gives operators in underrepresented regions the infra and support they need to be competitive, and we’re proud to be part of it. https://t.co/30Lg6aW0z9

**Media:**
- photo: https://pbs.twimg.com/media/GyU_4Eqa4AIUSma.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-08-14 17:09 UTC (2025-08-14 18:09 WAT)

- URL: https://x.com/asymmetric_re/status/1956040481101766705
- Metrics (at fetch): bookmark 0, impression 975, like 3, quote 1, reply 1, retweet 0

> This validator builds on our long-standing history with DoubleZero, with AR being one of the first external teams to connect to their network. Its launch is another step toward our shared goal of strengthening Solana's core infrastructure and making the network more resilient and


---

## 2025-08-11 · Post · YTD, AR’s validator is 7 among 400k+ stake validators by p50 block reward (and 1 among Firedancer 


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-08-11 17:33 UTC (2025-08-11 18:33 WAT)

- URL: https://x.com/asymmetric_re/status/1954959354794480018
- Metrics (at fetch): bookmark 2, impression 2988, like 26, quote 0, reply 1, retweet 3

> YTD, AR’s validator is #7 among 400k+ stake validators by p50 block reward (and #1 among Firedancer validators in this group). 
>
> Thank you to the delegators who trust us with their stake. https://t.co/GaDFWkx1G0

**Media:**
- photo: https://pbs.twimg.com/media/GyFo1mRbsAAWGjI.jpg — no alt text provided by author


---

## 2025-08-06 · Post · Nice to have been part of the early rollout of Baby Raptr, an execution upgrade that improves block 


### Post — @asymmetric_re — 2025-08-06 17:31 UTC (2025-08-06 18:31 WAT)

- URL: https://x.com/asymmetric_re/status/1953147029796053056
- Metrics (at fetch): bookmark 1, impression 1753, like 9, quote 0, reply 0, retweet 1

> Nice to have been part of the early rollout of Baby Raptr, an execution upgrade that improves block times and performance under pressure. https://t.co/Eq5ng8a9uY

**Quoted post** 1953134733992640549: not readable via the API (deleted, private, or withheld).


---

## 2025-07-22 · Post · Huge congrats to the @FogoChain team on launching their public testnet. AR is proud to be participat


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-07-22 17:17 UTC (2025-07-22 18:17 WAT)

- URL: https://x.com/asymmetric_re/status/1947707467573694466
- Metrics (at fetch): bookmark 0, impression 1652, like 8, quote 0, reply 0, retweet 0

> Huge congrats to the @FogoChain team on launching their public testnet. AR is proud to be participating as a validator. https://t.co/G84egi7BZN

**Quoted post** 1947675149626458203: not readable via the API (deleted, private, or withheld).


---

## 2025-07-01 · Post · New blog post: Behind the Scenes of a Blocked Phishing Attempt by @jb_asymmetricre


### Post — @asymmetric_re — 2025-07-01 16:11 UTC (2025-07-01 17:11 WAT)

- URL: https://x.com/asymmetric_re/status/1940080828295557550
- Metrics (at fetch): bookmark 9, impression 6916, like 39, quote 4, reply 1, retweet 6

> New blog post: Behind the Scenes of a Blocked Phishing Attempt by @jb_asymmetricre
>
> An attacker posing as a well-known web3 founder messaged one of our engineers. We broke down the payload to demonstrate how even basic phishing tactics carry real risk.
> https://blog.asymmetric.re/threat-contained-behind-the-scenes-of-a-blocked-phishing-attempt/

**Links in post:** https://blog.asymmetric.re/threat-contained-behind-the-scenes-of-a-blocked-phishing-attempt/


---

## 2025-06-19 · Post · Lessons from early builds at Jump shaped how we approach embedded security. 


### Post — @asymmetric_re — 2025-06-19 18:04 UTC (2025-06-19 19:04 WAT)

- URL: https://x.com/asymmetric_re/status/1935760517177675877
- Metrics (at fetch): bookmark 3, impression 3630, like 37, quote 0, reply 0, retweet 1

> Lessons from early builds at Jump shaped how we approach embedded security. 
>
> Now, as Asymmetric Research, we continue to bring that model to high-trust teams building critical infrastructure through deep, long-term partnerships. https://twitter.com/jump_/status/1935435825207984228

**Links in post:** https://twitter.com/jump_/status/1935435825207984228

**Quoted post (full text):**

    #### Quoted post — @jump_ — 2025-06-18 20:33 UTC (2025-06-18 21:33 WAT)
    
    - URL: https://x.com/jump_/status/1935435825207984228
    - Metrics (at fetch): bookmark 168, impression 418762, like 736, quote 92, reply 230, retweet 65
    
    > @jump_ is re-introducing itself: the builders behind some of the most ambitious projects in crypto.
    > We are transforming real-world constraints into open-source, decentralized infrastructure and inviting builders and policymakers to shape the future of financial markets with us.
    > https://jumpcrypto.com/reintroducing-jump-crypto/
    
    **Links in post:** https://jumpcrypto.com/reintroducing-jump-crypto/
    


---

## 2025-06-16 · Post · This incident reinforces the importance of a proactive and evolving approach to stay ahead of emergi


### Post — @asymmetric_re — 2025-06-16 14:56 UTC (2025-06-16 15:56 WAT)

- URL: https://x.com/asymmetric_re/status/1934626179635617966
- Metrics (at fetch): bookmark 4, impression 2510, like 21, quote 0, reply 0, retweet 1

> This incident reinforces the importance of a proactive and evolving approach to stay ahead of emerging threats. Glad to partner with @_SEAL_Org and support ICF and ICL as they continue to harden their security practices. https://t.co/SI61J8ajds

**Quoted post** 1934598543467012424: not readable via the API (deleted, private, or withheld).


---

## 2025-06-03 · Post · Boredom &gt; Beauty: Why Code Quality Is Code Security by @johnsaigle


### Post — @asymmetric_re — 2025-06-03 17:02 UTC (2025-06-03 18:02 WAT)

- URL: https://x.com/asymmetric_re/status/1929946869884694975
- Metrics (at fetch): bookmark 14, impression 5529, like 42, quote 2, reply 1, retweet 6

> Boredom &gt; Beauty: Why Code Quality Is Code Security by @johnsaigle
>
> Some of the most devastating vulnerabilities stem from complexity, inconsistency, and chaos. This post explains why predictable, well-formed code is the foundation of security.
> https://t.co/xB1Lc2aALa


---

## 2025-05-28 · Thread · BE BORING.


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748459546689629
- Metrics (at fetch): bookmark 7, impression 4103, like 55, quote 1, reply 3, retweet 2

> BE BORING.
>
> That was our message on the main stage at Accelerate. Shift left, outlast the hype, and build the right systems so you can ship and NOT die.
>
> Our week at @SolanaConf echoed that mindset: measured moves, quiet wins, and a sense of purpose. Here’s how we showed up → https://t.co/pef9E24Zh1

**Media:**
- photo: https://pbs.twimg.com/media/GsC7l5obMAACuys.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748463715868780
- Metrics (at fetch): bookmark 0, impression 200, like 7, quote 0, reply 1, retweet 0

> On the main stage, our CEO @claudijd argued for the unglamorous path.
>
> The one where you move slower at the start, make fewer irrecoverable bets, and build infrastructure that lasts.
>
> Not just for the next season, but for the long haul. https://t.co/ZW6B4rIRAo

**Media:**
- photo: https://pbs.twimg.com/media/GsC76uebMAIca_X.jpg — no alt text provided by author


### Thread part 3 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748468170199057
- Metrics (at fetch): bookmark 0, impression 258, like 6, quote 0, reply 2, retweet 0

> Around a few dinner tables, we had some of our best conversations.
>
> The kind you don’t recap in threads.
>
> Partners and clients who weren’t there for the small talk, but to raise the bar on what's possible.


### Thread part 4 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748470288392546
- Metrics (at fetch): bookmark 0, impression 182, like 5, quote 0, reply 1, retweet 0

> NYC showed up too.
>
> Its energy sharpened our thinking, deepened our conversations, and was truly the ideal backdrop for an event focused on innovation.
>
> Accelerate captured this momentum, and we’re leaving inspired and grateful. https://t.co/su0Cwa3bO4

**Media:**
- photo: https://pbs.twimg.com/media/GsC8EYoaEAAwYr6.jpg — no alt text provided by author


### Thread part 5 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748473136243046
- Metrics (at fetch): bookmark 0, impression 125, like 5, quote 0, reply 1, retweet 0

> We also put down deeper roots in the city.
>
> Our team celebrated the launch of a new shared workspace, which means more time on the ground, more in-person conversations, and more opportunities to build alongside the people shaping this ecosystem.


### Thread part 6 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748474855919947
- Metrics (at fetch): bookmark 0, impression 116, like 5, quote 0, reply 1, retweet 0

> We quietly opened up our white-label validation service.
>
> The interest was immediate, from exactly the kinds of teams we want to work with: smart, serious, long-term builders.


### Thread part 7 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748476948926860
- Metrics (at fetch): bookmark 0, impression 163, like 5, quote 0, reply 2, retweet 0

> Downstairs at Scale or Die, we hosted the Dev Cave.
>
> Coffee, snacks, and conversations with the builders who shape this space. Shoutout to @solanamobile and @RaposaCoffeeCo for keeping us caffeinated.
>
> If you left with one of our shirts, congrats—they were gone fast. https://t.co/CIWmOh3G8P

**Media:**
- photo: https://pbs.twimg.com/media/GsC8NCza8AAxGml.jpg — no alt text provided by author


### Thread part 8 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748479826194651
- Metrics (at fetch): bookmark 1, impression 743, like 5, quote 0, reply 1, retweet 0

> We also had the opportunity to meet our two travel grant recipients, @J4X_Security and @daisygue_, in person.
>
> Bringing them to NYC and seeing them experience the energy of the @Solana ecosystem firsthand was a highlight of the week.


### Thread part 9 — @asymmetric_re — 2025-05-28 15:27 UTC (2025-05-28 16:27 WAT)

- URL: https://x.com/asymmetric_re/status/1927748481633988760
- Metrics (at fetch): bookmark 0, impression 653, like 5, quote 0, reply 0, retweet 0

> Accelerate wasn’t about announcements for us.
>
> It was a chance to reflect on how and why we build, reconnect with partners we respect, and create a space for those who keep showing up to do the work.
>
> Thanks to everyone who made it what it was.
>
> We’ll be back.


---

## 2025-05-21 · Post · Thank you to everyone who stopped by the Dev Cave during Scale or Die.


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-21 15:48 UTC (2025-05-21 16:48 WAT)

- URL: https://x.com/asymmetric_re/status/1925217024231313676
- Metrics (at fetch): bookmark 4, impression 2743, like 33, quote 0, reply 0, retweet 5

> Thank you to everyone who stopped by the Dev Cave during Scale or Die.
>
> It was a privilege to host a space like this for builders. Huge thanks to the entire @SolanaConf team and everyone who made this possible.
>
> We’ll be around the rest of the week! Reach out or come say hi. https://t.co/ajz9iXBpyk

**Media:**
- photo: https://pbs.twimg.com/media/Gre8QJ2XcAEcxne.jpg — no alt text provided by author
- photo: https://pbs.twimg.com/media/Gre9lRoW0AAUdYm.jpg — no alt text provided by author


---

## 2025-05-19 · Post · Join us in the Dev Cave! 


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-19 14:21 UTC (2025-05-19 15:21 WAT)

- URL: https://x.com/asymmetric_re/status/1924470526258373023
- Metrics (at fetch): bookmark 0, impression 3421, like 20, quote 1, reply 0, retweet 3

> Join us in the Dev Cave! 
>
> Coffee, snacks, comfy seating, and a livestream of the main stage. Downstairs at @SolanaConf Accelerate ↓ https://t.co/S7FqHTfvuW

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/1924469967400976384/img/-05JAgt2JBMpdOvX.jpg — no alt text provided by author


---

## 2025-05-17 · Thread · Accelerate (@SolanaConf) kicks off Monday. Come find us ↓ https://t.co/gC7k64a9fn


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-17 18:45 UTC (2025-05-17 19:45 WAT)

- URL: https://x.com/asymmetric_re/status/1923812078638207133
- Metrics (at fetch): bookmark 1, impression 1967, like 15, quote 0, reply 2, retweet 1

> Accelerate (@SolanaConf) kicks off Monday. Come find us ↓ https://t.co/gC7k64a9fn

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/1923805744500998144/img/ZkS-tkzJR8HbDjma.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-05-17 18:45 UTC (2025-05-17 19:45 WAT)

- URL: https://x.com/asymmetric_re/status/1923812080320123187
- Metrics (at fetch): bookmark 0, impression 746, like 3, quote 0, reply 1, retweet 0

> Dev Cave // Scale or Die
>
> A quiet space to decompress, catch up with friends, or go heads-down on whatever you're working on.
>
> Drop by for coffee, snacks, and some exclusive AR swag. https://t.co/DLtvePVh6L


### Thread part 3 — @asymmetric_re — 2025-05-17 18:45 UTC (2025-05-17 19:45 WAT)

- URL: https://x.com/asymmetric_re/status/1923812082043981961
- Metrics (at fetch): bookmark 0, impression 677, like 3, quote 0, reply 1, retweet 0

> On Tuesday, catch @claudijd on the main stage, talking about holistic security and lessons learned from working with high-stakes projects.
>
> See you in NYC! https://t.co/wWboaBnRDC

**Media:**
- photo: https://pbs.twimg.com/media/GrK9JWiWYAATWi5.jpg — no alt text provided by author


---

## 2025-05-15 · Post · New blog post: An Intro to Differential Fuzzing in Rust, by @nl_gripto &amp; @anarcheuz. It walks th


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-15 15:01 UTC (2025-05-15 16:01 WAT)

- URL: https://x.com/asymmetric_re/status/1923030955129770061
- Metrics (at fetch): bookmark 45, impression 12079, like 89, quote 4, reply 1, retweet 23

> New blog post: An Intro to Differential Fuzzing in Rust, by @nl_gripto &amp; @anarcheuz. It walks through building a pure-Rust JSON fuzzer from scratch, then extending it into a differential fuzzing harness capable of surfacing consensus bugs.
> https://t.co/yrwtnxAozi


---

## 2025-05-14 · Thread · Congrats to our travel grant recipients! 🎟️


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-14 17:03 UTC (2025-05-14 18:03 WAT)

- URL: https://x.com/asymmetric_re/status/1922699256441225337
- Metrics (at fetch): bookmark 2, impression 3073, like 22, quote 1, reply 2, retweet 5

> Congrats to our travel grant recipients! 🎟️
>
> @daisygue_ and @J4X_Security are heading to NYC next week for @SolanaConf.
>
> Glad to support their journey and excited to see what they take away from Accelerate.


### Thread part 2 — @asymmetric_re — 2025-05-14 17:03 UTC (2025-05-14 18:03 WAT)

- URL: https://x.com/asymmetric_re/status/1922699257863340107
- Metrics (at fetch): bookmark 0, impression 695, like 6, quote 0, reply 0, retweet 0

> A bit about them ↓
>
> @daisygue_, blockchain club coordinator @IEEEorg, student researcher working on DePIN &amp; cross-border payments, exploring full-time roles.
>
> @J4X_Security, independent security researcher focused on auditing &amp; currently exploring pre-Anchor Solana.
>
> See you in


---

## 2025-05-13 · Thread · We’ve heard from several teams that they want resilient, high-performing validators without running 


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-13 16:55 UTC (2025-05-13 17:55 WAT)

- URL: https://x.com/asymmetric_re/status/1922334883340333496
- Metrics (at fetch): bookmark 3, impression 4596, like 29, quote 2, reply 2, retweet 4

> We’ve heard from several teams that they want resilient, high-performing validators without running their own infrastructure.
>
> Until now, this was something we only did for existing partners, but we've decided to open this up as a white-label service ↓ https://t.co/2QXIwiHUbp

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/1922332942740946945/img/ufckNVfXelnmujNv.jpg — no alt text provided by author


### Thread part 2 — @asymmetric_re — 2025-05-13 16:55 UTC (2025-05-13 17:55 WAT)

- URL: https://x.com/asymmetric_re/status/1922334886490472676
- Metrics (at fetch): bookmark 0, impression 231, like 2, quote 0, reply 1, retweet 0

> AR operates some of the most reliable and performant validators in web3:
>
> - #1 Solana validator by fees collected: At times, we’ve led the network, reflecting both uptime and network optimization
> - Active across ecosystems like @Aptos, @Berachain, @Stacks and more https://t.co/jnH7x6d6P1

**Quoted post** 1899573561058337266: not readable via the API (deleted, private, or withheld).


### Thread part 3 — @asymmetric_re — 2025-05-13 16:55 UTC (2025-05-13 17:55 WAT)

- URL: https://x.com/asymmetric_re/status/1922334889031905570
- Metrics (at fetch): bookmark 0, impression 190, like 1, quote 0, reply 1, retweet 0

> What you get:
>
> – High-availability config (24/7 ops, patching, full logging)
> – Infra tailored to your strategy (Firedancer/Agave, governance prefs)
> – Rewards paid in native, USDC, or USD
> – World-class validator ops &amp; support


### Thread part 4 — @asymmetric_re — 2025-05-13 16:55 UTC (2025-05-13 17:55 WAT)

- URL: https://x.com/asymmetric_re/status/1922334890818670800
- Metrics (at fetch): bookmark 0, impression 622, like 0, quote 0, reply 2, retweet 0

> Why us? AR has built a reputation on quiet performance and verifiable results.
>
> We’ve led incident response, uncovered critical vulnerabilities, and maintained open-source tools like Solana Exporter.
>
> Security and stability are built into how we work.


### Thread part 5 — @asymmetric_re — 2025-05-13 16:55 UTC (2025-05-13 17:55 WAT)

- URL: https://x.com/asymmetric_re/status/1922334893326860409
- Metrics (at fetch): bookmark 0, impression 549, like 1, quote 0, reply 0, retweet 0

> If you’re looking to expand into validation or scale your coverage without spinning up infra, this is something we're now offering select partners.
>
> DMs open, or reach out here ↓
> https://t.co/6S2DogUdFl


---

## 2025-05-08 · Post · Respect to the Loopscale team for acting quickly and communicating clearly. 


### Post — @asymmetric_re — 2025-05-08 20:56 UTC (2025-05-08 21:56 WAT)

- URL: https://x.com/asymmetric_re/status/1920583674124177563
- Metrics (at fetch): bookmark 3, impression 1612, like 24, quote 0, reply 0, retweet 1

> Respect to the Loopscale team for acting quickly and communicating clearly. 
>
> We were glad to assist behind the scenes, and this kind of response helps raise the bar for the entire ecosystem. https://t.co/sdRA6Tzz5j

**Quoted post** 1920479216845336709: not readable via the API (deleted, private, or withheld).


---

## 2025-05-07 · Post · Attending Scale or Die at @SolanaConf? Join us in the Dev Cave, a dedicated space for anyone needing


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-05-07 17:02 UTC (2025-05-07 18:02 WAT)

- URL: https://x.com/asymmetric_re/status/1920162234313150919
- Metrics (at fetch): bookmark 4, impression 3174, like 28, quote 2, reply 1, retweet 8

> Attending Scale or Die at @SolanaConf? Join us in the Dev Cave, a dedicated space for anyone needing a break from the noise.
>
> Work, hang out, chat with fellow devs, test your skills with a secret challenge, and grab some exclusive AR swag ↓
> https://t.co/DLtvePVOWj


---

## 2025-05-06 · Post · We're happy to be part of a collective effort to strengthen security and address MEV-related risks o


### Post — @asymmetric_re — 2025-05-06 14:19 UTC (2025-05-06 15:19 WAT)

- URL: https://x.com/asymmetric_re/status/1919758994421244250
- Metrics (at fetch): bookmark 3, impression 2260, like 30, quote 0, reply 1, retweet 3

> We're happy to be part of a collective effort to strengthen security and address MEV-related risks on @monad_xyz. https://t.co/UM9BBMw22O

**Quoted post** 1918021362825789877: not readable via the API (deleted, private, or withheld).


---

## 2025-04-24 · Post · We're proud to support @commonwarexyz as their primary security and validator infrastructure partner


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-04-24 14:13 UTC (2025-04-24 15:13 WAT)

- URL: https://x.com/asymmetric_re/status/1915408654750421076
- Metrics (at fetch): bookmark 6, impression 3551, like 26, quote 0, reply 0, retweet 5

> We're proud to support @commonwarexyz as their primary security and validator infrastructure partner—helping design and review the foundational components of their modular primitives, and ensuring the Commonware Library is (and stays) production-ready. https://t.co/8cl6umZzwm

**Quoted post** 1915407345414492497: not readable via the API (deleted, private, or withheld).


---

## 2025-04-23 · Post · New blog post: Navigating Vulnerabilities in Solana CPIs, by @dooflin5. It breaks down how unchecked


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-04-23 17:00 UTC (2025-04-23 18:00 WAT)

- URL: https://x.com/asymmetric_re/status/1915088417081491818
- Metrics (at fetch): bookmark 46, impression 6408, like 72, quote 1, reply 2, retweet 23

> New blog post: Navigating Vulnerabilities in Solana CPIs, by @dooflin5. It breaks down how unchecked programs, signer privileges, and account handling pitfalls can lead to exploits—and how developers can design defensively.
>
> https://t.co/1RV6OglX58


---

## 2025-04-22 · Post · We'll be playing a big role at @SolanaConf this year:


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2025-04-22 17:01 UTC (2025-04-22 18:01 WAT)

- URL: https://x.com/asymmetric_re/status/1914726320392818973
- Metrics (at fetch): bookmark 8, impression 35375, like 118, quote 2, reply 13, retweet 26

> We'll be playing a big role at @SolanaConf this year:
>
> - Speaking on designing holistic security programs for high-stakes projects
> - Hosting a dedicated space for security-focused builders
> - Awarding a few travel grants
>
> Details to come. Accelerate. https://t.co/bPR05TEsmP

**Media:**
- video: https://pbs.twimg.com/amplify_video_thumb/1914726149277814784/img/MJlwqaTIUgpfC_YR.jpg — no alt text provided by author


---

## 2024-08-06 · Post · New blog post: Evmos Precompile State Commit Infinite Mint.  A critical vulnerability in EVM state c


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2024-08-06 12:31 UTC (2024-08-06 13:31 WAT)

- URL: https://x.com/asymmetric_re/status/1820799883260932364
- Metrics (at fetch): bookmark 43, impression 37236, like 69, quote 10, reply 2, retweet 16

> New blog post: Evmos Precompile State Commit Infinite Mint.  A critical vulnerability in EVM state commits during precompile execution could cause a mismatch between the state held within EVM and the Bank module, resulting in inflated contract balances. https://www.asymmetric.re/blog/evmos-precompile-state-commit-infinite-mint

**Links in post:** https://www.asymmetric.re/blog/evmos-precompile-state-commit-infinite-mint


---

## 2024-07-03 · Post · 🔥💃Calling all bounty hunters! @Immunefi is hosting a $1M prize pool to help secure Firedancer v0.1, 


Tags (automatic): Blockchain / L1-L2 / bridge, Platform: Immunefi


### Post — @asymmetric_re — 2024-07-03 17:57 UTC (2024-07-03 18:57 WAT)

- URL: https://x.com/asymmetric_re/status/1808560622444970438
- Metrics (at fetch): bookmark 11, impression 71871, like 175, quote 9, reply 20, retweet 64

> 🔥💃Calling all bounty hunters! @Immunefi is hosting a $1M prize pool to help secure Firedancer v0.1, a new Solana client written in C and Rust!
>
> https://immunefi.com/boost/firedancer-boost/

**Links in post:** https://immunefi.com/boost/firedancer-boost/


---

## 2024-04-23 · Post · New blog post: Cosmos IBC Reentrancy Infinite Mint. A critical reentrancy bug in ibc-go could have e


Tags (automatic): Smart contract / DeFi, Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2024-04-23 13:34 UTC (2024-04-23 14:34 WAT)

- URL: https://x.com/asymmetric_re/status/1782765042540138805
- Metrics (at fetch): bookmark 83, impression 116833, like 250, quote 39, reply 13, retweet 59

> New blog post: Cosmos IBC Reentrancy Infinite Mint. A critical reentrancy bug in ibc-go could have enabled the infinite mint of IBC tokens on Cosmos chains.
>
> https://www.asymmetric.re/blog/cosmos-ibc-reentrancy-infinite-mint

**Links in post:** https://www.asymmetric.re/blog/cosmos-ibc-reentrancy-infinite-mint


---

## 2024-02-26 · Post · We're thrilled to receive this grant from @WormholeFdn. Secure multichain messaging is a hard proble


### Post — @asymmetric_re — 2024-02-26 20:34 UTC (2024-02-26 21:34 WAT)

- URL: https://x.com/asymmetric_re/status/1762214667739333015
- Metrics (at fetch): bookmark 3, impression 15692, like 34, quote 1, reply 0, retweet 5

> We're thrilled to receive this grant from @WormholeFdn. Secure multichain messaging is a hard problem and we're honored to join the other Wormhole contributors on this critical mission. https://twitter.com/WormholeFdn/status/1762154243304063125

**Links in post:** https://twitter.com/WormholeFdn/status/1762154243304063125

**Quoted post** 1762154243304063125: not readable via the API (deleted, private, or withheld).


---

## 2024-02-23 · Post · We are hiring experienced security engineers and researchers to help us secure some of the most exci


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2024-02-23 13:49 UTC (2024-02-23 14:49 WAT)

- URL: https://x.com/asymmetric_re/status/1761025433527599609
- Metrics (at fetch): bookmark 11, impression 11814, like 37, quote 2, reply 1, retweet 16

> We are hiring experienced security engineers and researchers to help us secure some of the most exciting projects in the Solana ecosystem. Come work with us: https://jobs.ashbyhq.com/asymmetric.re/7b591444-899a-4536-ae99-191d5389adc5

**Links in post:** https://jobs.ashbyhq.com/asymmetric.re/7b591444-899a-4536-ae99-191d5389adc5


---

## 2024-02-13 · Post · New blog post: Ethereum Log Confusion in Polygon's Heimdall. A critical vulnerability in Polygon PoS


Tags (automatic): Blockchain / L1-L2 / bridge


### Post — @asymmetric_re — 2024-02-13 17:18 UTC (2024-02-13 18:18 WAT)

- URL: https://x.com/asymmetric_re/status/1757454172658556952
- Metrics (at fetch): bookmark 49, impression 25177, like 112, quote 10, reply 4, retweet 23

> New blog post: Ethereum Log Confusion in Polygon's Heimdall. A critical vulnerability in Polygon PoS that could have allowed a rogue validator to take over the Heimdall consensus layer, putting over $2B of crypto assets in the PoS bridge at risk. https://www.asymmetric.re/blog/polygon-log-confusion

**Links in post:** https://www.asymmetric.re/blog/polygon-log-confusion


---

## 2024-01-29 · Post · 👀 [pic.x.com/71fJyyhIJy]


### Post — @asymmetric_re — 2024-01-29 16:46 UTC (2024-01-29 17:46 WAT)

- URL: https://x.com/asymmetric_re/status/1752010388042862630
- Metrics (at fetch): bookmark 6, impression 14001, like 57, quote 3, reply 3, retweet 11

> 👀 [pic.x.com/71fJyyhIJy]

**Media:**
- photo: https://pbs.twimg.com/media/GFBkFImWcAALH_6.jpg — no alt text provided by author
