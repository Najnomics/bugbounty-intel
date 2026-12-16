# zkao-io-pq-readiness-scans-2026-12-16

- **Source URL:** https://zkao.io/
- **Fetched:** 2026-12-16
- **Researcher:** zksecurityXYZ
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

### [Pull request checks](/audits)

Ask for a Flash scan in a PR comment while the change is still fresh.

to your team.

zkao audits security-critical software, from the cryptography that protects a message to the code that authorizes a payment. It reviews pull requests and keeps investigating between releases.

Sign in to request access. We review each team before enabling scans.

Today

ONE AUDIT, REPLAYED
## Watch one audit, start to finish.

Drag the timeline. It has no clock, because zkao does not guess how long a scan will take.


#1482Completed2 open questionsCancel

1. Overview
2. Setup
3. Finding bugs
4. Triage

Triage reviewed 7 findings

**3,120** / 5,000 credits

Files read by the end of the scan

readawaiting triageconfirmedinconclusive

Findings3 confirmed

ZK-7hq2m4xdCRITICALReproduced

Payment signature does not bind the recipient

payments/authorize.ts:5
ZK-p9c4t1vaHIGHVerified in code

Signed payment can be replayed on another chain

payments/encode.ts:18
ZK-k3w8e6bnHIGHReproduced

Nonce is consumed after the transfer

ledger/nonce.ts:41
Malleable signatures accepted

Inconclusive
Illustrative replay of a fictional project. Counts are examples.

zkao found a flaw in Cloudflare’s open-source CIRCL cryptography library. A key could decrypt a message even when it failed the sender’s access policy.[Read the Cloudflare CIRCL research](https://blog.zksecurity.xyz/posts/circl-bugs/)

Powered by frontier AI.

Access to frontier models, evaluated by zkSecurity. Model selection varies by scan. [About our models](/faq#models)

zkao / audits

every stage.

Check a pull request, audit a release, or give zkao a budget to keep working between the two.

Run a Max scan before you ship. Audit the whole repository or focus on critical code.

Set a monthly budget. zkao picks up where its last investigation left off.

See how the code fits together and choose which areas deserve a closer look.

See the affected code, why the bug matters, and what to change.

Send in a bounty report or an old audit. See which claims still hold in today’s code.

A standing red team

You cannot afford not to do the same. zkao is the red team that never stops: it keeps attacking your codebase so you find the bug first. That is a different job from your developers, your blue team, and the internal security harness that checks your own assumptions.

Security reports

Bounty submissions, emails, GitHub private reports, old audit PDFs. zkao splits each one into claims and checks them against your code as it stands today. You see which are real, which you already knew, and which a fix already closed, with a proof of concept where one can be written. Then warn your users in waves: the people who need it first hear first, and the public hears last.

Built from real audit work

you can investigate.

Agents map the code, investigate it from independent angles, and check candidate findings before you see them. Confirmation can come from a running proof of concept or analysis of the code.

01
### Connect a repository

zkao maps it for free: what the project is, the areas an audit would work through, and the threat-model questions the code cannot settle on its own.


02
### Pick the job

A Flash scan while you build, a Max scan before you ship, or an ongoing security plan. Scope it to the part of the codebase that matters.


03
### Agents audit the code

Independent techniques attack it from different angles: tracing untrusted inputs, diffing code against its specs, building machine-checked models, and more.


04
### Review the findings

Findings are deduplicated and reviewed. Confirmed issues include evidence and recommended fixes. Reviewed issues that remain unresolved are marked Inconclusive for your team to assess.


THE RESEARCH WORKBENCH02 / CRAFTING

Drag the table to explore · Select a research tool

Auditors behind the agents

Our experts keep finding bugs in private audits that no model finds on its own. Each one, and the reasoning that uncovered it, becomes a technique zkao applies to your code. That knowledge exists nowhere public, and it flows into zkao continuously.

Built for your code

implementations.

From cryptographic libraries to the software built around them. Explore the languages, frameworks, and protocol families zkao audits.

Fits your workflow

your coding agent.

- Change scans from a pull request comment or from CI with the zkao GitHub Action, and the CLI and API for everything else.
- Hand one finding or a whole scan to your coding agent. It verifies each one and reports back.
- The zkao assistant briefs you on every page, answers questions about your scans, and replies when you tag @zkao on a finding.
- Organizations group your projects under one team, one set of roles, and one credit balance.
- Bug reports from researchers, audits, and other tools land in one inbox, where zkao checks each claim against your code.

A product by zkSecurity

Request access for your team. Once approved, connect a repository, review its free map, and choose where to start.

Pull request comment/zkao scan flash
