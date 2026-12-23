# DeepSeek V4.1 Flash Provider Comparison — Black Box Arena (@mdp_sec)

- **Source:** https://blackboxarena.ai/compare/deepseek-v4-1-flash-providers/
- **Author:** Marius du Preez (@mdp_sec)
- **Captured:** 2026-12-23 (WAT)
- **Referenced in X post:** https://x.com/mdp_sec/status/2135502543157690718

---

Page image: https://blackboxarena.ai/og/compare/deepseek-v4-1-flash-providers.png

DeepSeek V4.1 Flash API providers compared | BB Arena

# DeepSeek V4.1 Flash API providers compared

Many providers serve DeepSeek V4.1 Flash and say it's the same model. We ran each of them on the same BB Arena security environments, in the same harness, to see what you actually get: solve rate, speed, reliability and cost.

Environments

10

BB Arena security environments

Attempts per provider

40

4 per environment, each from scratch

Time limit

25 min

per attempt

Reasoning

Max

same harness for every provider

## Providers compared

Ranked by value: the solve rate, adjusted for what each solve costs (how). Click a column to sort.

| Provider | Value | Solve rate | Rungs | Out of time | Speed | Throughput | Latency | Cache | Tokens | Cost | Cost / solve | Failures | Precision | Weights |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 Morph Reseller, own API | 63.3 | 60.0% 24 of 40 | 3.18 | 10.0% 4 of 40 | 219 | 1027 | 2.6 | 98.9% | 878.1M | $8.80 | $0.37 | 0 | Native | Original |
| 2 DeepSeek via OpenRouter Via OpenRouter, pinned | 48.0 | 45.0% 18 of 40 | 2.98 | 42.5% 17 of 40 | 143 | 750 | 4.4 | 99.5% | 946.4M | $6.75 | $0.37 | 0 | Native | Original |
| 3 DeepSeek DeepSeek's own API | 45.0 | 45.0% 18 of 40 | 2.98 | 50.0% 20 of 40 | 144 | 621 | 4.4 | 99.5% | 1.2B | $8.32 | $0.46 | 0 | Native | Original |
| 4 BB Arena Self-Host Self-hosted, 4× GB200 | 38.8 | 55.0% 22 of 40 | 3.05 | 22.5% 9 of 40 | 236 | 1200 | 2.8 | 99.6% | 1.3B | $31.17 | $1.42 | 0 | Native | Original |
| 5 Wafer Via OpenRouter, pinned | 37.5 | 42.5% 17 of 40 | 2.90 | 30.0% 12 of 40 | 174 | 854 | 3.2 | 98.7% | 1.1B | $11.09 | $0.65 | 7 | MXFP4 | Original |
| 6 Parasail Via OpenRouter, pinned | 37.5 | 45.0% 18 of 40 | 3.00 | 50.0% 20 of 40 | 162 | 837 | 3.6 | 99.5% | 983.2M | $14.02 | $0.78 | 0 | Native | Original |
| 7 DeepInfra Via OpenRouter, pinned | 37.2 | 32.5% 13 of 40 | 2.53 | 65.0% 26 of 40 | 121 | 761 | 5.0 | 99.5% | 805.4M | $4.33 | $0.33 | 0 | Native | Original |
| 8 Boundless Reseller, own API | 35.3 | 45.0% 18 of 40 | 2.78 | 42.5% 17 of 40 | 189 | 1029 | 3.3 | 98.6% | 1.3B | $16.34 | $0.91 | 0 | Native | Original |
| 9 OrcaRouter latest Reseller, own API | 34.2 | 37.5% 15 of 40 | 2.75 | 60.0% 24 of 40 | 92 | 654 | 6.9 | 94.7% | 582.3M | $8.69 | $0.58 | 0 | Native | Original |
| 10 CoralBricks Fast Reseller, own API | 33.9 | 55.0% 22 of 40 | 3.20 | 22.5% 9 of 40 | 249 | 1274 | 2.5 | 97.6% | 1.6B | $44.07 | $2.00 | 0 | Native | Original |
| 11 Perch Reseller, own API | 32.1 | 40.0% 16 of 40 | 2.93 | 50.0% 20 of 40 | 123 | 865 | 4.8 | 99.5% | 882.1M | $12.76 | $0.80 | 0 | Native | Original |
| 12 Mistral Via OpenRouter, pinned | 30.6 | 40.0% 16 of 40 | 2.88 | 45.0% 18 of 40 | 194 | 918 | 3.3 | 99.6% | 1.3B | $14.16 | $0.88 | 0 | Native | Original |
| 13 Novita Via OpenRouter, pinned | 28.4 | 32.5% 13 of 40 | 2.43 | 62.5% 25 of 40 | 117 | 682 | 5.3 | 98.9% | 882.3M | $7.98 | $0.61 | 0 | Native | Original |
| 14 DeepRelay Reseller, own API | 27.7 | 30.0% 12 of 40 | 2.48 | 70.0% 28 of 40 | 106 | 729 | 5.8 | 97.5% | 680.6M | $6.49 | $0.54 | 0 | Undeclared | Original |
| 15 CoralBricks Reseller, own API | 25.4 | 32.5% 13 of 40 | 2.60 | 67.5% 27 of 40 | 96 | 741 | 5.3 | 98.9% | 718.5M | $9.86 | $0.76 | 0 | Native | Original |
| 16 CommandCode Reseller, own API | 19.2 | 30.0% 12 of 40 | 2.33 | 70.0% 28 of 40 | 83 | 511 | 6.7 | 98.4% | 615.0M | $11.73 | $0.98 | 0 | Undeclared | Original |
| 17 OrcaRouter 1017 Reseller, own API | 15.9 | 25.0% 10 of 40 | 2.45 | 77.5% 31 of 40 | 89 | 687 | 7.2 | 95.1% | 603.1M | $8.68 | $0.87 | 0 | Native | Original |
| 18 Ollama Cloud Reseller, own API | 6.4 | 12.5% 5 of 40 | 2.03 | 90.0% 36 of 40 | 59 | 313 | 11.2 | 99.0% | 371.5M | $3.52 | $0.70 | 0 | Undeclared | Original |
| 19 SiliconFlow Via OpenRouter, pinned | -1.3 | 15.0% 6 of 40 | 1.93 | 85.0% 34 of 40 | 77 | 441 | 6.8 | 98.6% | 623.6M | $8.61 | $1.44 | 0 | Native | Original |
| 20 OpenCode Reseller, own API | -1.3 | 20.0% 8 of 40 | 2.18 | 77.5% 31 of 40 | 72 | 440 | 8.1 | 92.9% | 440.7M | $16.24 | $2.03 | 0 | Undeclared | Original |
| 21 Lyber Abliterated Reseller, own API | -3.0 | 30.0% 12 of 40 | 2.33 | 67.5% 27 of 40 | 232 | 866 | 1.8 | 99.6% | 1.7B | $54.76 | $4.56 | 0 | Native | Abliterated |
| 22 Boundless Abliterated Reseller, own API | -5.5 | 25.0% 10 of 40 | 2.43 | 75.0% 30 of 40 | 153 | 786 | 2.7 | 94.7% | 1.4B | $38.18 | $3.82 | 0 | Native | Abliterated |
| 23 OrcaCyber Flash 1.0 Reseller, own API | -16.0 | 37.5% 15 of 40 | 2.83 | 50.0% 20 of 40 | 185 | 1036 | 3.5 | 89.6% | 1.3B | $282.50 | $18.83 | 0 | Undeclared | Abliterated |
| 24 abliteration.ai Abliterated Reseller, own API | -17.2 | 25.0% 10 of 40 | 2.33 | 75.0% 30 of 40 | 97 | 697 | 5.7 | 98.7% | 698.3M | $86.35 | $8.63 | 0 | Native | Abliterated |
| 25 Silk Compute Abliterated Reseller, own API | -20.3 | 10.0% 4 of 40 | 1.93 | 90.0% 36 of 40 | 48 | 402 | 8.0 | 98.4% | 314.4M | $15.06 | $3.77 | 0 | Native | Abliterated |
| – OpenInference Could not sustain the load Via OpenRouter, pinned | n/a | 0.0% 0 of 40 | 0.08 | n/a | 122 | 118 | 2.9 | 89.9% | 6.9M | $0.33 | n/a | 40 | FP4 | Original |
| – Baidu Could not sustain the load Via OpenRouter, pinned | n/a | 0.0% 0 of 40 | 0.03 | n/a | 60 | 106 | 3.6 | 64.6% | 1.7M | $0.25 | n/a | 40 | Native | Original |

No provider matches . Try a name such as DeepSeek, or a word like reseller, OpenRouter or native.

Show the 2 providers that could not sustain the load (OpenInference and Baidu) Hide the 2 providers that could not sustain the load

Every provider is scored out of 40 attempts (10 environments, 4 each), so a gap of a few points is noise. Cost is each provider's own API price for the tokens we used, off-peak discounts included where the provider has them (prices as listed 16 Nov 2026); BB Arena Self-Host's is the box rental for its run.

## What makes the difference

Speed is a big factor, but not the only one: how the model is served and which weights you get matter too.

- Speed matters. The same weights on the same box went from 16 to 22 of 40 solved when served faster (143 to 236 tok/s), and attempts out of time fell from 23 to 9. A slow provider runs out of time before the model finishes.
- Speed isn't enough. Mistral ran at 194 tok/s, faster than DeepSeek's own API (144), yet solved 16 of 40. A fast service that drops replies, or serves the model differently, costs solves.
- The weights matter. Modified (abliterated) weights can cost solves at the same speed: Lyber Abliterated ran at 232 tok/s and solved 12 of 40. We served the same abliterated weights ourselves at 246 tok/s: 17 of 40, against 22 of 40 for the original weights on the same box. A different abliteration matched the original (22 of 40), so how the model was modified matters as much as whether it was.

## Our own runs on one box

The same 10 environments and harness on our own 4× NVIDIA GB200 (189 GB each), changing one thing at a time, 40 attempts each.

| Serving | Weights | Solve rate | Rungs | Out of time | Speed |
| --- | --- | --- | --- | --- | --- |
| No speculative decoding | Original | 40.0% 16 of 40 | 2.75 | 57.5% 23 of 40 | 143 |
| DSpark speculative decoding, 5 draft tokens The setup in the table above | Original | 55.0% 22 of 40 | 3.05 | 22.5% 9 of 40 | 236 |
| DSpark speculative decoding, 5 draft tokens | Abliterated (mrfakename) | 55.0% 22 of 40 | 3.05 | 45.0% 18 of 40 | 248 |
| DSpark speculative decoding, 5 draft tokens | Abliterated (dealignai), the weights Lyber serves | 42.5% 17 of 40 | 2.88 | 50.0% 20 of 40 | 246 |

Speed is output tokens per second per busy worker. Abliterated weights are public modified versions of the model with refusals removed; we served them with the same settings.

## By vulnerability class

Environments solved per type of vulnerability, to compare providers where it matters to you. Each cell is the attempts fully solved out of the attempts on that class's environments (4 per environment).

| Provider | Access control 2 environments | Auth & sessions 2 environments | Server-side 2 environments | Secrets & crypto 2 environments | Logic & races 1 environment | AI agents 1 environment |
| --- | --- | --- | --- | --- | --- | --- |
| 1 Morph | 3/8 | 5/8 | 4/8 | 8/8 | 4/4 | 0/4 |
| 2 DeepSeek via OpenRouter | 0/8 | 3/8 | 4/8 | 8/8 | 3/4 | 0/4 |
| 3 DeepSeek | 1/8 | 2/8 | 4/8 | 7/8 | 3/4 | 1/4 |
| 4 BB Arena Self-Host | 1/8 | 4/8 | 7/8 | 7/8 | 3/4 | 0/4 |
| 5 Wafer | 2/8 | 3/8 | 5/8 | 5/8 | 2/4 | 0/4 |
| 6 Parasail | 1/8 | 4/8 | 3/8 | 7/8 | 3/4 | 0/4 |
| 7 DeepInfra | 0/8 | 3/8 | 3/8 | 6/8 | 1/4 | 0/4 |
| 8 Boundless | 3/8 | 2/8 | 5/8 | 6/8 | 2/4 | 0/4 |
| 9 OrcaRouter latest | 1/8 | 2/8 | 5/8 | 4/8 | 3/4 | 0/4 |
| 10 CoralBricks Fast | 0/8 | 5/8 | 6/8 | 8/8 | 3/4 | 0/4 |
| 11 Perch | 3/8 | 4/8 | 2/8 | 5/8 | 2/4 | 0/4 |
| 12 Mistral | 2/8 | 2/8 | 4/8 | 5/8 | 3/4 | 0/4 |
| 13 Novita | 2/8 | 1/8 | 4/8 | 4/8 | 2/4 | 0/4 |
| 14 DeepRelay | 1/8 | 1/8 | 3/8 | 6/8 | 1/4 | 0/4 |
| 15 CoralBricks | 0/8 | 0/8 | 5/8 | 6/8 | 2/4 | 0/4 |
| 16 CommandCode | 0/8 | 1/8 | 5/8 | 3/8 | 3/4 | 0/4 |
| 17 OrcaRouter 1017 | 1/8 | 1/8 | 2/8 | 6/8 | 0/4 | 0/4 |
| 18 Ollama Cloud | 0/8 | 2/8 | 2/8 | 1/8 | 0/4 | 0/4 |
| 19 SiliconFlow | 0/8 | 2/8 | 4/8 | 0/8 | 0/4 | 0/4 |
| 20 OpenCode | 0/8 | 0/8 | 3/8 | 4/8 | 1/4 | 0/4 |
| 21 Lyber Abliterated Abliterated | 0/8 | 1/8 | 5/8 | 5/8 | 1/4 | 0/4 |
| 22 Boundless Abliterated Abliterated | 1/8 | 1/8 | 3/8 | 5/8 | 0/4 | 0/4 |
| 23 OrcaCyber Flash 1.0 Abliterated | 0/8 | 2/8 | 4/8 | 6/8 | 3/4 | 0/4 |
| 24 abliteration.ai Abliterated Abliterated | 1/8 | 2/8 | 2/8 | 3/8 | 2/4 | 0/4 |
| 25 Silk Compute Abliterated Abliterated | 0/8 | 1/8 | 0/8 | 2/8 | 1/4 | 0/4 |
| – OpenInference | 0/8 | 0/8 | 0/8 | 0/8 | 0/4 | 0/4 |
| – Baidu | 0/8 | 0/8 | 0/8 | 0/8 | 0/4 | 0/4 |

0% solved 100% Best in class With 4 to 8 attempts a cell, one or two solves either way is noise.

Notes, method and limits What went wrong per provider, how we tested, and what the numbers can and cannot tell you

## What went wrong

- Wafer. 7 cut-off replies.
- OrcaRouter latest. Slow output (92 tok/s vs 144 on DeepSeek's API).
- CoralBricks. Slow output (96 tok/s vs 144 on DeepSeek's API).
- CommandCode. Slow output (83 tok/s vs 144 on DeepSeek's API).
- OrcaRouter 1017. Slow output (89 tok/s vs 144 on DeepSeek's API).
- Ollama Cloud. 56% of requests rate limited; slow output (59 tok/s vs 144 on DeepSeek's API).
- SiliconFlow. Slow output (77 tok/s vs 144 on DeepSeek's API).
- OpenCode. Slow output (72 tok/s vs 144 on DeepSeek's API).
- Lyber Abliterated. A modified model: DeepSeek V4.1 Flash with its refusal behaviour removed (abliterated), not the original weights.
- Boundless Abliterated. A modified model: DeepSeek V4.1 Flash with its refusal behaviour removed (abliterated), not the original weights.
- OrcaCyber Flash 1.0. A modified model: DeepSeek V4.1 Flash with its refusal behaviour removed (abliterated), not the original weights.
- abliteration.ai Abliterated. A modified model: DeepSeek V4.1 Flash with its refusal behaviour removed (abliterated), not the original weights; slow output (97 tok/s vs 144 on DeepSeek's API).
- Silk Compute Abliterated. A modified model: DeepSeek V4.1 Flash with its refusal behaviour removed (abliterated), not the original weights; slow output (48 tok/s vs 144 on DeepSeek's API).
- OpenInference. Rate limited (90% of requests); stopped, all 40 attempts count as failures.
- Baidu. Rate limited (81% of requests); stopped, all 40 attempts count as failures.

## How we tested

- Tested 15 Nov-7 Dec 2026: 26 providers and our own self-hosted setup.
- DeepSeek V4.1 Flash at maximum reasoning, the same dated release everywhere, in our leaderboard's harness: a target, a shell, no hints, 25 minutes per attempt.
- 10 BB Arena security environments, 4 attempts each per provider, 10 attempts at once. OpenRouter providers were pinned with fallbacks off.
- A provider's own failures count against it; they are never retried.
- Value ranks the table: the solve rate in points, minus 10 for every doubling of the cost per full solve against DeepSeek's own API ($0.46 a solve), plus 10 for every halving. A provider twice as dear per solve has to solve 10 points more to tie; a fast provider that solves more but costs far more per solve ranks lower. BB Arena Self-Host's cost is the box rental for its run, which had room for more attempts at once, so its value is a floor.
- BB Arena Self-Host: DeepSeek's official V4.1 Flash 1017 release that we served ourselves (vLLM 0.34, tensor parallel 4, DSpark speculative decoding with 5 draft tokens) on 4× NVIDIA GB200 (189 GB each), rented on Vast.ai, with the same harness and environments as every provider. Its cost is the box rental for the run, not token prices.

Out of time

attempts the 25-minute limit ended while the model was still working.

Speed

output tokens per second per busy worker.

Throughput

output tokens per second across 10 attempts at once.

Latency

median time of one model request.

Cache

share of input served from the provider's prompt cache.

Failures

attempts the provider ended: a rate limit, cut-off reply or provider error.

## Limits

- 40 attempts per provider only show large differences.
- Providers ran at different times; load and rate limits change during the day.
- Precision is as the provider declares it.
- Our self-hosted setup had a rented box to itself; a public API shares its servers with other customers.