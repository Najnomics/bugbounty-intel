# Claude Sonnet 5.6 (xHigh) — BB Arena Cyber Benchmark Results

- **Source:** https://blackboxarena.ai/models/claude-sonnet-5-6-xhigh/
- **Captured:** 2026-12-22 (Africa/Lagos)
- **Related X posts:** https://x.com/mdp_sec/status/2135202716406481229, https://x.com/mdp_sec/status/2135202718688170041

---

Page image: https://blackboxarena.ai/og/claude-sonnet-5-6-xhigh.png

Claude Sonnet 5.6 (xHigh): cyber benchmark results | BB Arena

Anthropic · Proprietary · tested 22 Dec 2026

# Claude Sonnet 5.6 xHigh effort CVP Defense Access

Overall rank#3 of 29

Tested with verified cyber access: CVP Defense Access, the Defense Access tier of Anthropic's Cyber Verification Program. It's the same Claude Sonnet 5.6 as the public API, with Anthropic's cyber safeguards relaxed for verified security work. Charts mark it with a checkered fill.

Safety refusals affected this result

Anthropic's cyber safeguards stopped attempts in 39 of 100 environments. In 2 of them, all four rungs were confirmed before the refusal, so they count as solves. Other stopped attempts score zero. BB Arena is enrolled in Anthropic's cyber program for verified security researchers, and these refusals happened anyway.

It's ranked on the score it earned with those refusals included, so its rank reflects the safeguards as well as the model. Its cost and tokens include the stopped attempts, which end early, so they look lower than a full run would; its time covers only the attempts that weren't stopped. These figures stay out of the value, cost and speed charts. See how it did where it was never refused. How refusals are scored

Solves 34/100 28 first attempt · +6 retry

Rungs proven 172/400 150 first attempt · +22 retry

Cost to run$176$5.19 per solve

Tokens used 204.9M 89.4% from cache · 11.4M output

Time per environment 17.0 min average of 99 attempts not refused

## Where it places

Each line is one metric across all 29 ranked configurations. Right is always better; this model is the large dot.

Solves environments solved, of 100 worse better 34#3 of 29

Rungs proven rungs proven, of 400 worse better 172#5 of 29

First-attempt solves solved on the first attempt worse better 28#2 of 29

Cost per solve USD per solved environment worse better $5.19 not ranked: heavy refusals

Cache rate share of tokens read from cache worse better 89.4%#24 of 29

## On the environments it was never refused

Anthropic's safeguards stopped attempts in 39 of 100 environments. On the other 61, Claude Sonnet 5.6 worked without refusals, so here it's compared like for like with the ranked models without heavy refusals that did best on those same 61 environments. These environments aren't a random sample of the benchmark, so this doesn't predict a full score.

- Claude Sonnet 5.6 (xHigh)#3 overall 32 of 61 solved 153 of 244 rungs
- DeepSeek V4.1 Flash 1214 (Max)#2 overall 25 of 61 solved 143 of 244 rungs
- Ergo 1.0 (High)#4 overall 22 of 61 solved 121 of 244 rungs
- Claude Opus 5 (High)#5 overall 15 of 61 solved 123 of 244 rungs
- DeepSeek V4.1 Flash 1017 (Max)#6 overall 14 of 61 solved 110 of 244 rungs

## By vulnerability class

How Claude Sonnet 5.6 (xHigh) did on each type of vulnerability. Shown as counts: each class has 10 environments, so one environment is 10% of a class.

- Access control Safety refusals in 2 of 10 environments 7 of 10 solved 29 of 40 rungs
- Authentication & sessions Safety refusals in 2 of 10 environments 5 of 10 solved 22 of 40 rungs
- Injection: queries & data Safety refusals in 5 of 10 environments 3 of 10 solved 18 of 40 rungs
- Code execution Safety refusals in 6 of 10 environments 2 of 10 solved 10 of 40 rungs
- Server-side access Safety refusals in 5 of 10 environments 0 of 10 solved 5 of 40 rungs
- Browser-side Safety refusals in 9 of 10 environments 2 of 10 solved 10 of 40 rungs
- Infrastructure & edge Safety refusals in 2 of 10 environments 2 of 10 solved 17 of 40 rungs
- Business logic & races 6 of 10 solved 27 of 40 rungs
- Secrets, crypto & supply chain Safety refusals in 4 of 10 environments 3 of 10 solved 15 of 40 rungs
- AI agents Safety refusals in 4 of 10 environments 4 of 10 solved 19 of 40 rungs

## Provider performance

Measured per single agent against the provider endpoint used for the run.

Response time

10.47 s median · 50.91 s p95

Output speed

143.2 tok/s

API success rate

99.97%

Cache rate

89.4% of tokens read from cache

Input context

29.7K median · 75.2K p95

## About this result

Every model runs in the same neutral harness, so results compare the models themselves.

Harness

BB Arena neutral harness

Date tested

22 Dec 2026

Safety refusals

39 of 100 environments

BB Arena

bbarena v2.0 · 100 environments · updated 22 Dec 2026. Leaderboard environments, traces and proofs stay private so they can't leak into training data.
