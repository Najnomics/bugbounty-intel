# plether-case-study

- **Source URL:** https://immunefi.com/case-studies/plether
- **Fetched:** 2026-12-12
- **Researcher:** immunefi
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

18 Critical bugs in 2 weeks, none in any earlier report

63 unique bugs from 310 researchers

84% of reports resolved by triage without involving the Plether team

Case study01/ 05

## At a glance

- **Client:** Plether, a perpetual market on a US dollar index, live on Arbitrum One mainnet since 10 December 2026.
- **Challenge:** about 21,400 lines of perps code in scope. The package had grown 2.5 times since its last human review, and two AI audits of the near-final code reported no Critical bugs.
- **What changed:** a two-week Immunefi audit competition, 2 to 16 November 2026, with an $80,000 pool and a working proof of concept required for every bug report.
- **Result:** 18 Critical and 10 High bugs, none of them in any earlier report.

Plether worked with Immunefi from the first report to mainnet. An audit competition found the bugs, and a private audit with researchers from that competition reviewed every fix before launch.

Case study02/ 05

## The client

Plether is building a perpetual futures market on a US dollar index, which tracks the dollar against a basket of other currencies. Traders post USDG as margin, and prices come from Pyth. A shared liquidity pool takes the other side of every trade, where liquidity providers choose a senior tranche for steadier yield, or a junior tranche that takes the first losses for higher returns. The protocol went live on Arbitrum One mainnet on 10 December 2026.

Case study03/ 05

## The challenge

Plether started its security work early, with two human audits of its spot contracts in January and March, a human pre-audit of the perps code from 14 April to 4 May, and two AI reviews of the perps code in October.

The perps code kept expanding after the pre-audit in April, and what started as 9,900 nSLOC (normalized Source Lines of Code) had grown to about 25,200 by October. The pre-audit report itself warned that the codebase "can not be considered production ready after a pre audit".

The team decided to use AI audits. Two ran on the near-final code: one reported a single High, which the team later reclassified, along with Medium and Low issues, and the other reported one Medium. The Plether team fixed or acknowledged every finding, and by the freeze no known issue was open, yet about 60% of the code had been written after the last human review.

Case study04/ 05

## What changed

First, an audit competition from 2 to 16 November 2026, with an $80,000 pool and their codebase placed in front of hundreds of researchers. Then a private audit of the fixes by two of the competition's top researchers, from 30 November to 6 December.

Three rules shaped what researchers sent:

- **Proof, not theory.** Every bug report needed a runnable proof of concept showing the impact it claimed.
- **Public known issues don't count.** Issues already public in the earlier reports and in Plether's security notes were known issues, with no reward.
- **A fee per report.** Researchers paid $20 per report in Immunefi credits, returned for valid reports and their duplicates.

For the duration of the competition, 310 researchers sent 1,391 reports. Immunefi's triage team reviewed every report first and resolved 84% of them without involving the Plether team, closing reports that were out of scope, already known or did not prove their impact, and confirmed duplicates of previously informed bugs. Triage escalations were 93% accurate: the Plether team confirmed 212 of the 228 reports it sent them.

Case study05/ 05

## The result

After all reports had been sent, triaged and reviewed, there were 63 unique bugs left: 18 Critical, 10 High, 11 Medium and 24 Low. Additionally, researchers also sent 45 unique Insights, which are recommendations on security practice, code and documentation. None of these had appeared in earlier reviews.

- **Critical bugs kept coming until the end.** Eight came in the first four days, one in the next five and nine in the last six, one of them on the final morning.
- **The earlier findings came back, and were excluded.** 46 reports repeated issues from the earlier reviews and were closed as known issues.
- **The Plether team saw a small share.** 16% of reports reached the team, and it confirmed 93% of them.

Plether fixed every bug from the competition, and two Immunefi auditors, deltabear and McLovin, reviewed every fix before launch. Plether fixed the Critical and Medium findings from that review by 9 December 2026, and acknowledged the Low.

You can also see the [Plether competition page](/audit-competition/plether/information/).

End of filePletherCase study

## Changed your code after its last audit, or relying on an AI review?

Talk to Immunefi about an audit competition before mainnet.
