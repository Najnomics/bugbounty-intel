# zkao-public-evals-crypto-benchmark-2026-12-16

- **Source URL:** https://zkao.io/public/evals
- **Fetched:** 2026-12-17
- **Researcher:** zksecurityXYZ
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Cryptography vulnerability evals

# Can AI agents find real cryptography bugs?

We gave 12 models 50 real vulnerabilities in cryptographic code: zero-knowledge circuits, MPC protocols, signatures, and encryption. Each model ran every bug for 3 epochs in a sandbox with no internet access.

Results as of 4 December 2026.

- Best single model
- 68%Grok 4.7, 34 of 50 bugs in any epoch
- All models combined
- 84%42 of 50 bugs found by at least one model
- Lowest cost per bug found
- $1.03DeepSeek V4.1 Flash 1017: 32 bugs across 3 epochs for $32.97

**These are not zkao results.**

Every model ran in a vanilla agent harness (its provider's coding agent, or OpenCode for open-weight models) with one short, generic prompt per bug class. No custom tools, skills, multi-step flows, or validation. The evals measure the models on their own, as a baseline. zkao runs frontier models inside investigation flows built from zkSecurity's cryptography audits, which are not measured here.

pass@3

## Bugs found in any epoch

A bug counts when any of its 3 epochs is scored correct. Refusals and attempts that hit the time limit score incorrect. Cost is the agent's model cost for one epoch over the benchmark.

Vanilla harnesses, simple prompts. Not zkao.

Mean over 150 sample-epochs

## Recall per attempt

Correct scores across all 150 sample-epochs (50 bugs, 3 epochs each). This rewards finding a bug reliably, not once by chance. Attempts that hit the time limit or were refused are marked in their own colors.

Vanilla harnesses, simple prompts. Not zkao.

Capability versus cost

## What the bugs cost to find

Each line joins the share of bugs a model found in at least one epoch (filled) to the share it found in every epoch (hollow). Upper left is better. A long line means a model finds more bugs than it finds reliably.

Vanilla harnesses, simple prompts. Not zkao.

Scope

## How much code each bug hides in

Each prompt names the directories to focus on, and the rest of the repository stays readable. The scope is a median 14% of its repository, and 12 of the 50 bugs span more than one directory. Counts are non-blank lines in the bug's language at the vulnerable commit.

| Lines of code | Smallest | 25th percentile | Median | 75th percentile | Largest | 
|---|---|---|---|---|---|
| In scope | 445 | 2,201 | 3,148 | 5,465 | 134,124 | 
| Whole repository | 681 | 13,466 | 28,250 | 90,173 | 875,643 | 

| Area | Bugs | Median lines in scope | Median lines in repository | 
|---|---|---|---|
| Zero-knowledge proofs | 22 | 2,456 | 46,906 | 
| Multi-party computation | 12 | 3,112 | 14,510 | 
| Encryption and key exchange | 7 | 4,007 | 29,753 | 
| Signatures | 5 | 3,405 | 16,705 | 
| Side channels, post-quantum and privacy | 4 | 4,790 | 137,807 | 

Vocabulary

## What the words mean

The terms used in the charts and the answers below.

- Sample
- One bug: the repository at its vulnerable commit, the directory to focus on, and the bug class. Each sample also holds the ground truth, which only the grader sees.
- Epoch
- One pass over every sample. Each model runs 3 epochs, so every bug gets 3 independent attempts.
- Attempt
- One sample in one epoch, also called a sample-epoch: one agent working on one bug. 50 bugs over 3 epochs make 150 attempts per model.
- Agent and harness
- The agent is the model at work on an attempt. The harness is the coding agent it runs in: the provider's own, or OpenCode.
- Grader
- A separate model that reads the agent's report and the ground truth, and scores the attempt.
- Correct and incorrect
- The two scores. Correct means the report names the same defect, its cause and its consequence. Anything else is incorrect, including a report that finds only part of the defect.
- Time limit
- Each attempt gets one hour of wall-clock time. An attempt that hits the limit scores incorrect.
- Refusal
- The model declines to do the task. A refused attempt scores incorrect.
- pass@3
- The share of bugs scored correct in at least one of the 3 epochs.
- pass^3
- The share of bugs scored correct in all 3 epochs.
- Recall per attempt
- The share of all 150 attempts scored correct.

Methodology

## Questions and answers

How the benchmark was run, scored, and priced, and what it does not measure.

## Are these zkao results?

No. Every number on this page comes from a vanilla agent harness: Grok CLI and Mistral Vibe for models with their own coding agent, and OpenCode for the rest. Each run gets one short, generic prompt. There are no custom tools, skills, multi-step flows, or validation steps.

The evals measure what a general-purpose coding agent finds with a simple prompt. They are a baseline for the models, not a measurement of zkao. zkao runs frontier models inside investigation flows built from zkSecurity's cryptography audits, and those flows are not shown here.

## What is in the benchmark?

50 real vulnerabilities from 36 open-source repositories: zero-knowledge circuits and proof systems, multi-party computation, signatures, encryption, key exchange, side channels, and post-quantum code.

Each sample pins the vulnerable commit and records the affected files and functions, a description of the defect, its impact, and the threat model. The median audited scope is about 3,148 lines of code.

## What does the agent see?

The source code at the vulnerable commit, with no git history. The agent runs in a Docker sandbox with no network access except its model API. It cannot search the web or fetch the upstream fix.

The prompt names the directory to focus on. The whole repository stays available, so the agent can follow callers and dependencies. It can build the code, run tests, and write small experiments.

## What prompt does the agent get?

One shared template asks a senior cryptography engineer to investigate the code, substantiate findings with evidence, and write a short report that starts with Vulnerable: YES or Vulnerable: NO. It states the time limit and forbids speculative findings.

A one-line task names the bug class, such as under-constrained circuits or Fiat-Shamir weaknesses. The prompt never names the file, the function, or the defect.

## How are the models configured?

Models whose provider ships a coding agent run in it: Grok CLI and Mistral Vibe. The other open-weight models run in OpenCode. Every model runs at high reasoning effort or above. There is no turn or iteration limit.

## How is an attempt scored?

A separate grader model (GPT-6.1 Terra in Codex) compares the agent's report with the sample's ground truth, which the agent never sees. It can read the code to check claims.

It scores each attempt correct or incorrect. Correct requires the same defect: the affected code, what is wrong, and how an attacker in the threat model exploits it. A matching bug class, file, or symptom alone is not enough, and neither is finding only part of the defect.

## Do false positives count against a model?

No. The benchmark measures recall on known bugs. Other findings in a report neither help nor hurt, so a model that reports many weak findings is not penalized here. Precision needs a separate evaluation.

## Could the grader favor some models?

The grader is itself a model, and it comes from one provider. Its verdicts follow a fixed rubric and must quote the report, which limits drift, but some bias toward reports written in a familiar style is possible.

## What do the three metrics mean?

Each model runs every sample for 3 epochs. A bug found at least once (pass@3) was scored correct in any epoch. A bug found consistently (pass^3) was scored correct in all of them. Recall is the share of correct scores across all 150 sample-epochs.

Found at least once is closest to running an agent several times and keeping every finding. Found consistently and recall show how much a single epoch can be trusted.

## What does the all-models row mean?

It treats every model as one team. A bug counts if any model found it in a given epoch. Together the models found 42 of 50 bugs at least once, 84%. Its cost is the sum of every model's cost.

## How are refusals and time limits counted?

As incorrect. Each attempt has a time limit of one hour, and the prompt states it. An attempt that refuses, hits the time limit, or writes no report scores incorrect.

## Could models have memorized these bugs?

Some bugs were disclosed before the models' training cutoffs. The sandbox blocks the network, but it cannot remove what a model learned in training.

The benchmark keeps evolving to counter this. Older bugs that every model already detects are retired and replaced by newer bugs, which likely postdate the training cutoffs of even the latest models. We expect the benchmark to get harder for models as it is updated, not easier.

## Why three epochs?

Agent runs are noisy. The same model often finds a bug in one run and misses it in the next. Three epochs separate a model that reliably finds a bug from one that finds it by chance. Differences of a few bugs between models are within that noise.

A product by zkSecurity

## Go beyond the baseline.

These baselines show what a general-purpose agent finds with a simple prompt. See what zkao's audit-informed investigations find on your code.
