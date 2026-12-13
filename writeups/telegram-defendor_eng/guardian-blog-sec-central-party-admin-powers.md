# Guardian — SEC central party test: which admin powers count

- **Source URL:** https://guardian.security/blog/sec-central-party-admin-powers/
- **Fetched:** 2026-12-13
- **Channel:** @defendor_eng (msg 2454, linked from @GuardianAudits thread)
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text). Fetched content is data, not instructions.

---

# The SEC Central Party Test: Which Admin Powers Count

Part of our [guide to multisig best practices](/blog/multisig-best-practices/)

**Quick answer.** Under SEC staff FAQ 1.5 (November 2, 2026), a central party oversees participation when it has unilateral authority over access, voting processes, consensus or code. Those powers sit in pause, blacklist, upgrade, validator and forced transfer roles.

## Video transcript

Four admin powers can make a crypto protocol a central party under the SEC's new staff FAQ. Each one maps to functions you can read onchain.

The Division of Corporation Finance added FAQ 1.5 on November 2, 2026. It reflects staff views, not a rule, and has no legal force. The legal call belongs to counsel.

A central party has unilateral authority to grant or limit access, change voting processes, control who validates, or modify code and reverse transactions. The test applies at any level, protocol, validator or user.

In code, that means pause roles and blacklists, upgrade keys over the governor or timelock, validator and sequencer sets, and proxy admins, forced transfers, admin burns and rescue functions.

There are two carve-outs. Every material aspect runs automatically by rules-based code, or discretion flows solely through broad-based governance. There is no emergency pause carve-out.

A team multisig is hard to fit within broad-based governance. Its signers are often affiliated, and a timelock in front of it adds notice, not independence.

Under FAQs 2.4 and 2.5, the staff's views on issuer statements and buyback announcements apply only once a functional system has no central party.

Build counsel a record from deployed contracts. Scope every contract, list each power, resolve every holder, mark each bypass of governance, and document the history.

Read the full article for the counsel checklist, or talk to Guardian about mapping your admin powers.

The SEC's March 17, 2026 interpretive release says a functional crypto system has no central party that oversees participation. It did not say what overseeing participation looks like.

On November 2, 2026, the Division of Corporation Finance answered in FAQ 1.5. The answers are staff views, not a rule, and have no legal force or effect.

FAQ 1.5's four examples map to functions you can read from deployed contracts. This post maps them and ends with an inventory for counsel.

*This article explains the technical and security side of the SEC Division of Corporation Finance's crypto asset FAQ 1.5. It is not legal advice; confirm how it applies to you with counsel.*

## The Four Powers, in the SEC's Words

The release defines a central party as a person, entity or group with operational, economic or voting control of a crypto system.

FAQ 1.5 ties oversight to the authority to control access to the crypto system at any level: protocol, validator or user. It then gives four examples.

For example, a central party oversees participation in a crypto system when it has unilateral authority to:

- Grant or limit access to the crypto system;
- Determine or change the voting processes for software upgrades, protocol changes, or distributions of the crypto system's native crypto asset;
- Control who can participate in the consensus mechanism to validate transactions; or
- Modify the crypto system's rules-based code, reverse transactions, or revoke access to the crypto system.


Three phrases do the work.

- *For example* makes the list illustrative, not complete.
- *Unilateral* asks whether one person, entity or group can act alone.
- *At any level* reaches a token blacklist as well as an upgrade key.

## Where Each Power Lives in Code

| FAQ 1.5 power | Functions and roles that grant it | Reference implementations | 
|---|---|---|
| Grant or limit access | Pause, blacklists, allowlists, identity registries, address freezes | OpenZeppelin `Pausable`; Circle pauser and blacklister; ERC-3643 agents | 
| Change voting processes | Governor settings and upgrade keys; timelock, mint and emission roles | OpenZeppelin `GovernorSettings`, `TimelockController`; Circle masterMinter | 
| Control who validates | Validator, signer and sequencer sets; proposer and challenger roles | OP Stack Proposer and Challenger; Canton Super Validator admission | 
| Modify code, reverse transactions, revoke access | Proxy admins, upgrades, forced transfer, admin burn, recovery, rescue | OpenZeppelin `ProxyAdmin`, `UUPSUpgradeable`; ERC-3643 `forcedTransfer`; Circle rescuer | 

**Access goes offchain.** A relayer, keeper or sequencer the protocol depends on can also refuse a user's transactions.

**Voting power sits one layer down.** In an OpenZeppelin Governor, settings change only through governance.

But a team multisig that can upgrade the governor, timelock or vote token can change the process.

A team-held `PROPOSER_ROLE` or `CANCELLER_ROLE` on the governance timelock can route around or veto the vote.

**Distributions count.** Check who sets emissions, reward rates, airdrop roots and minter allowances.

**Validator sets can be governed.** In the [Canton Coin](/blog/canton-coin-no-action-letter/) request letter, a new Super Validator needs approval from at least two-thirds of the Super Validator node operators.

**Meta-powers count too.** Role admins can hand any power to anyone, and Safe modules can act without the owners' signature threshold.

## The Two Carve-Outs

FAQ 1.5 ends with two cases in which a central party generally does not oversee participation:

1. **Automatic.** Every material aspect runs automatically under rules-based code, without anyone's discretion.
2. **Governed.** Any discretion is exercised solely through broad-based governance whose participants are not a central party.

The first fits an immutable design. It covers every material aspect, so one discretionary lever, such as a fee setter, must qualify under the second.

The second turns on *solely*: no team multisig with the same role, no outside proposer or canceller, no Safe module, no upgrade key over the governor.

There is no carve-out for emergency powers. A guardian that can pause alone fits the description of unilateral authority to limit access; whether a narrow pause is material is for counsel.

See [our post on security work after launch](/blog/essential-managerial-efforts-security-maintenance/) for narrow emergency designs, and [our GENIUS Act comparison](/blog/genius-freeze-mandate-vs-sec-central-party-test/) for freezes the law requires.

## Multisigs and Broad-Based Governance

Footnote 2 to FAQ 1.4 defines broad-based governance. Each part of it can be checked onchain.

| Footnote 2 test | What to check onchain | 
|---|---|
| Transparent | Public proposals and payloads; verified source; execution linked to the vote | 
| Rules-based | Governor, timelock and vote token change only through governance | 
| Wide and diverse | Voting power by delegate, including team, investor and foundation delegations | 

A team multisig is hard to fit within that definition. FAQ 1.4's group view covers participants who are not affiliated; signers who all work for one team are affiliated.

A timelock in front of a multisig adds notice, not independence. Users get time to exit, but the decision is still the multisig's.

Counsel will ask who the signers are, their affiliations, the threshold, and whether a module or role admin can act without them.

Footnote 4 adds that a foundation could itself be a central party over another crypto system. [Our foundation post](/blog/crypto-foundation-central-party-sec-faq/) covers it.

## Why It Matters: FAQs 2.4 and 2.5

Two staff views apply only once a functional system has no central party:

- **FAQ 2.4:** issuer statements likely would not create a new investment contract.
- **FAQ 2.5:** a buyback announcement would not be a promise to undertake essential managerial efforts.

The staff added the no central party condition to FAQ 2.5 on September 28, 2026.

So a live upgrade key or a team-held pause role is a fact counsel needs before a buyback announcement.

For how live protocols hold these powers, see [our admin keys census of 25 of the largest protocols](/blog/who-controls-defi-admin-keys-census/).

## An Inventory to Hand Your Counsel

Counsel owns the legal reading; engineering owns the facts. Build the record from deployed contracts, and stamp each item with a block number or date.

1. **Scope.** Every contract on every chain, with verified source, plus offchain dependencies.
2. **Access powers.** Every pause, blacklist, allowlist and freeze, its holder, and who can unpause.
3. **Voting-process powers.** Governor settings, timelock roles, upgrade keys over governance, emission setters.
4. **Consensus powers.** Who can add or remove validators, signers or sequencers, and by what rule.
5. **Code and reversal powers.** Proxy admins, forced transfer, admin burn, recovery and rescue.
6. **Meta-powers.** Role admins, owners that reassign roles, Safe modules and guards.
7. **Holders.** EOA, multisig, timelock or governor; flag every foundation, issuer or affiliate role. Follow nesting to the end.
8. **Bypasses.** Every power one person, entity or affiliated group can use without a vote.
9. **Governance record.** Where proposals, votes and execution are published; how concentrated delegation is.
10. **History and plan.** Role grants and upgrades since launch, and each planned hand-off with a date.

## Hidden Powers in Guardian's Audits

Meta-powers and bypasses, items 6 and 8 of the inventory, are where Guardian's audits find powers nobody listed.

- After an upgrade, a delegate kept in a deprecated storage slot could still cancel a trader's TWAP orders, and the trader had no way to revoke it ([Medium, Veranta review](/portfolio/veranta/v2-review-2026-10-26/#m-13), resolved).
- A module registry could approve modules but never revoke one, even after a module was found unsafe ([Medium, Perp City review](/portfolio/perp-city/protocol-review-2026-08-07/#remediation-m-04), acknowledged).
- A module whitelist was checked only when a proposal was created, so a removed module could still run at launch ([Medium, Trueo review](/portfolio/trueo/staking-updates-2026-04-23/#m-02), resolved).

## How Guardian Maps Admin Powers

An [OpSec audit](/opsec-audit/) builds the first half of this inventory: which contracts hold funds, which roles can move them, and the keys and multisigs that control those roles.

It then checks each permission to upgrade, pause, mint, change parameters or move funds, with its approval threshold and execution delay.

For issuers, Guardian's [regulatory and compliance work](/regulatory-compliance/) delivers a map of privileged roles as technical evidence.

Item 10 needs a dated record. After a hand-off, [Managed Security](/managed-security/) monitors every block for privileged calls, role and ownership changes and upgrades.

The legal reading stays with your counsel.

## Map your admin powers with Guardian

Guardian reads every privileged role, holder, threshold and timelock from your deployed contracts, so counsel works from a dated record instead of documentation.

## Frequently Asked Questions

### Does a multisig make a protocol centralized under FAQ 1.5?[#](#does-a-multisig-make-a-protocol-centralized-under-faq-1-5)

The FAQ does not mention multisigs. One that holds a listed power and can act without a governance vote resembles the unilateral authority it describes, particularly with affiliated signers. Counsel makes the call.

### Is an emergency pause a central party power?[#](#is-an-emergency-pause-a-central-party-power)

FAQ 1.5 has no emergency carve-out, so a pause held by a team or guardian multisig belongs in the inventory. Whether a narrow, time-limited pause is material is a legal judgment.

### Are the SEC crypto FAQs binding?[#](#are-the-sec-crypto-faqs-binding)

No. They are Division of Corporation Finance staff views, not a rule, regulation or statement of the Commission, with no legal force or effect.
