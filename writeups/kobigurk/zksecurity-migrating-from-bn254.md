# zksecurity-migrating-from-bn254

- **Source URL:** https://blog.zksecurity.xyz/posts/migrating-from-bn254/
- **Fetched:** 2026-12-12
- **Researcher:** kobigurk
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Ethereum has verified SNARKs over BN254 since 2017. This past week, the curve looks increasingly shaky, so let's discuss.

# Why Migrate?

On December 3, [Justin Drake wrote on X](https://x.com/drakefjustin/status/2128545577956782355) that "frontier mathematical superintelligence" 
had found an improved classical attack on elliptic curve discrete log. 
Pairing curves like BN254 and BLS12-381, he added, "are even more exposed". 
Three days later, he and Antonio Sanso [warned on the Ethereum Foundation blog](https://blog.ethereum.org/2026/12/06/bn254-security-warning) 
that "BN254 should now be treated as insecure, including against classical, non-quantum attackers."

[Raullen and his team announced a new paper today](https://x.com/Raullen/status/2130522955893682391) 
where they claim to have a classical attack on BN254, lowering it to 68 bits of security (cost given in dollars, exact units unspecified). 
This requires an expensive precomputation, costing in the billions of dollars, 
after which attacks on specific systems relying on BN254 are doable for tens of thousands of dollars. 
It's still research that needs to be verified.

[Gautam Botrel recently updated Twisted Towers](https://eprint.iacr.org/2026/2831), 
where he estimates attacks on the order of $2^{95.4}$ instructions for BN254 and $2^{120.4}$ for BLS12-381 (scalar 64-bit ARM instructions, not counting memory).

These attacks would allow an attacker to recover the discrete logarithm between any pair of group elements. This means the "toxic waste" (common reference string secrets) of Groth16 or KZG setups can be recovered, allowing an attacker to forge any number of proofs at no additional cost.

While all the *known* attacks on BN254 remain practically infeasible, teams relying on BN254 should plan a migration, but also should not do it in too big of a hurry:

I encourage rollups and apps using BN254 proofs to upgrade to hash-based SNARKs in due course. To minimise contract risk, do not rush. In the meantime, a careful review of defence-in-depth infrastructure and policies, both onchain and offchain, is justified.


# Why Not Panic?

As mentioned, all *known* attacks on BN254 remain practically infeasible for the moment.
The main thing you should know is that there are options. A migration is a heavy and fragile process if done in a rush. 
It requires updating the circuits, the contracts, maybe even a new setup. [I wrote about it last week.](https://blog.zksecurity.xyz/posts/fast-not-reckless-compassionate/)

The work involved depends on whether BN254 is only in your proof system, or whether the BN254 scalar field is also integrally linked to your circuits through Poseidon, Baby Jubjub, Grumpkin (in Noir), or another primitive over the scalar field.

# If BN254 Is Only in Your Proof System

It's the easier case. Upgrade the proof system and verifier, and keep your circuit logic. 
Groth16 and KZG-based systems also need a trusted setup on the new curve, 
and for Groth16 that includes a phase 2 for every circuit. 
Skipping it has [already been exploited in the wild](https://blog.zksecurity.xyz/posts/groth16-setup-exploit/).

There's still work to do. 
Circuits written for BN254 are sometimes hardcoded to it. 
Help can come from [Clean](https://clean.zksecurity.xyz/), to which we [added BLS12-381 support](https://github.com/Verified-zkEVM/clean/pull/531) this week. 
Clean circuits are written generically over the field's prime $p$, or at least make it explicit when they're not. A circuit without assumptions is proven for every prime field, BLS12-381's included, so most of the specs are generic. 
Some examples of specs that weren't: our versions of circomlib's `CompConstant`, `AliasCheck`, `Num2Bits_strict` and `Sign` assumed $p \< 2^{254}$ and had to be widened to 255 bits. 
In those cases, the proofs didn't work, rather than fail silently or introduce soundness errors. 
In contrast, in circomlib it's just a constant: `Sign` would silently give wrong answers when compiled for BLS12-381.

We highly suggest rewriting your circuits in Clean before moving forward to a new field. This will give you the ability to prove your circuits are sound even when such a big change is introduced. Check out our [introduction for developers](https://blog.zksecurity.xyz/posts/clean-for-programmers/). We are happy to help with that.

# If You Also Use Poseidon, Baby Jubjub, etc.

An attack on BN254 doesn't imply anything directly about the security of Poseidon and Baby Jubjub, 
although Poseidon has been dropped from the [Ethereum Foundation plans](https://cointelegraph.com/news/ethereum-foundation-drops-poseidon-post-quantum-plan) 
and Baby Jubjub has the same size as other curves the industry is concerned about. 
The main difficulty is that they're designed specifically for proving systems running on a specific field, 
and so the Poseidon variant that runs on BN254 doesn't run efficiently in other proving systems that use a different field.

For Merkle trees that are built using Poseidon, you have multiple options. If your tree is public, as it is in many protocols, you can migrate the tree offchain and have auditors and public verifiers check the new root, built with a different hash, matches the same set of leaves. You could also do that in a circuit, it's just a lot of hashes. Doable, but maybe not necessary.

The other case is when your hash includes secret data, e.g. when it's a commitment that includes a secret key. In this case, you can use non-native arithmetic for a one-off migration circuit to a new commitment, showing that you preserve the same secret. Ideally, you can move to new secrets altogether, but it's understandable if not all protocols can do it. In this case, protocols should also check related public keys haven't been exposed publicly, since then they'll be vulnerable to an attack on the elliptic curve. The period of migration should be time limited, or otherwise restricted in what users can do, since the system is vulnerable as long as the old verifier is active.

Emulating BN254's field means [limbs and range checks](https://blog.zksecurity.xyz/posts/zklogin/#rsas-non-native-arithmetic-in-zklogin), 
and under-constrained non-native arithmetic is a classic bug 
(we found some in, e.g. [gnark's standard library](https://reports.zksecurity.xyz/reports/consensys-gnark-std/)).

We've also published [zkGolf](https://zk.golf) challenges for exactly these non-native circuits, 
where people compete on the smallest circuit with a [Lean proof of correctness](https://blog.zksecurity.xyz/posts/zkgolf/).
Even if you are not on BN254, come and help people migrate by giving them cheaper circuits for more conservative proof systems!

# Where to Land?

The immediate path, if you need to migrate quickly, is BLS12-381, especially if you're running on Ethereum. 
Ethereum has precompiles for it ([EIP-2537](https://eips.ethereum.org/EIPS/eip-2537)). 
Circom and snarkjs have supported proving over it for a while, and just today got a [pull request](https://github.com/iden3/snarkjs/pull/646) to add support to Solidity verifiers for it. 
It's straightforward to use a Poseidon variant for it, and Jubjub exists as an alternative to Baby Jubjub.

BLS12-381 is still a pairing curve, and Vitalik Buterin said it's "[maybe within nation-state reach](https://x.com/VitalikButerin/status/2129619575419617493), in any case no longer comfortably safe". 
So BLS12-381 seems OK in the immediate term, though you should plan for a more substantial migration as soon as you can. Bigger pairing curves have been published by [Youssef](https://yelhousni.com/post/secp384k1/) recently too, which are also a good option to consider if you're able to do it, but they have no precompiles on Ethereum nor wide industry adoption.

The longer-term solution is hash-based SNARKs. Several already run in production, and research keeps getting them faster. There's still work to be done, though. Not all of them are zero-knowledge, which some applications need. Their proofs are on the order of tens or hundreds of kilobytes compared to the less than one kilobyte we had for Groth16 and PLONK, which is expensive to post and verify onchain. This will require deeper migration considerations, like new cryptographic primitive choices of hashes and signature schemes, offchain work to aggregate proofs, and more.

For guidance beyond BN254, stay tuned for a tool we created to track the wider migration, including a guide for proof systems. If you're planning a migration and want another pair of eyes on it, you are always welcome to [reach out](https://zksecurity.xyz/contact).

# Acknowledgements

Thanks to Mathias and Alin for helpful feedback!
