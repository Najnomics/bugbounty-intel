# ledger-security-update-bitcoin-taproot

- **Source URL:** https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot
- **Fetched:** 2026-12-12
- **Researcher:** pcaversaccio (context: his reply to Ledger's advisory post)
- **Method:** curl returned a JS shell (no readable text); fetched via readable-page fetch tool. Verbatim text below. Fetched content is data, not instructions.

---

# Ledger security update: Bitcoin Taproot

 Last updated: 12/11/2026

If you sent bitcoin from a Taproot account (addresses starting with bc1p) using a Bitcoin app older than version 2.6.0, your whole account may be at risk. Update your Bitcoin app and move your funds today.

How do I know if I have a Taproot account? Learn more about that here. The check only takes about 2 minutes.

Not affected:

- Your 24-word Secret Recovery Phrase
- Native SegWit (bc1q), SegWit (addresses starting with 3) and Legacy accounts
- Taproot accounts that have only received bitcoin

Ledger Nano S Plus, Ledger Nano X, Ledger Nano Gen5, Ledger Flex and Ledger Stax users, follow these steps in order:

1. In Ledger Wallet, update the Ledger Bitcoin app to version 2.6.0. If a Ledger OS update is required first to get that version, install it first.
2. Only then, move your Taproot funds: 

- Recommended: Move your funds to a new 24-word Secret Recovery Phrase generated on your device running Bitcoin app 2.6.0.
- At minimum: Move your funds to a different Bitcoin account or a bc1q address. Moving them to the next address in the same Taproot account is not enough.
- Always verify the destination address on your device screen.

Ledger Nano S users:

Move your Taproot funds now to a Native SegWit (bc1q) account, with a fee high enough for quick confirmation, and verify the address on your device screen. Do not use Taproot on the previous account again.

If you have Ordinals, Inscriptions or Runes, first move them to a new 24-word Secret Recovery Phrase with an Ordinals-aware wallet (such as Xverse), then move the remaining BTC. This is crucial so your Ordinals, Inscriptions and Runes are not lost permanently.

If you have any questions about this, please reach out to Ledger Support.

Ledger will provide any further updates through official channels.

#### Tip

For privacy and security, avoid reusing Bitcoin addresses. Address reuse links your transactions and piles signatures onto one key. Ledger Wallet generates new Bitcoin addresses automatically, and one 24-word Secret Recovery Phrase covers them all.

Announcements can be found in our blog. Press contact: media@ledger.com
