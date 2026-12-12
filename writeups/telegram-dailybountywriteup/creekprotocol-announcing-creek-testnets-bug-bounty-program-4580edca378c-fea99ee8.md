# Announcing Creek Testnet’s Bug Bounty Program

- **Source URL:** https://medium.com/@creekprotocol/announcing-creek-testnets-bug-bounty-program-4580edca378c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251108104622/https://medium.com/@creekprotocol/announcing-creek-testnets-bug-bounty-program-4580edca378c
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11651 (id 11651)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Announcing Creek Testnet’s Bug Bounty Program

The Creek Testnet Bug Bounty Program incentivizes security researchers to identify vulnerabilities that may impact the protocol’s core financial operations and user protections.

## Impacts in Scope

Security vulnerabilities are classified into three severity categories, each with a corresponding reward amount:

## 🟥 CRITICAL — Staking & Redemption Operations

Endpoint: `https://beta.creek.finance/stake`

Reward: Up to 2,000 USDC

**Testing Objectives**:

- XAUm staking rate accuracy for GR&GY token distribution
- GR&GY token redemption rate accuracy for XAUm conversion
- Exchange rate manipulation vulnerability assessment
- Staking and unstaking edge case scenarios

## 🟧 HIGH Severity

### 1. Lending System

Endpoint: `https://beta.creek.finance/borrow` 

Reward: Up to 1,000 USDC

**Testing Objectives**:

- Deposit mechanism collateral handling security
- Borrowing function loan creation and limitation enforcement
- Repayment function debt calculation accuracy
- Collateral removal safety protocols and conditional requirements
- Collateral ratio enforcement mechanisms

### **2. Liquidation Infrastructure**

Endpoint: `https://beta.creek.finance/borrow`

Reward: Up to 1,000 USDC

**Testing Objectives**:

- Liquidation trigger condition accuracy
- Liquidation calculation precision for penalties and rewards
- Liquidation bot fairness and MEV/front-running resistance
- Partial liquidation logic validation
- Bad debt scenario handling protocols

## 🟨 MEDIUM Severity — Swap Functionality

Endpoint: `https://beta.creek.finance/swap`

Reward: 500 USDC

**Testing Objectives**:

- USDC to GUSD swap accuracy verification
- GUSD to USDC swap accuracy verification
- Price slippage calculation validation
- Swap rate manipulation resistance testing
- Edge case handling for minimal and maximum transaction amounts

### Excluded Components

- Faucet functionality

## Out of Scope Vulnerabilities

The following vulnerability types are **excluded** from bounty consideration: UI issues that do not affect security or financial operations, gas-optimization suggestions without security relevance, third-party wallet compatibility problems, social engineering attacks (phishing or deception), theoretical vulnerabilities without practical exploitability, performance or code efficiency enhancements, informational findings lacking specific actionable vulnerabilities, previously known issues, and environment-based problems (browser or network).

*Important: UI issues that directly affect security or funds (such as incorrect transaction values displayed, bypassing authentication, or unauthorized actions) remain in scope and may qualify for rewards.*

## Primary Focus Areas

The Creek Bug Bounty Program prioritizes vulnerabilities that threaten financial correctness and solvency across the protocol. Key areas include:

1\. **Exchange Rate & Price Manipulation**

- Abnormally favorable swap/staking rates
- Extracting excess GR/GY on staking
- Receiving surplus XAUm on redemption
- Oracle distortions resulting in incorrect asset pricing

2\. **Borrowing & Liquidation Logic**

- Collateral bypass and over-borrowing
- Removing collateral with outstanding debt
- Liquidation avoidance when thresholds are breached
- Interest-rate manipulation
- Flash-loan exploitation paths

3\. **Core Smart Contract Security**

- Reentrancy vulnerabilities in transactional flows
- Access-control bypass or unauthorized privilege escalation
- Integer overflow/underflow in financial calculations
- Race conditions impacting multi-user interactions

### Submission Requirements

For full technical scope and submission guidance, please refer: [https://docs.creek.finance/beta-the-gold-rush/bug-bounty](https://docs.creek.finance/beta-the-gold-rush/bug-bounty)

All bug reports must include a runnable Proof of Concept (PoC) on Sui Testnet, and must demonstrate a real, measurable impact on assets or financial logic that fall within the bounty scope in order to be eligible for rewards. Reporters are not required to provide a fix for the issue to qualify.

All reports must be submitted exclusively by email to: **dev@creek.finance**

To ensure responsible coordination, reports should be submitted **within 24 hours of discovery**, and must remain confidential until the vulnerability is fully resolved.
