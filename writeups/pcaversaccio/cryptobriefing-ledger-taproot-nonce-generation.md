# cryptobriefing-ledger-taproot-nonce-generation

- **Source URL:** https://cryptobriefing.com/ledger-update-taproot-nonce-generation/
- **Fetched:** 2026-12-12
- **Researcher:** pcaversaccio
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Ledger Bitcoin app update changes how Taproot nonces are generated

Ledger logo by Wikimedia contributor, CC BY-SA 4.0

Version 2.6.0 moved the app toward the BIP-340 nonce method after a researcher flagged drained Taproot addresses.

Ledger has changed the way its [Bitcoin](https://cryptobriefing.com/markets/bitcoin/) app generates nonces for Taproot signatures, a change first reported by Bitcoin media outlet [TFTC](https://x.com/TFTC21/status/2131566074487250961). It sounds like plumbing. Plumbing matters when the pipes carry your private keys.

A nonce is a single-use value that goes into every digital signature. If it comes out predictable, an attacker may be able to work backward toward the key that made the signature.

## What changed

Before version 2.6.0, the Ledger Bitcoin app produced Taproot nonces using only the device’s hardware True Random Number Generator, or TRNG. BIP-340, the standard that defines Taproot’s Schnorr signatures, recommends a synthetic nonce approach instead.

The synthetic method feeds the private key and the message into nonce creation along with randomness, so a weak random source alone shouldn’t sink you. Ledger’s old setup relied entirely on the hardware generator.

A code change to bring the app closer to BIP-340 was merged in GitHub PR #574 on October 19, 2026. Version 2.6.0 shipped on November 12, 2026, and closed the exposure tied to predictable nonce generation.

### AI, tech, and the markets they move, in one daily briefing.

Daily. Free. Join 34,000+ readers across crypto, finance, and policy.

## The fallout

Researcher Robert Clarke flagged the problem on December 10, 2026, after spotting addresses that had been drained. Ledger confirmed the issue and urged users to update their devices.

Galaxy Research estimated that approximately 1,211 BTC was potentially at risk across about 52,000 reused Taproot addresses. Around 1.1 BTC was reportedly drained from 22 addresses between December 1 and December 10.

The exposure is narrow. Only Taproot addresses that spent funds using app versions below 2.6.0 are affected. Seed phrases and non-Taproot addresses are not affected.

## What this means for Ledger users

The fix is already out, but it only protects future signatures. Signatures produced on older app versions are already on-chain, so the recommended step is to move funds, not just update.

Users are advised to update Ledger’s OS and firmware first, then move funds, ideally to an address under a fresh seed on the updated device. Reusing those old Taproot addresses is what turns a theoretical weakness into a practical one.

**Disclosure:** This article was edited by John Chen. For more information on how we create and review content, see our [Editorial Policy](https://cryptobriefing.com/editorial-policy/).
