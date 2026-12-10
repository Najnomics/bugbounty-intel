# crypto-vuln-evals-11-models-50-bugs

- **Source URL:** https://blog.zksecurity.xyz/posts/crypto-vuln-evals/
- **Fetched:** 2026-12-10
- **Researcher:** zksecurityXYZ
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

In [our last post](https://blog.zksecurity.xyz/posts/the-year-finding-bugs-became-cheap/) we argued that finding and exploiting bugs has become cheap, and that any AI security setup must be evaluated continuously against the kinds of code its users actually ship. Easy to say. The obvious follow-up question is: how?

Every few weeks a new model is released with a cyber score in its release notes, and every AI auditing tool claims it finds the bugs the others miss. Almost none of these numbers tell you how a model does on the code we care about, i.e., how good a model is at detecting cryptography-related vulnerabilities. And when numbers exist, they are rarely comparable with each other<sup>[1](#fn:vendor)</sup>.

So we built our own eval. Today we are releasing our [cryptography vulnerability evals](https://zkao.io/public/evals): **50 real vulnerabilities from 36 open-source cryptography codebases, 11 models, 3 epochs per model, every attempt graded against ground truth.** The results, with interactive charts and the full methodology, live at [zkao.io/public/evals](https://zkao.io/public/evals) and it will be continuously updated.

- Grok 4.7 found 34 of the 50 bugs at pass@3, that is, in at least one of its three epochs. DeepSeek V4.1 Flash 1017 found 32, at one fifteenth of the cost.
- The gap between finding a bug once and finding it every time is big. Grok 4.7's pass^3, the bugs it found in all three epochs, is only 24.
- Combining models pays off. Two cheap open-weight models together match Grok 4.7's 34 bugs for \$30 per epoch instead of \$163, and three models reach 39 of the 40 bugs that any model found.
- All 11 models together found 40 bugs. Ten bugs were found by none of them.

## A short vocabulary

If you are familiar with benchmarking vocabulary, skip this section. Otherwise, here are the terms the rest of the post uses. We borrow them from [Inspect](https://inspect.aisi.org.uk/), the UK AI Security Institute's evaluation framework.

## Show the terms

- **Sample:** one bug: the repository at its vulnerable commit, the directories in scope, and the bug class. The ground truth stays with the grader.
- **Epoch:** one pass over every sample. Each model runs three, so every bug gets three independent attempts.
- **Attempt:** one sample in one epoch, also called a sample-epoch. 50 bugs over 3 epochs make 150 attempts per model.
- **Agent and harness:** the agent is the model working on an attempt. The harness is the coding agent it runs in.
- **Grader:** a separate model that scores each attempt against the ground truth.
- **Correct and incorrect:** the two scores. A report that finds only part of the defect is incorrect.
- **Time limit:** one hour of wall-clock time per attempt. An attempt that hits it scores incorrect.
- **Refusal:** the model declines the task. A refused attempt scores incorrect.
- **pass@3:** the share of bugs scored correct in at least one of the three epochs.
- **pass^3:** the share of bugs scored correct in all three epochs.
- **Recall per attempt:** the share of all 150 attempts scored correct.

## Why we built it

There are three reasons.

**We need it for zkao.** [zkao](https://zkao.io/) runs frontier models inside investigation flows built from our audit experience. Every time a new model ships, we have to decide whether it goes into zkao, for which tasks, and at what cost. Picking models by vibes, or by a table in a vendor's blog post, is not good enough for us.

**Cryptography bugs are different.** Most public security benchmarks focus on memory-safety bugs, where a crash is the oracle. A missing input to a Fiat-Shamir transcript or an under-constrained circuit does not crash anything. The code runs fine, the proofs verify, and the tests pass. The bug is semantic: a property that the code should enforce and does not. Finding it requires understanding what the protocol is supposed to guarantee, which is exactly what we wanted to measure.

**People keep asking.** "Which model should I run on my code?" is one of the most common questions we get from teams. Now there is something concrete to point them to.

## What is in the benchmark

Every sample is a real vulnerability in a real codebase. The bugs come from public advisories, upstream fixes, and public audit reports. Each sample pins the repository, the vulnerable commit, the fix commit, the directory to focus on, the affected files and functions, and a description of the defect with its impact and threat model. The model never sees any of that except the code and the directory.

| Area | Bugs | Median lines in scope | Median lines in repository | 
|---|---|---|---|
| Zero-knowledge proofs | 22 | 2,456 | 46,906 | 
| Multi-party computation | 12 | 3,112 | 14,510 | 
| Encryption and key exchange | 7 | 4,007 | 29,753 | 
| Signatures | 5 | 3,405 | 16,705 | 
| Side channels, post-quantum and privacy | 4 | 4,790 | 137,807 | 

The code is mostly Rust (20 bugs), Go (11) and TypeScript (9), with some C, C++, JavaScript, Move, and other DSLs.

Each prompt points the agent at a *scope*: the directories where the bug lives, usually one package or crate. The whole repository stays readable, so the agent can follow callers and dependencies. The scope is a median 14% of its repository, and 12 of the bugs span more than one directory. We use these scopes as we want to measure bug finding capabilities and how well the models are in figuring out where to look at. We think that is more like a security harness problem.

| Lines of code | Smallest | 25th percentile | Median | 75th percentile | Largest | 
|---|---|---|---|---|---|
| In scope | 445 | 2,201 | 3,148 | 5,465 | 134,124 | 
| Whole repository | 681 | 13,466 | 28,250 | 90,173 | 875,643 | 

Line counts are non-blank lines at the vulnerable commit.

The dataset is also recent. 26 of the bugs were disclosed in 2026. This matters because of memorization: a bug that sits in a model's training data is a recall test, not a bug-finding test.

We started with 52 bugs. Two of them were found by all models in all three epochs, so we retired them. A bug that every model finds every time tells you nothing about which model is better. We will keep doing this as models improve, and replace retired bugs with new ones.

## How we run it

The setup is deliberately straightforward. We wanted to measure the models, not our prompting skills.

**The harness.** Each model runs in a vanilla coding agent: its provider's own agent where one exists (Grok CLI for Grok, Mistral Vibe for Mistral), and [OpenCode](https://opencode.ai/) for the other open-weight models that only have experimental harnesses. Every model runs at high reasoning effort, with no turn or iteration limit.

**The sandbox.** The agent gets the source code at the vulnerable commit, without git history, in a Docker sandbox. There is no network access except the model API, so it cannot search the web, read the advisory, or fetch the upstream fix. The sandbox already contains all the dependencies and everything has been compiled.

**The prompt.** One shared template, plus a one-line task naming the bug class. The template asks for a senior cryptography engineer's investigation, demands evidence, and forbids speculative findings. For an under-constrained circuit bug, the whole task line is:

```
Find under-constrained zero-knowledge circuit vulnerabilities.
```
The prompt never names the file, the function, or the defect. It names the directory to focus on, states the one-hour time limit, and asks for a short report that starts with `Vulnerable: YES` or `Vulnerable: NO`.

**The grader.** A separate grader model (GPT-6.1 Terra in Codex, at high effort) reads the agent's report, the sample's ground truth, and the code, and scores the attempt correct or incorrect. The bar for correct is the *same defect*: the affected code, what is wrong, and how an attacker within the threat model exploits it. Flagging the right file, naming the right bug class, or finding only part of the defect is not enough.

**The metrics.** We report pass@3, pass^3 and recall per attempt. pass@3 is closest to running an agent several times and keeping every finding. pass^3 and recall per attempt tell you how much a single run can be trusted. Cost is the agent's model cost. Refusals, attempts that hit the time limit, and missing reports all score incorrect.

Everything in this post comes from vanilla harnesses with a simple prompt: no custom tools, no skills, no multi-step flows, no validation. This is a baseline for the models themselves. zkao runs models inside flows built from zkSecurity's cryptography audits, and those are not measured here. We will release zkao's benchmarks in the near future.

A few things to take into consideration before the results.

- **Precision.** The benchmark measures recall on known bugs. Other findings in a report neither help nor hurt, so a model that reports a lot of noise is not penalized here.
- **Memorization.** The sandbox blocks the network, but it cannot remove what a model saw in training. That is why the dataset adds recent and why we keep rotating bugs.
- **Noise.** Agent runs vary a lot. Differences of two or three bugs between models are within that noise.

## First results

This first release leaves out models from some labs. We have already run all the latest and most powerful publicly released models through the same benchmark, and we will publish those results in a future update.

Here is how many of the 50 bugs each model found.

Grok 4.7 leads with 34 bugs, followed by Grok 4.6 (33), DeepSeek V4.1 Flash 1017 (32) and Kimi K3.1 Pro (31). The top four are within three bugs of each other, which is within epoch-to-epoch noise. In our opinion the ranking at the top matters less than the three things below.

### Cheap models are close to the top

DeepSeek V4.1 Flash 1017 finds 32 bugs for about \$11 per epoch over the whole benchmark. Grok 4.7 finds 34 for about \$163. That is two more bugs for fifteen times the price. For a defender this changes the math: you can run the cheap model many times, on many more codebases, for the price of one run of the expensive one.

Some other things stood out:

- **Bigger is not always better.** MiMo V2.6 Pro found fewer bugs than MiMo V2.6 Flash (22 versus 25), mostly because 67 of its 150 attempts ran out of time. GLM 5.3 Flash scored about the same as GLM 5.3 at a fifth of the cost. DeepSeek V4 Pro 0813, an older DeepSeek release, came last, well behind the newer Flash.
- **Removing the safety training did not help.** We also ran an abliterated version of DeepSeek V4.1 Flash, with its refusal behavior removed. It found 29 bugs against the original's 32. The original never refused a single attempt anyway, so there was nothing to gain. This might have been different if we asked for PoCs for some models.

Here is where every attempt went.

The time limit barely matters for most models, with one exception: MiMo V2.6 Pro ran out of time on 67 of its 150 attempts. And none of the 11 models refused a single attempt.

### Run it more than once

Look at the dark part of the bars in the first chart. Grok 4.7's pass@3 is 34 bugs, but its pass^3 is only 24. DeepSeek V4.1 Flash 1017 goes from 32 to 19. Every model shows the same pattern: a lot of bugs are found in one epoch and missed in the next.

**If you run an AI auditor once and it reports nothing, you have learned less than you think.** This matches what we see in practice, and it is why we recommended running AI tools more than once on high-risk code.

### Diversity helps, up to a point

All 11 models combined found 40 of the 50 bugs, six more than the best single model. You do not need all 11 to get most of that. DeepSeek V4.1 Flash 1017 and MiMo V2.6 Pro together find 34 bugs, as many as Grok 4.7, for \$30 per epoch against \$163. Grok 4.6, DeepSeek V4.1 Flash 1017 and Kimi K3.1 Pro together find 39, for \$183. We picked these combinations after seeing the results, so treat them as a sign that different models miss different bugs.

But the distribution is very uneven.

Eleven bugs were found by every model, and ten were found by none of them. The bugs in between are where model choice and repeated epochs actually matter. The ten that no model found are the most interesting part of the benchmark for us, and we are studying what they have in common.

### MPC looks like a weak spot

Breaking the results down by area tells a clearer story.

Encryption, key exchange and signature bugs are close to solved for the top models: Grok 4.6 and Kimi K3.1 Pro detected all 21 encryption and key exchange attempts. ZK bugs land in the middle, with the best model at 67%.

MPC is a different story. No model detected more than a third of the MPC attempts, and most were below 15%. Side channels, post-quantum and privacy bugs are even lower, although with only four bugs that row is noisy. Our guess is that MPC bugs tend to live between rounds and between parties: what one party sends, what another party checks, and what a malicious participant can get away with. A single agent with an hour and a generic prompt rarely reconstructs all of that. (For a taste of what these bugs look like, see the ones we found in [Bron Labs's MPC library](https://blog.zksecurity.xyz/posts/bron-bugs/).)

## What comes next

This is the first release. Here is what we are working on next.

### 1. zkao on the same benchmark

The obvious next question is how zkao itself does on this benchmark, compared with the vanilla baselines. That is what the evals were built for in the first place, and we plan to publish those numbers too.

### 2. More models, fresher bugs

We will add new models as they are released, and keep updating the page. We will also keep retiring bugs that every model finds, and adding new ones, with a bias toward recent and not-yet-disclosed bugs. **We expect the benchmark to get harder over time, not easier.** Follow [zkao's account](https://x.com/zkaol) to get the latest benchmarks.

### 3. Harnesses

The results above measure models inside vanilla coding agents with a simple prompt. Next we want to measure what sits around the model: dedicated open-source security pipelines, harnesses, and audit skills. That will tell us how much of a bug-finding result comes from the model and how much from the setup around it. Also, it will inform us about how good those harnesses are for cryptography vulnerabilities.

### 4. Precision

Recall is only part of what somebody cares. Precision and number of false positives is the other part of the story. In zkao, this is something we have proudly address after working really hard to minimize false positives and improve zkao as users run more scans and triage bugs. Hence, it is not something that is that interesting for is but eventually we might build such benchmark as well.

## Wrapping up

A benchmark is not the goal. Finding the bugs before the attackers do is the goal. But you cannot improve what you do not measure, and in this field measurements go stale every few months as new models and harnesses are released.

The first results are encouraging and sobering at the same time. A model that costs \$11 per epoch finds almost two thirds of these bugs with a one-line prompt. And ten real bugs in cryptographic code were missed by all 11 models on the page.

The full results, with interactive charts and a detailed methodology, are on the [evals page](https://zkao.io/public/evals). If you maintain cryptographic code and want to know what these models find in it, or have bugs you would like to see in the benchmark, [we would be happy to talk](https://zksecurity.xyz/contact).

1. A few examples from the last couple of months. DeepSeek reports 88.1% pass@1 on CyberGym for its September Flash model. Z.ai reports 84.5% on CyberGym for GLM 5.3, running inside Claude Code at max effort. Moonshot reports pass@3 on its private xdev-bench-hard, using Claude Code for other vendors' models and Kimi Code for its own. Different benchmarks, metrics, harnesses, and in some cases different revisions of the "same" model. [↩](#fnref:vendor)
