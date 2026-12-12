# bitcoinmagazine-ledger-taproot-flaw

- **Source URL:** https://bitcoinmagazine.com/news/ledger-confirms-flaw-in-older-bitcoin
- **Fetched:** 2026-12-12
- **Researcher:** pcaversaccio
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Hardware wallet maker Ledger confirmed Friday that users who sent bitcoin from Taproot addresses with older versions of its Bitcoin app could have their keys exposed, and told affected owners to move their funds today after a developer warned that some Taproot wallets had been emptied.

“If you use Bitcoin Taproot (bc1p) and have sent bitcoin from an address using a Ledger Bitcoin app older than 2.6.0, treat the whole account as potentially at risk and move your funds today,” Ledger [wrote on X](https://x.com/Ledger/status/2131323321278943706) at 4:40 a.m. ET. “Your secret recovery phrase is not affected,” the company said.

In a second update at 6:43 a.m. ET, Ledger [said](https://x.com/Ledger/status/2131354207596744812) that “approximately 1 BTC has been identified in transactions consistent with potential exploitation,” adding that the figure “may evolve.”

## How the warning unfolded

Developer Robert Clarke issued an [“Urgent security warning”](https://x.com/robertjfclarke/status/2131155113192329631) on X at 5:32 p.m. ET on Thursday, 11 hours before Ledger’s confirmation. He said he had been helping people whose Taproot bitcoin addresses were emptied.

“In each case only the Taproot address was taken,” Clarke wrote. “Balances on other addresses from the same seed phrase were left untouched.”

Galaxy Research put the potential exposure at about 1,200 BTC, or 0.006% of supply, in a [post](https://x.com/glxyresearch/status/2131256199534280881) at 12:14 a.m. ET on Friday. Its chart counts 1,211 BTC in 51,855 Taproot addresses that had signed 55 or more inputs before Nov. 12. The count covers addresses signed by any device or software, so it is “a ceiling for Ledger users,” the firm said.

Galaxy also said it had found [22 Taproot addresses](https://x.com/glxyresearch/status/2131256214767984912) emptied between Dec. 1 and Dec. 10 “in a way that fits the reports.” Each had signed 61 or more inputs, and the total taken was 1.1 BTC.

## What caused the flaw

Galaxy said the problem is “almost certainly specific to Ledger’s Bitcoin app, not a flaw in Taproot or in Bitcoin itself.” The firm said Ledger changed how the app makes Taproot signature nonces, the one-time numbers used in each signature, in version 2.6.0 to “the method Taproot’s own spec recommends.”

Ledger’s code on GitHub shows that change. A [pull request](https://github.com/LedgerHQ/app-bitcoin/pull/574) titled “Improve BIP-340 conformance,” merged on Oct. 19, switched Taproot signing away from “only relying on the TRNG,” the device’s hardware random number generator, to the nonce method BIP-340, the Taproot signature standard, recommends. Ledger’s [changelog](https://github.com/LedgerHQ/app-bitcoin/blob/2.6.0/CHANGELOG.md) dates version 2.6.0 to Nov. 12 but does not list the change.

Because past signatures stay on the public blockchain, an update does not undo signatures made before the fix, which is why Ledger tells affected users to move their funds.

## What Ledger users should do

Ledger said Native SegWit (bc1q), nested SegWit and legacy accounts are not at risk, and neither are Taproot accounts that have only received bitcoin.

For owners of the Nano S Plus, Nano X, Nano Gen5, Flex and Stax, Ledger listed steps “in order.” Users should first update the Bitcoin app to 2.6.0 in Ledger Wallet, updating Ledger OS first if needed. “Only then” should they move their Taproot funds, the recommended destination being “a new seed generated on your device running Bitcoin app 2.6.0.” At minimum, users can move funds “to a different account or a bc1q address,” but “the next address in the same Taproot account is not enough,” the company said.

Owners of the original Nano S were told to move their Taproot funds now to a Native SegWit (bc1q) account, “with a fee high enough for quick confirmation,” and not to use Taproot on the previous account again. Ledger told users to verify the destination address on the device screen.

Ledger also warned that it “will never call, DM, or ask for your 24-word recovery phrase.”

The notice adds to a difficult year for hardware wallets. Block’s Bitkey wallet [said Monday](https://bitcoinmagazine.com/news/blocks-bitkey-wallet-says-attacker) that an attacker reached customer data tied to 8,708 email addresses through a shipping partner. Ledger spent the fall investigating [tampered hardware wallets](https://bitcoinmagazine.com/news/ledger-tampered-wallets-berlin-dubai) sold through resellers, and Coinkite told Coldcard owners whose seeds were made on flawed firmware to [create a new seed and move their coins](https://bitcoinmagazine.com/news/coldcard-postmortem-seed-flaw).

At the time of writing, the bitcoin price is near $46,700.
