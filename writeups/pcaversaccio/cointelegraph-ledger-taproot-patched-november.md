# cointelegraph-ledger-taproot-patched-november

- **Source URL:** https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november
- **Fetched:** 2026-12-12
- **Researcher:** pcaversaccio
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

[Helen Partz](/authors/helen-partz)staff writerEdited by

[Yohan Yun](/authors/yohan-yun)staff editor

[Helen Partz](/authors/helen-partz)staff writer

[Yohan Yun](/authors/yohan-yun)staff editor

# Ledger says Bitcoin Taproot flaw was patched in November

[Latest News](/category/latest-news)PublishedDec 11, 2026

Ledger faces questions over its November security update after publicly acknowledging a Bitcoin Taproot vulnerability following reports of stolen funds.

*Update (Dec. 11, 12:35 pm UTC): This article has been updated to include additional commentary from Ledger.*

Ledger fixed a security flaw affecting Bitcoin Taproot addresses in November, weeks before publicly confirming the vulnerability on Friday, the hardware wallet maker told Cointelegraph.

Ledger [acknowledged](https://x.com/Ledger/status/2131323321278943706) the vulnerability in a Friday post on X, urging users who sent Bitcoin ([BTC](https://cointelegraph.com/price-indexes/bitcoin)) from Taproot addresses using older versions of its Bitcoin app to update their software and move their funds.

“A general security hardening update released in November 2026, version 2.6.0 of the Bitcoin app, also closed this avenue,” Ledger told Cointelegraph. The company said that users do not need to generate new recovery phrases, as the vulnerability does not affect them.

Ledger said legacy, Native SegWit and nested SegWit accounts, as well as Taproot accounts that have only received Bitcoin, are not affected by the vulnerability.

The vulnerability stems from how older versions of Ledger’s Bitcoin app signed Taproot transactions, potentially allowing attackers to obtain users’ private keys from past transactions recorded on the blockchain. [Developers found that repeatedly spending Bitcoin](https://cointelegraph.com/news/outdated-ledger-users-warned-of-possible-bitcoin-taproot-security-flaw) from the same Taproot address could expose its private key.

### Ledger’s November update made no mention of Taproot flaw

Ledger’s GitHub changelog [dates](https://github.com/LedgerHQ/app-bitcoin/blob/2.6.0/CHANGELOG.md) version 2.6.0 of its Bitcoin app to Nov. 12 but makes no mention of the Taproot vulnerability or the need for affected users to move their funds.

In a follow-up statement to Cointelegraph, Ledger said the November update was a general security improvement rather than a response to a potential exploit.

“In this case, the improvement in the Bitcoin app version 2.6.0 was a general security hardening, rather than a response to any potential exploit,” Ledger said, adding that the update also closed the avenue to exploitation in Bitcoin Taproot.

The company did not respond to Cointelegraph’s questions about when it first became aware of the vulnerability or whether it advised affected users to move their funds in November.

Ledger also did not say whether it had confirmed any cases of users losing funds due to the vulnerability or whether it would consider compensating affected users.

### Reports of stolen Bitcoin assets preceded Ledger disclosure

Taproot addresses, identifiable by their “bc1p” prefix, are a [type of Bitcoin address introduced in 2021](https://cointelegraph.com/news/bitcoin-soft-fork-days-away-as-taproot-upgrade-closes-in) to improve transaction privacy and efficiency. They are also commonly used to hold Bitcoin-based assets such as Ordinals and Runes tokens.

Reports of suspected thefts surfaced earlier this week, with Bitcoin Ordinals community member SuZhe [reporting](https://x.com/SuZhe_eth/status/2130648473771126956?s=20) on Wednesday that a friend had lost four NodeMonkes collectibles and Runes holdings from a Ledger wallet.

**Related: Ledger’s early implant warnings deserved more action, Karpelès says**

Satflow co-founder Robert Clarke [raised concerns about the vulnerability](https://cointelegraph.com/news/outdated-ledger-users-warned-of-possible-bitcoin-taproot-security-flaw) on Thursday after helping several users whose Taproot addresses had been drained while other addresses associated with the same recovery phrase remained unaffected.

Ledger advised affected users to update their Bitcoin app before moving funds to a new wallet or different account. Ledger Nano S users should instead move funds immediately to a Native SegWit (bc1q) account.

### Galaxy identifies 1,211 BTC in potentially exposed addresses

Galaxy Research, the research division of digital asset company Galaxy, [identified](https://x.com/glxyresearch/status/2131256207058837753?s=20) around 52,000 Taproot addresses holding 1,211 BTC that each signed at least 55 transaction inputs, the approximate threshold for potential exposure to the vulnerability.

The estimate covers Taproot addresses regardless of the signing device used, though Galaxy [said](https://x.com/glxyresearch/status/2131277968852836721?s=20) the vulnerability is “almost certainly specific” to Ledger’s Bitcoin app rather than Bitcoin itself.

**Related: Coldcard reveals how Bitcoin wallet flaw went undetected for over 5 years**

The researchers also [identified](https://x.com/glxyresearch/status/2131256214767984912?s=20) 22 Taproot addresses that were emptied from Dec. 1 through Thursday in a manner consistent with reports of the vulnerability.

A combined 1.1 BTC was withdrawn from the addresses, with the funds remaining unmoved as of Friday, Galaxy said.

**Magazine: Bitcoin’s race to PQAI: Can Bitcoiners agree on an upgrade in time?**

### Start your day with crypto news and analysis for a professional audience.

[Subscribe](/newsletters/daybreak)

[Editorial Policy](/editorial-policy)and aims to provide accurate and timely information. Readers are encouraged to verify information independently.
