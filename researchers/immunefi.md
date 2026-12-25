# @immunefi

Compiled 24 Nov 2026 (WAT). Platform account (program launches, payouts, competitions). Verbatim posts under [`posts/immunefi/`](../posts/immunefi/).

## 2026-11-23 — AI vs hidden source; Studio Signals $50k; Base Everest; Metric first payout
- Essay: AI makes closed source irrelevant; 2,849 contracts scanned by AI agents → only small-token bugs (<$4k); web2 lacks source reviewers ([post](../posts/immunefi/2026-11-23-2124843406321172973.md)).
- @Horvix_ $50,000 via Studio Signals, "3 criticals back to back" ([post](../posts/immunefi/2026-11-23-2124865060258672914.md)); Metric $500k program paid first medium in 10 days ([post](../posts/immunefi/2026-11-23-2124889208003465392.md)).
- Base Everest audit competition $250k, Nov 19–Dec 1, runnable devnet PoC required ([post](../posts/immunefi/2026-11-23-2124934011487412327.md)).

## 2026-11-25 — Kava Lend / HARD Lend (53.9M KAVA) and All Star $10,000 High
- [Kava Lend post](../posts/immunefi/2026-11-24-2125208065817653313.md): deprecated BUSD market in HARD Lend, accounting flaw inflating BUSD collateral, repeated borrow-and-liquidate loops; ~49.2M KAVA bridged to BNB Chain via Axelar. Harness spec: [`harness/bug-classes/2026-11-25-limit-exhaustion-failopen-widget-postmessage-deprecated-market.md`](../harness/bug-classes/2026-11-25-limit-exhaustion-failopen-widget-postmessage-deprecated-market.md).
- [All Star $10,000 High payout](../posts/immunefi/2026-11-24-2125168556119835076.md) (@PerseveranceSu5; website/application; details undisclosed).

## 2026-11-26 run additions

### 2026-11-25 posts
- [$12,500 blockchain-level bug for @gzeon](../posts/immunefi/2026-11-25-2125530943352193378.md) (bounty-only evidence; bug undisclosed; 330 high-sev blockchain reports paid in 2026 across 150 researchers).
- [Credits for valid duplicates/private known issues](../posts/immunefi/2026-11-25-2125574231727730708.md) (launched Nov 2; ~900 researchers earned credits; first-timer got $10,000).
- [FBI AI-hacking-tool warning](../posts/immunefi/2026-11-25-2125616255533306197.md): SQLi, SSRF, missing API auth, hard-coded admin passwords in JS; weakest targets = partner portals, mobile backends, legacy, third-party.
- [Base Everest $125K unlocked](../posts/immunefi/2026-11-25-2125658301077880929.md): 20 unique findings (2H/9M/8L/1 insight), 0 Critical, 135K+ lines Rust+Solidity, <6 days left. [Plether audit comp results](../posts/immunefi/2026-11-25-2125639417796948184.md) due 2026-11-26.

## 2026-11-27 run additions

### Plether audit competition results + Studio Signals $25k
- Plether: 310 SRs, 1,391 reports, 63 unique bugs, 18 Criticals — [`posts/immunefi/2026-11-26-2125942235607011816.md`](../posts/immunefi/2026-11-26-2125942235607011816.md); accuracy leader @taichiaudit 3/5 chief (60%) — [`posts/immunefi/2026-11-26-2126002554115072500.md`](../posts/immunefi/2026-11-26-2126002554115072500.md).
- Studio Signals: @Ziusz $25,000 one report (program undisclosed) — [`posts/immunefi/2026-11-26-2125892386970915281.md`](../posts/immunefi/2026-11-26-2125892386970915281.md).

## 2026-12-10 run additions

### K3 Capital sBOLD leftover-approval drain ($3.43M)
- Thread: [`posts/immunefi/2026-11-30-2127440777097970109.md`](../posts/immunefi/2026-11-30-2127440777097970109.md)

### Plether missing time-limit (audit-comp MVF, Critical, pre-mainnet) — @xdeltabear
- Thread: [`posts/immunefi/2026-11-27-2126291458290594250.md`](../posts/immunefi/2026-11-27-2126291458290594250.md)



### @lj1nu $69k critical (2026-12-09)
- [`posts/immunefi/2026-12-09-2130615459070595116.md`](../posts/immunefi/2026-12-09-2130615459070595116.md)

## 2026-12-11 run additions
- Yearn adds yearn.fi homepage + vault list/pages to scope; frontend bug changing the shown tx = Critical ([post](../posts/immunefi/2026-12-10-2131029675782885602.md); [info](../writeups/immunefi/yearn-bug-bounty-information-2026-12-10.md), [scope](../writeups/immunefi/yearn-bug-bounty-scope-2026-12-10.md)).
- Roundtables Ep.01 clip (aszepieniec: AI crypto attacks mostly "on paper") ([post](../posts/immunefi/2026-12-10-2131060905442234785.md)).

## 2026-12-12 run additions

- $175,000 critical blockchain-code bug paid to @skydev0h (details undisclosed; #2 on 90-day board) — [`post`](../posts/immunefi/2026-12-11-2131329147532353828.md). Stats: $14.1M for 460 criticals in 2026, $4.5M blockchain.
- Intmax V3 competition: 21 unique criticals in 5 days, 639 reports — [`post`](../posts/immunefi/2026-12-11-2131432378530934920.md).
- Plether case study (2-week comp after AI reviews found no criticals) — [`post`](../posts/immunefi/2026-12-11-2131470744869879991.md), [`writeups/immunefi/plether-case-study.md`](../writeups/immunefi/plether-case-study.md).
- $7.3B of $8.84B 2026 losses from compromised keys/infra — [`post`](../posts/immunefi/2026-12-11-2131410735603601870.md), [`article`](../writeups/immunefi/cointelegraph-crypto-hacks-keys-infra-2026-12-11.md).

## 2026-12-17 run additions

- **Bounty evidence:** critical smart-contract direct-theft bug, "owen" paid **$50,000** ([post](../posts/immunefi/2026-12-16-2133184375680573553.md)). intmax v3 audit competition: $21k, closes 2026-12-20 23:00 UTC, runnable PoC required, 880 reports so far ([post](../posts/immunefi/2026-12-16-2133229668497293711.md)). Roundtable clip on Neptune Cash crypto backup plans ([post](../posts/immunefi/2026-12-16-2133151431465324550.md)).


## 2026-12-19 run additions

- Avalanche bug bounty reopened (up to $30k, 28 assets incl. ICM contracts): [post](../posts/immunefi/2026-12-18-2133918546128437538.md). Parallel program (max $250K, 69 reports this year): [post](../posts/immunefi/2026-12-18-2133941405353701733.md).

## 2026-12-23 run additions

- **$49,988 Critical web app bounty (undisclosed target, researcher `nishimura`):** Attacker could alter transactions sent from users' connected wallets ([post](../posts/immunefi/2026-12-22-2135404754495021273.md)). Also highlighted 0x Project's live scope ($64.2B routed YTD, 1,456 commits) ([post](../posts/immunefi/2026-12-22-2135359205687296051.md)).


## 2026-12-25 run additions

- **$49,988 critical blockchain mint/burn (MajorExcitement):** 11th critical on Immunefi since 2023 (18 bugs / 7 programs; 9th all-time). [post](../posts/immunefi/2026-12-24-2136130292725559598.md).
- **Paxos Labs program (up to $500K):** 15 PAXGy and Amplify Transit contracts; 24 researchers / 31 reports by Dec 10. [post](../posts/immunefi/2026-12-24-2136083728414003316.md) · [program page](../writeups/immunefi/2026-12-24-paxos-labs-immunefi-program.md).
