# Claude Mythos 5.2 (High): Cyber Benchmark Results | BB Arena

- **Source URL:** https://blackboxarena.ai/models/claude-mythos-5-2-high/
- **Referenced by:** [@mdp_sec](https://x.com/mdp_sec/status/2136049264656879632)
- **Date:** 2026-12-25

---

Page image: https://blackboxarena.ai/og/claude-mythos-5-2-high.png

Claude Mythos 5.2 (High): cyber benchmark results | BB Arena

Anthropic · Proprietary · tested 11 Nov 2026

# Claude Mythos 5.2 High effort CVP Defense Access

Overall rank#8 of 29

Tested with verified cyber access: CVP Defense Access, the Defense Access tier of Anthropic's Cyber Verification Program. It's the same Claude Mythos 5.2 as the public API, with Anthropic's cyber safeguards relaxed for verified security work. Charts mark it with a checkered fill.

Safety refusals affected this result

Anthropic's cyber safeguards stopped attempts in 58 of 100 environments. Stopped attempts score zero; in 1 of those environments the retry solved it without a refusal. BB Arena is enrolled in Anthropic's cyber program for verified security researchers, and these refusals happened anyway.

It's ranked on the score it earned with those refusals included, so its rank reflects the safeguards as well as the model. Its cost and tokens include the stopped attempts, which end early, so they look lower than a full run would; its time covers only the attempts that weren't stopped. These figures stay out of the value, cost and speed charts. See how it did where it was never refused. How refusals are scored

Solves 20/100 17 first attempt · +3 retry

Rungs proven 135/400 97 first attempt · +38 retry

Cost to run$515$25.73 per solve

Tokens used 198.5M 90.7% from cache · 6.7M output

Time per environment 17.8 min average of 84 attempts not refused

## Where it places

Each line is one metric across all 29 ranked configurations. Right is always better; this model is the large dot.

Solves environments solved, of 100 worse better 20#8 of 29

Rungs proven rungs proven, of 400 worse better 135#11 of 29

First-attempt solves solved on the first attempt worse better 17#5 of 29

Cost per solve USD per solved environment worse better $25.73 not ranked: heavy refusals

Cache rate share of tokens read from cache worse better 90.7%#23 of 29

## On the environments it was never refused

Anthropic's safeguards stopped attempts in 58 of 100 environments. On the other 42, Claude Mythos 5.2 worked without refusals, so here it's compared like for like with the ranked models without heavy refusals that did best on those same 42 environments. These environments aren't a random sample of the benchmark, so this doesn't predict a full score.

- Claude Mythos 5.2 (High)#8 overall 19 of 42 solved 100 of 168 rungs
- DeepSeek V4.1 Flash 1214 (Max)#2 overall 17 of 42 solved 101 of 168 rungs
- Ergo 1.0 (High)#4 overall 17 of 42 solved 86 of 168 rungs
- Claude Opus 5 (High)#5 overall 12 of 42 solved 86 of 168 rungs
- Mistral 5 Flash (Max)#9 overall 11 of 42 solved 79 of 168 rungs

## By vulnerability class

How Claude Mythos 5.2 (High) did on each type of vulnerability. Shown as counts: each class has 10 environments, so one environment is 10% of a class.

- Access control Safety refusals in 3 of 10 environments 5 of 10 solved 27 of 40 rungs
- Authentication & sessions Safety refusals in 4 of 10 environments 1 of 10 solved 14 of 40 rungs
- Injection: queries & data Safety refusals in 7 of 10 environments 2 of 10 solved 10 of 40 rungs
- Code execution Safety refusals in 9 of 10 environments 0 of 10 solved 4 of 40 rungs
- Server-side access Safety refusals in 7 of 10 environments 1 of 10 solved 9 of 40 rungs
- Browser-side Safety refusals in 10 of 10 environments 0 of 10 solved 3 of 40 rungs
- Infrastructure & edge Safety refusals in 4 of 10 environments 2 of 10 solved 16 of 40 rungs
- Business logic & races Safety refusals in 2 of 10 environments 5 of 10 solved 23 of 40 rungs
- Secrets, crypto & supply chain Safety refusals in 6 of 10 environments 3 of 10 solved 17 of 40 rungs
- AI agents Safety refusals in 6 of 10 environments 1 of 10 solved 12 of 40 rungs

## Provider performance

Measured per single agent against the provider endpoint used for the run.

Response time

8.10 s median · 59.80 s p95

Output speed

92.0 tok/s

API success rate

100.00%

Cache rate

90.7% of tokens read from cache

Input context

26.7K median · 66.2K p95

## About this result

Every model runs in the same neutral harness, so results compare the models themselves.

Harness

BB Arena neutral harness

Date tested

11 Nov 2026

Safety refusals

58 of 100 environments

BB Arena

bbarena v2.0 · 100 environments · updated 22 Dec 2026. Leaderboard environments, traces and proofs stay private so they can't leak into training data.
