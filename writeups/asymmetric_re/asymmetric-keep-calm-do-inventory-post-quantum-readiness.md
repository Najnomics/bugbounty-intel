# asymmetric-keep-calm-do-inventory-post-quantum-readiness

- **Source URL:** https://asymmetric.com/blog/keep-calm-do-inventory-a-practical-guide-to-post-quantum-readiness/
- **Fetched:** 2026-12-18
- **Researcher:** asymmetric_re
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

[← All posts](../../blog/)

# Keep Calm, Do Inventory: A Practical Guide to Post-Quantum Readiness

If the past few weeks left you feeling that you should be *Doing Something About Quantum*, you aren’t alone. The good news is that the most important things you should be doing are the same as they were a month ago. The bad news is that they’re no longer optional.

This post will help banks, fintechs, SaaS companies, and anyone who owns TLS, SSH, an internal PKI, or a code-signing pipeline take a calm, measured approach despite the recent headlines.

In short, no widely used cryptography is publicly known to have been broken in practice. The one exception worth flagging is BN254, a curve used in blockchain systems, which has been weakened enough that the Ethereum Foundation, among others, now says to treat it as insecure (more below).

For everyone else, the advice is simple: find your cryptography, turn on hybrid key exchange, and make sure you can swap algorithms without a rewrite. Above all, stop assuming you still have years to get this done.

The thread running through all of this is crypto agility: in NIST’s words, [the capabilities needed to replace and adapt cryptographic algorithms](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final). With AI speeding up cryptanalysis, it matters more than any single algorithm choice.

Two things can’t wait:

- **If you run TLS:** from March 15, 2027, Chrome will reject any publicly trusted certificate chain with a root or intermediate CA key on ECDSA P-256. Ask your CA about your chains now (more in the 90-day plan below).
- **If you build on or rely on on-chain ZK verifiers, rollups or privacy pools:** check whether they use BN254. Our companion piece, [After BN254: Pairings, Proofs and What Comes Next](https://x.com/asymmetric_re/status/2133279030355153193), covers how to find and fix your exposure.

## Timeline

| Date | What happened | 
|---|---|
| Nov 30 | Anthropic publishes a quantum attack on structured lattices | 
| Dec 2 | US agencies say AI labs found weaknesses in cryptography in use | 
| Dec 3 | Chrome sets a March 15, 2027 cutoff for P-256 certificate authorities | 
| Dec 5 | OpenAI and Anthropic: NIST’s post-quantum standards are unaffected | 
| Dec 6 | Ethereum Foundation: treat BN254 as insecure | 
| Dec 7 | Reporting points to elliptic curves | 
| Dec 10 | Reported attack cost: hundreds of millions to billions of dollars | 

Anthropic [published papers](https://x.com/AnthropicAI/status/2127538548119339339) describing a quantum attack on the lattice math behind NIST’s new standards. An [independent panel of cryptographers](https://cirg.org/statements/1/) called its cost “galactic”: a theoretical result that is nowhere near practical at the sizes NIST uses. US agencies said AI labs had found unnamed weaknesses in some cryptography in use today, and OpenAI and Anthropic confirmed that NIST’s post-quantum standards are not affected.

An [Ethereum researcher claimed](https://x.com/drakefjustin/status/2128545577956782355), without published evidence, that there was an improved classical attack on elliptic curves. Google set a [March 2027 cutoff](https://blog.google/security/keeping-https-connections-safe-in-chrome/) for P-256 certificate authorities in Chrome, and Mozilla [said Firefox will prefer P-384 over P-256](https://blog.mozilla.org/en/mozilla/post-quantum-transition/) where post-quantum key exchange isn’t available.

The [New York Times](https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html) also reported that the labs’ finding concerns elliptic curves. Ethereum, Solana and Bitcoin developers all accelerated their migration plans.

## Three clocks

Post-quantum readiness used to mean one deadline: the day someone builds a large enough quantum computer ([Q-Day](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/)).

It now helps to separate two threats.

- Post-quantum means staying secure once large quantum computers exist, since they would break the public-key algorithms most systems rely on today, such as RSA and elliptic curves.
- Here, we use [post-AI](https://eprint.iacr.org/2026/3141) to mean surviving faster progress in cryptanalysis, increasingly driven by AI, which can weaken today’s algorithms well before any quantum computer arrives, and may affect the new post-quantum algorithms too.

Between them, there are now three clocks running: the first is post-quantum, the other two are post-AI. The rest of this guide covers decisions that hold up whichever way the next paper lands.

### The quantum clock: years away, but getting closer

A large quantum computer breaks RSA, Diffie-Hellman and elliptic curves outright, and the estimates keep shrinking. In March, [Google put 256-bit elliptic curves](https://research.google/blog/safeguarding-cryptocurrency-by-disclosing-quantum-vulnerabilities-responsibly/) within reach of under 1,200 logical qubits. In December, Cloudflare [moved its deadline](https://blog.cloudflare.com/project-quantum-leap/) for full post-quantum security from 2029 to the end of 2027.

The near-term risk is “harvest now, decrypt later”: traffic recorded today is decrypted once the machine exists. [Mosca’s inequality](https://eprint.iacr.org/2015/1075) is the simplest test. Add the years your data must stay secret to the years your migration will take. If that exceeds the years until a quantum computer arrives, you’re already late for that data.

Regulators are converging on 2030 to 2035 ([US](https://csrc.nist.gov/pubs/ir/8547/final), [UK](https://www.ncsc.gov.uk/news/pqc-migration-roadmap-unveiled), [EU](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography)), and NIST has [promised a more aggressive timeline](https://www.nist.gov/node/1924576). Unless you work with governments, these dates likely don’t bind you directly. They will still reach you through your banks, cloud providers and auditors.

### The classical clock: already ringing for BN254

On December 6, the Ethereum Foundation said [BN254 should be treated as insecure](https://blog.ethereum.org/2026/12/06/bn254-security-warning), even against classical computers. The curve was designed for 128-bit security, but [Vitalik Buterin](https://x.com/VitalikButerin/status/2129619575419617493) and [recent research](https://eprint.iacr.org/2026/2831) put it below 80 bits on current estimates, before counting any new findings.

If you build on blockchains, our [companion piece](https://x.com/asymmetric_re/status/2133279030355153193) covers this in greater depth. For everyone else, it’s a reminder that a classical break can arrive years before a regulator’s deadline, and with little warning.

### The cryptanalysis clock: nobody can read it

AI systems are now producing mathematical results faster than peer review was built to absorb. On November 30, Anthropic released [lattice papers with machine-checked proofs](https://github.com/anthropics/formal-math/tree/main/lattices), describing a quantum attack on the math underneath ML-KEM and ML-DSA. An independent panel, [CIRG](https://cirg.org/statements/1/), called its scale “galactic” and advised continuing to migrate.

The bigger news concerns today’s cryptography. On December 2, [US agencies](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) said AI labs had found weaknesses in “some cryptography currently in use”, without naming algorithms. Three days later, [OpenAI and Anthropic](https://www.anthropic.com/news/joint-statement-cryptography) confirmed that NIST’s post-quantum standards are not affected.

Reporting since points to [elliptic curves](https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185), with Anthropic researchers [reportedly estimating](https://cointelegraph.com/news/anthropics-elliptic-curve-attack-could-cost-hundreds-of-millions-to-billions) an attack would cost hundreds of millions to billions of dollars, which one cryptographer described as out of reach for ordinary attackers but within potential reach of nation-states. No curve has been named, and no practical attack has been shown publicly. Justin Drake has [claimed something similar](https://x.com/drakefjustin/status/2128545577956782355), without published evidence. Another reason to move towards [crypto-agile](https://csrc.nist.gov/projects/crypto-agility) systems.

### What the three clocks mean together

- **Confidentiality can’t wait:** Long-lived secrets need post-quantum key exchange now, before recorded traffic becomes readable.
- **Signatures can’t wait either:** A classical break exposes them the day it lands, so you need a migration path and keys you can rotate within weeks.
- **Agility is the common answer:** Know where your cryptography is and be able to change it without a rewrite, and use hybrids to buy time, at some cost in speed and size, so that a break in one algorithm isn’t enough on its own.

## What’s already done for you

Current browsers, CDNs, [OpenSSL 3.5](https://openssl-library.org/post/2025-04-08-openssl-35-final-release) and [OpenSSH 10](https://www.openssh.com/pq.html) already use hybrid post-quantum key exchange by default. [About 73% of human traffic to Cloudflare](https://blog.cloudflare.com/project-quantum-leap/) is protected this way, which covers data in transit. Signatures, which authorize payments, ship software and prove identity, are still on you.

## Choosing algorithms

| Job | Use | If you need more margin | 
|---|---|---|
| Key exchange (TLS, VPN, SSH) | Hybrid X25519MLKEM768 ( [RFC 10024](https://www.rfc-editor.org/info/rfc10024/)) | ML-KEM-1024 | 
| Signatures | ML-DSA ( [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)) | ML-DSA-87 | 
| Certificates, code signing | [Composite ML-DSA](https://www.rfc-editor.org/info/rfc10073/) with ECDSA or RSA | SLH-DSA ( [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)) | 
| Firmware, HSM roots | LMS / XMSS ( [SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final)), never where a backup can reuse state | SLH-DSA | 

**Beyond the standards.** FN-DSA (Falcon), HQC, FrodoKEM, Classic McEliece and NIST’s [round-3 signature candidates](https://www.nist.gov/news-events/news/2026/05/nine-candidates-advance-third-round-additional-digital-signatures-pqc) all have their uses, but none has a final NIST standard yet.

That means no FIPS-validated modules, few audited implementations and parameters that may still change. Assessments can also flip quickly: [HAWK was withdrawn](https://hawk-sign.info/) by its own team this year, and Classic McEliece went from ISO standard to a [BSI warning](https://postquantum.com/security-pqc/classic-mceliece-key-recovery-bsi/) in four months. If these are under your consideration, use them only alongside a standard scheme, and only for a specific reason.

*Quantum-safe* hardware links (QKD) should be considered [no substitute](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cybersecurity-Resources/) either.

## The trade-offs

- **Size:** signatures grow from 64-512 bytes today to between roughly 1 and 50 KB. Test certificate chains, handshakes and anything with a fixed-size field.
- **Complexity:** hybrids mean two implementations to get right, and negotiation that isn’t authenticated invites downgrades.
- **Bugs:** most failures will be in young libraries, not the math. Prefer formally verified code like [mlkem-native](https://github.com/pq-code-package/mlkem-native), and audit your integration.

## The playbook

| If you are... | Most exposed | Start here | 
|---|---|---|
| A bank, payment company or fintech | Payment and banking APIs, HSM-held keys, internal PKI, long-lived customer and transaction data | Move to stacks with hybrid key exchange on by default; protect long-lived secrets first; ask your HSM and payment-network vendors about signatures specifically | 
| A SaaS or cloud platform | TLS on every leg (including service-to-service), SSH, customer-facing certificates, code signing, encrypted backups | Turn on hybrid key exchange everywhere, check certificate chains before March 2027, and plan your signing roots | 
| A device or firmware maker | Firmware and update signing, secure boot roots, keys fixed in hardware | Find every key that can’t be rotated in the field; plan composite or LMS/XMSS signatures for new roots | 
| A crypto or blockchain team | Validator and wallet keys, ZK verifiers, bridge, admin and upgrade keys | Start with our [BN254 and crypto readiness piece](https://x.com/asymmetric_re/status/2133279030355153193), then use the plan below for everything off-chain | 

**Next 90 days**

- Inventory every key and certificate: algorithm, owner, how long it must stay secure, and whether it can be upgraded ([CycloneDX CBOM](https://cyclonedx.org/capabilities/cbom)).
- Ask your HSM, cloud and payment vendors the [ASD/CISA/NSA questions](https://www.cyber.gov.au/publication/post-quantum-questions-to-ask-your-vendors), especially about signatures.
- Turn on hybrid key exchange on every TLS leg, internal ones included.
- By March 15, 2027, move public certificate chains off P-256 CAs, [or Chrome will reject them](https://blog.google/security/keeping-https-connections-safe-in-chrome/). Remove TLS 1.0 and 1.1, SHA-1 and MD5 while you’re there.
- Name one owner for the plan.

**Next 6 to 12 months**

- Migrate long-lived secrets and hard-to-rotate keys first, then anything that signs.
- Stop hardcoding algorithms, and make sure no upgrade path depends only on the keys you’re replacing ([NIST CSWP 39](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final)).
- Rehearse each key rotation. Rushed migrations are when phishing works.

**Revisit the plan** quarterly, and whenever NIST publishes its revised timeline, officials name the affected curves, or a credible estimate puts the lattice attack near real-world parameters, keeping an eye on [CIRG](https://cirg.org/) and [NIST](https://csrc.nist.gov/projects/post-quantum-cryptography).

Crypto agility applies at every layer: TLS 1.3 already negotiates algorithms per connection, which is how [hybrid key exchange](https://www.rfc-editor.org/info/rfc10024/) was able to spread without breaking anything, and chains like [Tempo](https://tempo.com/blog/tempo-is-going-post-quantum/) and [Monad](https://monad.xyz/blog/pqai-readiness-q1-2027) are now building the same flexibility into accounts so users can change keys without changing addresses.

Wherever you can, design your own systems so that swapping an algorithm is a configuration change rather than a migration project.

## What we’re doing

Asymmetric Research is part of [Solana’s Post-Quantum Working Group](https://x.com/asymmetric_re/status/2130689602981892406), contributing to the on-chain programs track, and a founding member of Tempo’s [Post-Quantum Readiness Group](https://x.com/asymmetric_re/status/2130109086570324061). This group brings together wallets, custodians, on- and off-ramps, bridges, and DeFi teams to agree on shared post-quantum standards and migrate the infrastructure on Tempo by Q1 2027 (or as soon as it’s safe to). The premise is one that this guide shares: upgrading a chain doesn’t protect the payment flows built on top of it unless the wallets, signers, and bridges move too.

We’re also working on this in Washington through the Open Protocol Security Coalition (OPSeC), which we founded with the DeFi Education Fund (DEF) and [SEAL](https://securityalliance.org/). At OPSeC’s [Secure by Design Summit](https://www.defieducationfund.org/open-protocol-security-coalition-opsec-announces-inaugural-event/) in January, we’ll run a post-quantum breakout for security practitioners on what a coordinated migration takes and where teams are likely to get stuck.

Most of the migration work is still ahead, and it will happen inside individual teams. We expect to spend our time there, on inventories, audits, key ceremonies, and testing.

## What’s next

Expert assessments can now change in a matter of days, so the teams that handle this best won’t be the ones that picked the perfect algorithm, but the ones that know where their keys live and can change them without a rewrite, whether they run a validator, a lending protocol or a payroll system.

If you’d like a second pair of eyes on BN254 exposure, a cryptographic inventory, or a post-quantum implementation before it ships, [get in touch](https://asymmetric.com/contact/), and we’re happy to talk it through.
