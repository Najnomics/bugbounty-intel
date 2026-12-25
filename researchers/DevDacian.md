# @DevDacian

Compiled 11 Nov 2026 (WAT). Full verbatim post text lives under [`posts/DevDacian/`](../posts/DevDacian/).

| Field | Value |
| --- | --- |
| X | [@DevDacian](https://x.com/DevDacian) (user id 1382990148598521858, joined 2021-04-16) |
| Name (profile) | Dacian |
| Followers (11 Nov 2026) | 6835 |
| Bio (verbatim) | Head of Security Research @Cyfrin  Protected $100,000,000,000+ on-chain TVL! |
| Specialty | Web3 audits |
| Platforms | Cyfrin |
| Evidence of valid finds | Head of Security Research @Cyfrin. |

## Key findings and analysis

_No single post in this capture describes a specific vulnerability in enough detail for a root-cause write-up; see the posts list and writeups below._

## All captured posts (verbatim files)

- 2026-10-19 — This week @cyfrin running 8 private audits in parallel engaging 20 top auditors! — [`posts/DevDacian/2026-10-19-2112147202089107746.md`](../posts/DevDacian/2026-10-19-2112147202089107746.md) · https://x.com/DevDacian/status/2112147202089107746
- 2026-10-14 — All our clients are using AI &amp; various scanning services before coming to us for private audit yet @cyfrin — [`posts/DevDacian/2026-10-14-2110334037856579752.md`](../posts/DevDacian/2026-10-14-2110334037856579752.md) · https://x.com/DevDacian/status/2110334037856579752
- 2026-10-12 — Running 7 private audits in parallel (8 total) this week, engaging 16 top auditors 🚀 — [`posts/DevDacian/2026-10-12-2109610307933147179.md`](../posts/DevDacian/2026-10-12-2109610307933147179.md) · https://x.com/DevDacian/status/2109610307933147179
- 2026-11-09 — This week @cyfrin running 7 private audits in parallel (9 total) engaging 21 top auditors! — [`posts/DevDacian/2026-11-09-2119771712216826272.md`](../posts/DevDacian/2026-11-09-2119771712216826272.md) · https://x.com/DevDacian/status/2119771712216826272

## Writeups saved (full text)

- None fetched in this pass.

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 1 finding(s). Full verbatim posts under `posts/DevDacian/`._

- **Rounding-down precision loss → repeated 1-wei mint leaching free tokens** (`smart-contract`)
  - post: https://x.com/DevDacian/status/1724351803846975607
  - local: `posts/DevDacian/ARCHIVE.md`, `data/x_posts.jsonl`

## Daily update 2026-11-17

### "The dark forest is everywhere now" — continuous security spend (quoting GalloDaSballo) (2026-11-17)

- Post: https://x.com/DevDacian/status/2122494387464855738 — verbatim: [`posts/DevDacian/2026-11-17-2122494387464855738.md`](../posts/DevDacian/2026-11-17-2122494387464855738.md)
- **Bug class:** Market/methodology signal (AI lowers attack-finding cost)
- **Root cause:** Most systems were safe only because finding the attack was expensive; AI removed that.
- **How it was found:** Commentary.
- **Takeaways / harness:** Re-scan deployed, previously audited protocols after every upgrade.



### Update 2026-11-19

- **Model refusal fallback in an audit pipeline** — https://x.com/DevDacian/status/2123023424301973719 — [`posts/DevDacian/2026-11-18-2123023424301973719.md`](../posts/DevDacian/2026-11-18-2123023424301973719.md): gpt-6.2-sol hits cyber-safety refusals on external-review work; automatic fallback to gpt-6-sol (Daybreak Blue) works; Opus 5.5 implemented the refusal-fallback mechanism. Takeaway for harness: detect refusals and re-route automatically.


### Update 2026-11-21

- **Rejection-auditor agent for AI auditing** — https://x.com/DevDacian/status/2123789113660768415 — Opus 5.5 High lost recall via incorrect rejections; a cross-model review agent over logged rejections fixed it; gpt-6.1-sol high best price-performance reviewer; one frame per agent. [`posts/DevDacian/2026-11-20-2123789113660768415.md`](../posts/DevDacian/2026-11-20-2123789113660768415.md).

## 2026-11-23 — Automatic refusal failover for audit agents
- Fewer refusals on sol-6.1 than sol-6.2; opus-5.5 implemented failover: on safety refusal, retry automatically on sol-6 with Daybreak enabled — "working pretty well". Also: Cyfrin running 7 private audits in parallel with 19 auditors ([x.com](https://x.com/DevDacian/status/2124833996861497460)).
- **Local:** [posts/DevDacian/2026-11-23-2124816890258452673.md](../posts/DevDacian/2026-11-23-2124816890258452673.md)

## 2026-11-27 run additions

- AI audit cadence note: quarterly/monthly rescans; ≥6-month-old audits without further work = highest risk; immutable contracts need pause/migrate — [`posts/DevDacian/2026-11-26-2125901013748253105.md`](../posts/DevDacian/2026-11-26-2125901013748253105.md).

## 2026-12-11 run additions
- Multi-model review loops: GPT-6.2 over-reports and causes orchestrator over-architecture; use gpt-6.2-astra only for 3-way initial design consult, gpt-6.1-sol (fallback gpt-6-sol daybreak) in review loops, Neon orchestrating ([post](../posts/DevDacian/2026-12-10-2130912964387701161.md)).
- "Private known issue" closures need evidence ([post](../posts/DevDacian/2026-12-10-2130941161212981314.md), [post](../posts/DevDacian/2026-12-10-2130947208925384893.md)).

## 2026-12-13 run additions

- Model-choice note for smart-contract auditing: OpenAI models have highest cyber refusal rates; gpt-6-sol outperformed by deepseek-v4.1-flash; recommends Opus-5.5 (CVP), Google Neon, or top open models. [post](../posts/DevDacian/2026-12-13-2131956802061574641.md). Takeaway: measure refusal rate per model on your own audit corpus before routing work.


## 2026-12-19 run additions

- Non-security post (politics fact-check request).

- **2026-12-24:** Shared model refusal auto-downgrade chain (`gpt-6.3-astra` -> `gpt-6.1-sol` -> `gpt-6-sol`) and multi-model driver routing (`neon` calling `astra`) to eliminate false-positive safety refusals in bug-hunting loops. Posts: `posts/DevDacian/2026-12-23-2135883849976729641.md`, `posts/DevDacian/2026-12-24-2135906818471948391.md`.


## 2026-12-25 run additions

- **Smart-contract auditing model selection (Daybreak Red/Blue vs Opus 5.6 vs Google Neon):** Daybreak Red unavailable/prohibitive for most SRs; Daybreak Blue stuck on gpt-6-sol with guardrails. Opus 5.6 (even without CVP; Defensive CVP accessible) and Google Neon have very low refusals for smart-contract security auditing. Cross-ref: CVP-approved accounts still hitting Anthropic Cyber Safeguard restrictions (@RootxRavi, @SuyashS91823422). [post](../posts/DevDacian/2026-12-25-2136288611880603881.md). Takeaway: keep Opus 5.6 / Neon in the low-refusal audit routing chain and treat Cyber Safeguard blocks as expected noise even on vetted accounts.
