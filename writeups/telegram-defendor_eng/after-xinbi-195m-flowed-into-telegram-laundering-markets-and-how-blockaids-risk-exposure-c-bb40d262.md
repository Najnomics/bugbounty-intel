# 🔍 After Xinbi: $19.5M Flows Into New Telegram Laundering Markets

- **Source URL:** https://blockaid.io/blog/after-xinbi-195m-flowed-into-telegram-laundering-markets-and-how-blockaids-risk-exposure-catches-sanctions-evasion-in-real-time
- **Fetched:** 2026-12-10
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2403 (id 2403)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
## **Executive Summary**

The United Kingdom [sanctioned](https://www.gov.uk/government/news/uk-crackdown-on-vile-scam-centres-steps-up-with-sanctions-on-illicit-crypto-network) Xinbi Guarantee, a Telegram marketplace where Southeast Asian scam centers bought money laundering and other services, in March 2026. The United States [followed in September](https://www.justice.gov/usao-dc/pr/scam-center-strike-force-conducts-seizures-chinese-run-illicit-scammer-marketplace-and), designating the marketplace a criminal organization, seizing the Telegram channels it ran on, and freezing its wallets. A rival marketplace, Tiancheng Guarantee, publicly invited Xinbi's merchants to move over the day after the US sanctions. Tiancheng and a second market, Huabaoge, have received over 19.5 million USDT since late August 2026 through wallets that appear on no sanctions list.

Blockaid traced where the funds went and found users of the sanctioned marketplace paying the new markets within weeks. The 152 wallets that Xinbi's sanctioned addresses were paying in the week of the freeze now pay Tiancheng and Huabaoge, most of them switching only after their last payment from Xinbi. Tiancheng's deposit wallet keeps nothing and passes every payment through collection wallets to payouts and reserves, the structure of an organized operation. Two wallets opened the day after the freeze are already moving funds, one of them into Huabaoge's network.

This post walks through how the laundering markets operate on Telegram, what the blockchain shows about where Xinbi's funds went, and why screening against the sanctions list alone misses it. It then shows how [Blockaid's Risk Exposure](https://blockaid.io/compliance) flags a deposit or withdrawal whose wallet traces back to Xinbi even when that wallet itself is not yet sanctioned, so compliance teams operating onchain can block or review it before it settles.

## **Inside Telegram's Laundering Markets**

Scam operators in Southeast Asia end up with funds they have to move, cash out, and spend. They buy money laundering and other services from vendors on Telegram marketplaces known as guarantee markets. The market holds each payment in escrow until both sides deliver. Xinbi Guarantee ran one of them, and according to the US Treasury it [processed over $24 billion since 2022](https://home.treasury.gov/news/press-releases/sb0624) and was reportedly used by North Korean hackers.

*A vendor recruiting payment channels for "pure Ponzi-scheme funds", "no judicial complaints within seven days"*

The United Kingdom was the first country to sanction Xinbi, on March 26, 2026, under its Global Human Rights regime, for enabling and profiting from scam centers that use forced labor. The United States followed on September 7, when a federal court authorized the seizure of the Telegram channels hosting the marketplace. The Department of Justice's Scam Center Strike Force seized two Xinbi collection wallets holding about $12 million on September 9, with Tether's assistance, and restrained 47 more, placing a court hold on about $52 million in a single day. The Treasury's sanctions office, OFAC, designated Xinbi a Transnational Criminal Organization the same day and added 52 TRON addresses to its Specially Designated Nationals (SDN) list. Treasury also noted that when FinCEN acted against Huione, criminals simply moved to Xinbi.

The money moves as USDT on the TRON network. Each market advertises one deposit wallet, and vendors and customers send USDT there. Cash-out desks work alongside the markets, buying USDT and paying out yuan through bank, Alipay, or WeChat accounts.

A sanctions list names addresses, and the people behind those addresses can open new ones. When a market is cut off, its vendors and customers keep the same business and take it to the next market, and their exposure goes with them. On the blockchain, a deposit that traces back to a sanctioned marketplace looks normal to the platform receiving it. US sanctions rules [hold the platform responsible for it regardless](https://blockaid.io/blog/a-billion-dollar-blind-spot-what-compliance-teams-miss-in-defi-transaction-monitoring), so the link is worth seeing before the deposit is accepted.

## **The Markets That Took Xinbi's Users**

Two operations took in Xinbi's users, and the figures below are as of November 18, 2026.

Tiancheng runs its business in the open, and its channel has posted since at least December 2025, so it is an existing operation that moved to a new wallet. Its main channels had about 194,000 subscribers for vendor listings, 92,000 for new groups, and 13,000 for official announcements as of October 2026.

Tiancheng's pinned announcement names its sole deposit address and says the old one was retired. The post is dated December 2, 2025 but marked as edited, and the address first became active onchain on August 27, 2026, so the address was most likely added later. That announcement is how Blockaid attributes the wallet to the market.

*"Tiancheng Guarantee - sole wallet deposit address TRC20: TUVtwLPGc1mtx3YJrbbvBziJyS9kopZoiP*

Tiancheng posted an emergency support offer on September 10, 2026, one day after the OFAC designation, for merchants hit by what it called the September 8 freeze of Xinbi-related funds. The offer carried a 1,000 USDT credit, three months' free rent for posting a deposit, no group-opening fee, and free advertising. It stated that Xinbi private-group owners were welcome to move to Tiancheng.

*"Special event emergency support" for Xinbi (新币) merchants, 18.8K views*

Former Xinbi vendors are already there, and a gambling group described as formerly of Xinbi advertised on October 18 that it had posted a 3 million USDT deposit through Tiancheng's partner gambling hub. Tiancheng had been consolidating the sector before the Xinbi sanctions. It announced in March 2026 that it had paid 5 million USDT for the core channels and more than 1,800 groups of Tudou Guarantee, after earlier absorbing Jiuding Guarantee, and it claims about 80% of the sector's traffic.

## **Where Funds From Sanctioned Wallets Went**

Blockaid took all 52 TRON addresses that OFAC listed for Xinbi and checked where their USDT went.

### **1. 152 Wallets Moved From Xinbi to the New Markets**

The sanctioned addresses paid 152 wallets directly during the week of the freeze, September 1 to 8, a total of 1.60M USDT. Nine of them received that last payment on September 8 itself, the day Tether froze the Xinbi wallets. Every one of the 152 has since paid Tiancheng or Huabaoge. For 142 the first payment to a new market came only after the last payment from Xinbi, and the median switch took 18 days. Together they have sent 1.13M USDT to Tiancheng and 136k USDT to Huabaoge.

A wider recount on November 18, counting every direct payment since July 1, 2026 from the 52 addresses to any wallet that has paid the new markets, finds 451 wallets and 11.3M USDT. Of those, 440 switched only after their last Xinbi payment, and they have sent 3.5M USDT to Tiancheng and 179k USDT to Huabaoge. The 152 are the part of that set Xinbi was still paying in the freeze week.

### **2. Tiancheng's Deposit Wallet Is a Pass-Through That Keeps Nothing**

Tiancheng's deposit wallet passes every payment it receives to two collection wallets and holds nothing itself. From there the funds split between payout wallets, one of which has paid about 1,750 recipients, and reserve wallets. About 5.4M USDT sits in three reserve wallets and one collection wallet, down from 11.4M on October 19. The reserve wallet that held 3.88M then holds about 4,600 USDT now. None of it is frozen, and the balances move daily.

### **3. The Wallets Show Signs of an Organized Operator**

One reserve wallet carries the onchain name PayoutBufferV5, a versioned payout system. Funds also move in circles, with at least 6.7M USDT flowing from the operation's downstream wallets back to wallets that also pay the deposit address. That pattern is typical of in-house agents and may mean part of the volume is the same funds counted more than once. Two wallets were created on September 9, 2026, the day after the freeze. One has since sent 10.2M USDT to Huabaoge's partner wallet, and the other has moved 11.7M USDT on to other addresses.

Xinbi moved to USDD, another dollar stablecoin, after the freeze, but the two markets that took its users still settle in USDT, so Tether and law enforcement can still act.

## **Why Specially Designated Nationals (SDN) Screening Alone Misses This**

Any platform that accepts a deposit from one of these wallets is one step from a sanctioned entity, and a screen built on direct matches against the SDN list has four ways to miss that:

- **Xinbi's users kept trading after its addresses were listed** - The wallets that the sanctioned addresses were paying in the freeze week moved their business to Tiancheng or Huabaoge, most of them within weeks, and the wallets doing the paying sit on no list.
- **The new wallets match nothing** - Tiancheng's deposit wallet first saw funds in late August and Huabaoge's in late September, and neither market is sanctioned or frozen, so a direct match against the list returns a clean result.
- **The structure keeps moving** - A deposit wallet that keeps nothing, collection wallets that split the money, and wallets opened the day after the freeze mean the addresses a screen would need to know keep changing.
- **Wallets had no labels yet** - No public research named these wallets before this report, apart from the operators' own Telegram posts and generic suspicious tags on some explorers, and a screen that waits for an analyst to tag an address [stays a step behind the money](https://blockaid.io/blog/compliance-screening-needs-the-same-redundancy-youd-demand-from-any-critical-system).

Each of these gaps comes from treating the list as the whole of a counterparty's exposure, and the fix is to screen what that counterparty's own payments trace back to.

## **How Compliance Teams Catch the Exposure**

Based on the pattern across these findings, Blockaid recommends three defenses:

- **Trace exposure back through the payment chain** - A wallet one step from a sanctioned address carries that exposure. Screening should follow where a counterparty's funds came from and where they go, for as many steps as policy sets, and return a verdict on that history.
- **Watch for the structure before the label** - A deposit wallet that passes on almost all of its funds, thousands of senders feeding two wallets, money circling back, and new wallets created right after enforcement are detectable before the wallets are labeled. Screening should treat those patterns as exposure in their own right.
- **Screen before the money settles** - Deposits and withdrawals linked to these wallets can be blocked or reviewed before funds settle, while a block or a review is still simple.

Those defenses belong to the teams that approve deposits and withdrawals at exchanges, payment providers, and stablecoin issuers, and all three come down to one moment, because every one of these deposits reaches a screening decision before it settles.

## **How Blockaid's Risk Exposure Follows the Money**

Blockaid's Risk Exposure screens the history behind a counterparty's address. Every response returns a compliance verdict of benign, warning, or malicious. Behind the verdict sits a breakdown of the exposure by category, dollar amount, and share of transaction value, traced across as many steps as the team sets. A wallet that Xinbi's sanctioned addresses paid in the week of the freeze can be flagged on that history whether or not its own address appears on any list.

- **Risk Screening API for deposits** - The API screens each depositor before funds are accepted and returns the verdict and breakdown in real time, so a deposit from a wallet carrying Xinbi exposure can be blocked or routed for review at the moment it arrives. Screening extends to TRON addresses, where this activity runs.
- **Cosigner Policy Engine for withdrawals** - For teams that sign outflows through a multisig, [Blockaid's Cosigner](https://blockaid.io/cosigner) applies the same exposure thresholds to each receiving address in a transaction and rejects a withdrawal that breaches them, even after every approver has signed.
- **Labels that move with the money** - Risk Exposure draws on Blockaid's own detection engine, which tags addresses as stolen funds and fraud move, so the patterns above can be flagged as exposure before any list catches up. Signals from [Blockaid's Onchain Monitoring](https://www.blockaid.io/onchain-asset-security), which watches a team's own wallets and contracts for anomalous flows, feed that engine, including on the TRON network.

[Learn more about Blockaid's Risk Exposure →](https://blockaid.io/compliance)

## **Conclusion**

Sanctions removed Xinbi's addresses from the market and left its customers in business. Those customers moved to a marketplace that recruited them in public and a cash-out desk that pays them in yuan, and the money kept moving as USDT through wallets no list has caught up with. For compliance teams operating onchain, the work is to trace exposure back through a counterparty's payments, to treat the structure of an operation as exposure before its labels exist, and to make the screening decision before funds settle. 

Blockaid's Risk Exposure provides that screening in real time, on deposits and withdrawals, across the steps a policy sets. The next marketplace will make the same offer, and the teams that screen a counterparty's history will see it coming.

### **About Blockaid**

Blockaid is the onchain security platform trusted by the largest companies operating in Web3. Built by veterans of elite intelligence and cybersecurity units, Blockaid provides end-to-end protection for financial institutions, protocols, and end users, combining direct wallet and dApp integrations with real-time monitoring, detection, and response across smart contracts, infrastructure, and externally owned accounts. Since 2025, Blockaid has scanned over 6.3 billion transactions and blocked 585 million attacks. Blockaid is the security infrastructure behind Coinbase, MetaMask, Uniswap, Safe, and dozens of the most widely used platforms in the industry.

Learn more at [Blockaid.io](https://blockaid.io), and follow us on [X](https://x.com/blockaid_) and [LinkedIn](https://www.linkedin.com/company/blockaid).
