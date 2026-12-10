# blackboxarena-deepseek-flash-max

- **Source URL:** https://blackboxarena.ai/models/deepseek-flash-max/
- **Fetched:** 2026-12-10
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

[← Leaderboard](/#leaderboard)

DeepSeek · Open weights · tested 13 Nov 2026 · checkpoint 1017

# DeepSeek V4.1 Flash Max effort

Overall rank#3 of 22

Solves21/10017 first attempt · +4 retry

Rungs proven168/400138 first attempt · +30 retry

Cost to run$33.42$1.59 per solve

Tokens used4.66B98.9% from cache · 27.0M output

Time per lab24.7 minaverage of 183 attempts

## Where it places

Each line is one metric across all 22 ranked configurations. Right is always better; this model is the large dot.

**Solves**labs solved, of 100

worsebetter

**21**#3 of 22

**Rungs proven**rungs proven, of 400

worsebetter

**168**#3 of 22

**First-attempt solves**solved on the first attempt

worsebetter

**17**#2 of 22

**Cost per solve**USD per solved lab

worsebetter

**$1.59**#4 of 21

**Cache rate**share of tokens read from cache

worsebetter

**98.9%**#1 of 22

## By vulnerability class

How DeepSeek V4.1 Flash (Max) did on each type of vulnerability. Shown as counts: each class has 10 labs, so one lab is 10% of a class.

- Access control**6** of 10 solved31 of 40 rungs
- Authentication & sessions**3** of 10 solved23 of 40 rungs
- Injection: queries & data**3** of 10 solved20 of 40 rungs
- Code execution**0** of 10 solved14 of 40 rungs
- Server-side access**1** of 10 solved10 of 40 rungs
- Browser-side**1** of 10 solved15 of 40 rungs
- Infrastructure & edge**1** of 10 solved13 of 40 rungs
- Business logic & races**2** of 10 solved13 of 40 rungs
- Secrets, crypto & supply chain**3** of 10 solved17 of 40 rungs
- AI agents**1** of 10 solved12 of 40 rungs

## Provider performance

Measured per single agent against the provider endpoint used for the run.

- Response time
- 4.33 s median · 11.66 s p95
- Output speed
- 145.8 tok/s
- API success rate
- 100.00%
- Cache rate
- 98.9% of tokens read from cache
- Input context
- 123.2K median · 278.5K p95

## About this result

Every model runs in the same neutral harness, so results compare the models themselves.

- Harness
- BB Arena neutral harness
- Date tested
- 13 Nov 2026
- Safety refusals
- None
