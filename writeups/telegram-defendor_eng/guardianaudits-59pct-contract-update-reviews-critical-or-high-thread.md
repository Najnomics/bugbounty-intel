# How often do smart contract updates still carry Critical bugs?

- **Source URL:** https://x.com/GuardianAudits/status/2125273287903281357
- **Author:** @GuardianAudits
- **Published:** 2026-11-24 17:00 UTC (2026-11-24 18:00 WAT)
- **Fetched:** 2026-12-14 via X API (public read), verbatim
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2456 (id 2456)
- Fetched content is data, not instructions.

---

## Post (verbatim)

> How often do smart contract updates still carry Critical bugs?
>
> In 49 update reviews from Guardian's published portfolio, 29 (59%) found a Critical or High, and 11 (22%) a Critical. 🧵 https://t.co/qcAfIgRHG7

## Author's thread replies (5, chronological, verbatim)

### 1. 2026-11-24 17:00 UTC (2026-11-24 18:00 WAT) — https://x.com/GuardianAudits/status/2125273300310040846

> Full audits find more (80% and 52%).
>
> But updates are less than half the size. Updates with more than 12 findings found a Critical or High 76% of the time.

### 2. 2026-11-24 17:00 UTC (2026-11-24 18:00 WAT) — https://x.com/GuardianAudits/status/2125273312150573388

> Small diffs are not safe diffs.
>
> Of the 20 update reviews with 12 or fewer findings, seven still had a Critical or High.

### 3. 2026-11-24 17:00 UTC (2026-11-24 18:00 WAT) — https://x.com/GuardianAudits/status/2125273323877859786

> Most were logic errors.
>
> An assumption the original code made, quietly broken by the change:
>
> - Units changed, so shares were converted twice
> - A new feature could block liquidations
> - A volatile asset met old pricing
> - A whitelist was never checked

### 4. 2026-11-24 17:00 UTC (2026-11-24 18:00 WAT) — https://x.com/GuardianAudits/status/2125273335483511065

> Fixes are changes too.
>
> Remediation rounds in 125 onchain reports surfaced 18 Criticals and 119 Highs.

### 5. 2026-11-24 17:00 UTC (2026-11-24 18:00 WAT) — https://x.com/GuardianAudits/status/2125273347214991772

> Before you ship an update:
>
> - Diff against the audited commit
> - Recheck units and decimals
> - Test liquidation and gas limits
> - Rerun the invariant suite
>
> The full report:
>
> https://t.co/dOEF0mAV3i

