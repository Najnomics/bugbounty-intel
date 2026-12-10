# fast-not-reckless-compassionate

- **Source URL:** https://blog.zksecurity.xyz/posts/fast-not-reckless-compassionate/
- **Fetched:** 2026-12-10
- **Researcher:** zksecurityXYZ
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

The coming year is going to be confusing and scary to many of us. Researchers don't know what's waiting around the corner, with [AI accelerating attacks on cryptography](https://blog.zksecurity.xyz/posts/post-ai-post-quantum/), sometimes behind closed doors. Engineers will face pressure to migrate to NIST-recommended signatures. CEOs will be demanded answers on whether their businesses are affected, and some of them may severely be.

The main thing we should all remember is that we're all in this together. This is one of the times where it's bigger than our individual jobs and bigger than our corner in the industry - it affects almost everyone. And so, we must approach it seriously and fast, but we can't be reckless, and we must be compassionate.

[The NSA urged the industry to immediately transition to post-quantum cryptography](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF). A few of the largest companies in the world explicitly voiced their support of this message, with some announcing they'll perform a [full transition to post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap). Applied cryptographers, such as [Filippo Valsorda](https://words.filippo.io/nsa-advisory/), speculated on what is the extent of the problem and estimated important elliptic curves and signature algorithms we use today are likely within reach of being broken. More companies have announced their accelerated post-quantum transition timelines.

This strengthens the feeling that we have to take it seriously and we have to do it fast. This transition takes a village, we need:

1. To figure out what cryptographic components are broken and what to replace them with
2. To educate the engineers that are implementing these, and onboard many more
3. Secure and audited cryptography libraries for post-quantum signatures

# What is happening with cryptography?

Nobody knows yet for sure, though the current prevalent speculation I see around me is that there's something wrong with the current sizes of elliptic curves, and that moving to bigger ones is a possible stop-gap in the short term (CNSA 1.0). [Google Chrome announced](https://blog.google/security/keeping-https-connections-safe-in-chrome/) it will stop trusting certificate authorities with P-256 keys in 2027. The NSA, in their list of recommended algorithms from 2025 in CNSA 2.0, excluded elliptic curves altogether.

According to these documents, the way forward is symmetric cryptography (AES), lattice-based algorithms for signatures and key exchange (ML-KEM, ML-DSA), hash-based algorithms for signatures (LMS, XMSS) and traditional hashes (larger variants of SHA2, SHA3).

*Edit, December 4:* these are the recommendations, not necessarily what's strictly considered secure. Some argue we're already using too much, see [Too Much Crypto](https://eprint.iacr.org/2019/1492), Filippo's [post on 128-bit keys](https://words.filippo.io/128-bits/), djb's [SHARCS 2009 paper](https://cr.yp.to/hash/collisioncost-20090823.pdf) on quantum hash collisions, and [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final), which considers AES-128 good enough against quantum attackers. Thanks to [Zooko](https://x.com/zooko) for pointing this out.

Interestingly, some parts aren't broken, even when elliptic curves are used. For example, when Pedersen commitments are used, the information behind them remains hidden even if the curve is broken. They lose their binding properties, meaning you can open the commitment to any message, but the hidden message will not be revealed. This is because their hiding property is information-theoretically secure, meaning that even an attacker with unbounded power cannot break it. There are more cases such as this, especially in protocols that involve multiple layers of cryptography, and it's important to distinguish what is actually broken and what is not.

# Education

Some of this cryptography is more common knowledge among applied cryptographers, some is not.

I remember a similar situation in the not-so-distant past, where people were starting to get comfortable with BLS signatures, me included. BLS signatures are appealing, for example, when you want to aggregate many signatures on the same message from many different signers into a single small signature. It has been deployed in the blockchain space by multiple notable chains.

One component of BLS signatures that was relatively unique at the time was hash-to-curve. RSA and ECDSA don't need it. In hash-to-curve, you take your message and obtain a random-looking point on the elliptic curve. In most academic papers you don't really have to get into the details of how to do it, and doing it properly wasn't standardized or agreed upon until a few years ago.

A common mistake I've seen around me at the time was the following: instead of hashing to curve directly, engineers would hash-to-field, obtaining a field element, and multiplying it by the generator of the curve. That seemed reasonable, since the result is still random-looking. The thing is that there is one other requirement - you must not know the discrete logarithm between the generator of the curve and the hash. Unfortunately, when you hash-to-field first, this exact hash is the discrete log. This allows completely forging signatures.

I can understand why it happened - hashing to a field element is straightforward, hashing to a curve point isn't. It requires more consideration to do properly and more complex operations. Yet, it must be done.

I can also see why people just getting into new cryptography would make mistakes that are similar in style. For example, in ML-DSA you must check that one of the signature elements is "not too big", and reject if it is. If the signer doesn't check it, information about its private key might leak.

This kind of "new cryptography mistakes" is something I've been interested in for many years, and one of the main reasons Anna Rose and I started the ZK Hack puzzles. They were focused on immediately relevant advanced cryptography, often with a style of problems I've seen around me. The puzzles, together with the other educational materials produced there, have been a resource for engineers and researchers to onboard, learn and join a set of people that know the pitfalls.

You'll hear more new terms before this is all done. *Crypto agility* means being able to swap out your cryptographic schemes easily. *Hybrid signatures* combine two or more signature schemes, so they stay secure as long as one of them is. And there will be more.

Educational and onboarding materials and guides will be needed for this kind of new cryptography as well.

# How not to be reckless?

This is what we'll all have to figure out the next year. Some teams had a head start, and already designed, implemented and even deployed post-quantum signature algorithms. There are multiple libraries used in production, in the wide internet infrastructure and in the blockchain industry. They're considered production ready and are used in practice. That said, it's clear they're less battle-tested than libraries for ECDSA and RSA which have received adversarial attention for many years.

We've also often seen new implementations rising up, since existing implementations don't always fit a specific application's needs - the wrong language, mismatch in architecture, the performance isn't good enough, and more.

I expect it to happen, and this time with a big time pressure. Done improperly, it can put us at greater risk than an unknown attack.

# What's next?

We're all in this together and there's a lot of work to do. This is going to be a scary and painful period, and the best thing we can do is to adopt a spirit of collaboration, and refrain from personal attacks. I believe that most people that are discussing these topics are well-meaning and can contribute. We just have to be open to discuss, listen and be compassionate. It's easy to get caught up in the drama. When the next bug is found, or the rushed implementation turns out to be broken, we need to help out.

You are always welcome to reach out to discuss.
