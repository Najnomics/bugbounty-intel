# ⚛️ Can Quantum Computing Crack Bitcoin? No Public Evidence Yet

- **Source URL:** https://blocksec.com/blog/can-quantum-computing-crack-bitcoin
- **Fetched:** 2026-12-16
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2465 (id 2465)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Bitcoin traded above US$81,000 on 4 November 2026. Barely a month later, it dipped below US$41,000.

Bitcoin kept going down. The rumour count kept going up.

First, AI had supposedly cracked RSA-2048. Then came a claim that OpenAI had solved a famous maths problem. A few days later, a research paper put a number on how fast a future quantum computer setup might recover a Bitcoin key. The number was 21 seconds.

So, did anyone actually break Bitcoin’s signatures?

**As of 15 December, there was no evidence that anyone had broken Bitcoin’s transaction signatures or RSA-2048 in practice.**

## How three stories became one

### The RSA rumour takes off

On 16 November, Anthropic shared unpublished results with a group of cryptographers around the time of a workshop at MIT. A rumour began to spread online. A rumour began to spread online that AI had cracked RSA-2048, one of the best-known systems in public-key cryptography.

On 30 November, Anthropic published four papers on lattice-based cryptography, an approach designed to resist quantum attacks, and **none of them showed that RSA-2048 had been cracked**.

More importantly, breaking RSA-2048 would take a large, error-corrected quantum computer capable of breaking real-world cryptography. **No one has one today. No one knows when that will change.**

### The warnings arrive

On 2 December, three US agencies said recent discoveries posed no immediate, widespread risk. But [the NSA](http://nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) urged the owners, operators and vendors of US national security systems to speed up the switch to post-quantum cryptography. Technology companies immediately backed the call.

That left some people wondering, “If nothing had been cracked, why was the NSA in such a hurry?”

On 5 December, OpenAI and Anthropic issued a [joint statement](https://openai.com/index/joint-statement-recent-advances-cryptography/). While testing unreleased AI models, they had found mathematical weaknesses in some of the cryptography already used to protect the internet.

That only added to the panic.

The companies didn’t say which algorithms were affected. They said the weaknesses posed no immediate risk to the public and didn’t affect NIST’s post-quantum standards.

### Cracked in 21 seconds

On 8 December, researchers from Google Quantum AI and Sweden’s KTH published a [preprint](https://arxiv.org/abs/2612.13694?utm_source=chatgpt.com). They estimated that 13 fast quantum computers linked by a quantum network could recover a Bitcoin private key in about 21 seconds. The clock starts after the machines have done the prep work and the target public key is known.

Still, the 21 seconds came from a calculation. No one has publicly demonstrated a quantum computer powerful enough to carry out the attack.

## What did the research actually show?

### Did anyone crack RSA-2048?

Try multiplying 17 by 23. Now start with 391 and try to find the two prime numbers that multiply to make it. Yes, you can work it out, but it’s harder.

RSA relies on that second job becoming extremely hard when the numbers are much bigger. RSA-2048 uses a number more than 600 digits long.

Therefore, breaking RSA-2048 needs a large, error-corrected quantum computer. Unfortunately, no one has yet been able to build such a device.

### Could a quantum computer recover a Bitcoin key in 21 seconds?

Your private key signs a Bitcoin transaction. The network uses your public key to verify the signature. If someone recovered your private key, they could sign their own transaction and spend the bitcoin that key controls.

But by 14 December, nobody had publicly demonstrated a practical break of either curve in this episode.

The Google Quantum AI and KTH preprint estimated that a group of fast quantum computers could recover a secp256k1 private key in about 21 seconds once the machines were ready and the public key was known.

The required hardware is beyond what has been publicly demonstrated.

## What can you do now?

### If you hold bitcoin

1. **Use a fresh receiving address each time.**
A fresh address delays exposure only when the address type hides the key and the public key hasn’t already been shared elsewhere.
2. **Separate savings from spending.**
A wallet for everyday transfers gives you fewer reasons to spend from long-term holdings and reveal keys that are still off-chain.
3. **Keep your recovery phrase offline and limit who sees your xpub.**
An extended public key, or xpub, lets someone work out many of your wallet’s public keys. Share it only with services you trust with that access.

The later your public key appears on the blockchain, the less time an attacker has to target it. For long-term protection, Bitcoin needs signatures that can resist quantum attacks and a safe way for people to move the bitcoin they already hold.

### If you run a business in blockchain

1. **Find where you use cryptography.**
Start with website certificates, customer data, payment signatures and software updates. Write down which changes depend on a vendor, cloud provider or hardware security module.
2. **Decide what to tackle first.**
Fix unsafe configurations and replace disallowed algorithms. Give early attention to systems that sign payments and data that needs to stay secret for years. For example, someone could record encrypted traffic today and try to read it years later, while the information is still sensitive.
3. **Test one real workflow.**
Pick a manageable system and try an upgrade. Check that connected systems still work, measure what changes and practise rolling back before you expand the rollout.

## How the industry is preparing

### Exchanges move funds to new addresses

[Binance is moving some funds it keeps offline](https://www.binance.com/en/post-quantum-security?utm_source=chatgpt.com) to new addresses. The public keys for those addresses have never appeared on the blockchain. Binance also pledged at least US$10 million to support research and tools for the move to post-quantum cryptography.

On 10 December, [Coinbase said it was switching to single-use Bitcoin wallets](https://www.coinbase.com/blog/coinbases-product-readiness-for-post-quantum-and-other-cryptography-updates?utm_source=chatgpt.com). It expects to finish around 19 January 2027. Both exchanges still use Bitcoin’s existing signatures. The moves keep public keys out of sight for longer.

### Bitcoin developers draft new signing rules

[Nine Bitcoin developers aim to have draft proposals ready by the end of January 2027](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166?utm_source=chatgpt.com). Developers have already shared an early design for adding quantum-resistant signatures. The proposals will go through public review.

### Ethereum and Solana prepare upgrades

The [Ethereum Foundation is aiming for early 2027](https://pq.ethereum.org/transition/?utm_source=chatgpt.com) for its Hegotá upgrade. The upgrade would let users choose quantum-resistant signatures.

Solana developers have tested quantum-resistant signatures on a test network. They aim to add new protections for assets on the live network by 31 March 2027.

### Tech companies update their plans and policies

Cloudflare moved its target for completing its post-quantum upgrade from 2029 to 2027.

On 8 December, [Anthropic updated Claude’s rules](https://claude.com/changelog/cyber-safeguards-cryptanalysis?utm_source=chatgpt.com) to ban using it to develop new or better ways to break widely used cryptography. The rules still allow defensive work, such as adding encryption to an app or finding bugs in its cryptography code.

For Bitcoin, adding new signatures is only the first step. Wallets will need to create them, and the network will need to check them. Exchanges will need to update how they handle withdrawals. People who hold bitcoin in older wallets will need a safe way to move their funds.

*Visit BlockSec official website>>>*
