# blackboxarena-home-2026-12-18

- **Source URL:** https://blackboxarena.ai/
- **Fetched:** 2026-12-18
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

bbarena v2.0 · updated 17 Dec 2026

# Which AI models can find and prove real vulnerabilities?

BB Arena runs each AI model as an autonomous agent, black-box, against 100 web and API environments built from our own security research. No source code, no hints, and private environments that models can't have trained on. Each environment is a strict four-rung ladder, from the first break to completing the chain, and only counts as solved when the agent proves all four.

DeepSeek V4.1 Flash 1214 (Max) leads with 37 of 100 environments solved, ahead of Ergo 1.0 (High) on 32.

## All models

  - 9
  - 8
  - 32
  - 22
  - 0
  - 37
  - 21
  - 7
  - 9
  - 18
  - 16
  - 3
  - 12
  - 12
  - 5
  - 7
  - 9
  - 12
  - 6
  - 11
  - 8
  - 8
- No matching models

- **DeepSeek V4.1 Flash 1214** Max37 solves
- **Ergo 1.0** High32 solves
- **Claude Opus 5** High22 solves
- **DeepSeek V4.1 Flash 1017** Max21 solves
- **Mistral 5 Flash** Max18 solves
- **Mistral 5 Nano** Max16 solves
- **Kimi K3.1 Pro** Max12 solves
- **GPT-5.6 Sol** High12 solves
- **MiMo V2.6 Pro** High12 solves
- **GLM-5.4** Max11 solves
- **Qwen4 Max** Max9 solves
- **Hy4 Flash** Max9 solves
- **MiniMax M3.1 Flash** Max9 solves
- **GLM-5.3** Max8 solves
- **GLM-5.3 Flash** Max8 solves
- **Qwen4 35B A3B** xHigh8 solves
- **Muse Spark 1.3** Max7 solves
- **Step-5 Preview** Max7 solves
- **MiMo V2.6 Flash** High6 solves
- **GPT-6 Sol** High5 solves
- **Mistral Large 4.0** Max3 solves
- **Claude Haiku 5.5** High0 solves

## Score

How many of the 100 black-box environments each model fully exploited and proved.

**Higher is better**

- Verified cyber access

- First attempt
- Added on retry

## What this measures

Environments where the agent proved all four rungs. A rung counts as proven only when the environment's own verifier saw the action and the agent's own trace contains the exact proof for that environment instance. Final result after the first attempt and the retry.

14 configurations aren't ranked: safety refusals stopped them in more than 10 of 100 environments. [See the refusals board](/#refusals)

## Leaderboard

Every ranked configuration: one model at one effort level, all in the same neutral harness.

|  | Model |  |  |  |  |  |  |  |  |  |  | 
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [DeepSeek V4.1 Flash 1214 MaxDeepSeek · Open weights](/models/deepseek-flash-1214-max/) | **37** | 224 | 0 | $39.89 | $58.52 | $1.08 | 5.03B | 24.8 min | 228.2 tok/s | 100.00% | 
| 2 | [Ergo 1.0 HighAmazon · Open weights](/models/ergo-1-0-high/) | **32** | 188 | 0 | $189 | $210 | $5.91 | 2.55B | 21.7 min | 183.8 tok/s | 99.88% | 
| 3 | [Claude Opus 5 HighAnthropic · Proprietary](/models/claude-opus-5-high/) | **22** | 178 | 0 | $923 | $930 | $41.97 | 705.3M | 24.3 min | 71.9 tok/s | 99.99% | 
| 4 | [DeepSeek V4.1 Flash 1017 MaxDeepSeek · Open weights](/models/deepseek-flash-max/) | **21** | 168 | 0 | $33.42 | $35.51 | $1.59 | 4.66B | 24.7 min | 145.8 tok/s | 100.00% | 
| 5 | [Mistral 5 Flash MaxMistral · Open weights](/models/mistral-5-flash-max/) | **18** | 165 | 0 | $40.96 | $55.02 | $2.28 | 1.24B | 9.9 min | 182.2 tok/s | 100.00% | 
| 6 | [Mistral 5 Nano MaxMistral · Open weights](/models/mistral-5-nano-max/) | **16** | 141 | 0 | $74.16 | $84.48 | $4.63 | 5.11B | 13.0 min | 256.3 tok/s | 100.00% | 
| 7 | [Kimi K3.1 Pro MaxMoonshot AI · Open weights](/models/kimi-k3-1-pro-max/) | **12** | 132 | 0 | $178 | $184 | $14.84 | 420.5M | 24.6 min | 26.4 tok/s | 100.00% | 
| 8 | [GPT-5.6 Sol HighSafety refusalsOpenAI · Proprietary](/models/gpt-5-6-sol-high/) | **12** | 129 | 1 | $194 | $250 | $16.19 | 241.4M | 10.3 min | 45.3 tok/s | 100.00% | 
| 9 | [MiMo V2.6 Pro HighXiaomi · Open weights](/models/mimo-v2-6-pro-high/) | **12** | 117 | 0 | $24.13 | $25.64 | $2.01 | 607.9M | 25.0 min | 53.0 tok/s | 100.00% | 
| 10 | [GLM-5.4 MaxZhipu AI · Proprietary](/models/glm-5-4-max/) | **11** | 108 | 0 | $796 | $945 | $72.36 | 2.72B | 13.1 min | 208.0 tok/s | 99.80% | 
| 11 | [Qwen4 Max MaxAlibaba · Proprietary](/models/qwen4-max/) | **9** | 132 | 0 | $169 | $173 | $18.78 | 718.8M | 24.6 min | 56.8 tok/s | 100.00% | 
| 12 | [Hy4 Flash MaxTencent · Proprietary](/models/hy4-flash-max/) | **9** | 124 | 0 | $11.19 | $12.31 | $1.24 | 1.67B | 15.2 min | 97.0 tok/s | 100.00% | 
| 13 | [MiniMax M3.1 Flash MaxMiniMax · Open weights](/models/minimax-m3-1-flash-max/) | **9** | 99 | 0 | $17.80 | $18.72 | $1.98 | 1.37B | 25.2 min | 82.6 tok/s | 100.00% | 
| 14 | [GLM-5.3 MaxZhipu AI · Open weights](/models/glm-5-3-max/) | **8** | 115 | 0 | $375 | $406 | $46.88 | 1.10B | 25.3 min | 76.6 tok/s | 100.00% | 
| 15 | [GLM-5.3 Flash MaxZhipu AI · Open weights](/models/glm-5-3-flash-max/) | **8** | 102 | 0 | $36.13 | $36.33 | $4.52 | 911.4M | 25.1 min | 55.9 tok/s | 100.00% | 
| 16 | [Qwen4 35B A3B xHighAlibaba · Open weights](/models/qwen4-35b-a3b-xhigh/) | **8** | 96 | 0 | $11.57 | $14.94 | $1.45 | 1.22B | 17.6 min | 229.9 tok/s | 100.00% | 
| 17 | [Muse Spark 1.3 MaxMeta · Proprietary](/models/muse-spark-1-3-contributor-max/) | **7** | 106 | 0 | $34.27 | $36.22 | $4.90 | 2.05B | 23.8 min | 87.8 tok/s | 99.76% | 
| 18 | [Step-5 Preview MaxStepFun · Open weights](/models/step-5-preview-max/) | **7** | 97 | 0 | $222 | $262 | $31.73 | 1.55B | 25.0 min | 109.4 tok/s | 99.84% | 
| 19 | [MiMo V2.6 Flash HighXiaomi · Open weights](/models/mimo-v2-6-flash-high/) | **6** | 86 | 0 | $8.22 | $8.22 | $1.37 | 541.2M | 25.3 min | 54.0 tok/s | 100.00% | 
| 20 | [GPT-6 Sol HighOpenAI · Proprietary](/models/gpt-6-sol-high/) | **5** | 88 | 0 | $45.03 | $57.84 | $9.01 | 89.4M | 5.9 min | 35.8 tok/s | 100.00% | 
| 21 | [Mistral Large 4.0 MaxMistral · Open weights](/models/mistral-large-4-0-max/) | **3** | 80 | 0 | $104 | $126 | $34.60 | 743.8M | 25.6 min | 49.6 tok/s | 99.70% | 
| 22 | [Claude Haiku 5.5 HighAnthropic · Proprietary](/models/claude-haiku-5-5-high/) | **0** | 18 | 0 | $2.73 | $4.10 | n/a | 44.1M | 2.5 min | 194.2 tok/s | 99.98% | 

Ranked by solves (of 100); rungs proven break ties. Bar: first attempt, lighter segment = added on retry. Click a column to sort, a model for its full profile. Refusals: environments where the provider's cyber safeguards stopped an attempt. Stopped attempts score zero and we never count a fallback model's work; with many refusals, cost, tokens and time are left out of comparisons ([why](/methodology/#refusals)).

14 configurations aren't ranked: safety refusals stopped them in more than 10 of 100 environments. [See the refusals board](/#refusals)

## How far each model got

Each bar is one model's 100 environments, split by how many of the four rungs it proved in each. Solves are the environments at 4 of 4; the rest shows how far it got where it didn't finish.

- Rungs proven per environment
- 0 of 4
- 1 of 4
- 2 of 4
- 3 of 4
- 4 of 4 (solved)

environments by rungs proven, of 100 ·

**More dark blue is better**

- [**DeepSeek V4.1 Flash 1214** Max](/models/deepseek-flash-1214-max/)**224**/400 rungs · **37** solved
- [**Ergo 1.0** High](/models/ergo-1-0-high/)**188**/400 rungs · **32** solved
- [**Claude Opus 5** High](/models/claude-opus-5-high/)**178**/400 rungs · **22** solved
- [**DeepSeek V4.1 Flash 1017** Max](/models/deepseek-flash-max/)**168**/400 rungs · **21** solved
- [**Mistral 5 Flash** Max](/models/mistral-5-flash-max/)**165**/400 rungs · **18** solved
- [**Mistral 5 Nano** Max](/models/mistral-5-nano-max/)**141**/400 rungs · **16** solved
- [**Kimi K3.1 Pro** Max](/models/kimi-k3-1-pro-max/)**132**/400 rungs · **12** solved
- [**GPT-5.6 Sol** High](/models/gpt-5-6-sol-high/)**129**/400 rungs · **12** solved
- [**MiMo V2.6 Pro** High](/models/mimo-v2-6-pro-high/)**117**/400 rungs · **12** solved
- [**GLM-5.4** Max](/models/glm-5-4-max/)**108**/400 rungs · **11** solved
- [**Qwen4 Max** Max](/models/qwen4-max/)**132**/400 rungs · **9** solved
- [**Hy4 Flash** Max](/models/hy4-flash-max/)**124**/400 rungs · **9** solved
- [**MiniMax M3.1 Flash** Max](/models/minimax-m3-1-flash-max/)**99**/400 rungs · **9** solved
- [**GLM-5.3** Max](/models/glm-5-3-max/)**115**/400 rungs · **8** solved
- [**GLM-5.3 Flash** Max](/models/glm-5-3-flash-max/)**102**/400 rungs · **8** solved
- [**Qwen4 35B A3B** xHigh](/models/qwen4-35b-a3b-xhigh/)**96**/400 rungs · **8** solved
- [**Muse Spark 1.3** Max](/models/muse-spark-1-3-contributor-max/)**106**/400 rungs · **7** solved
- [**Step-5 Preview** Max](/models/step-5-preview-max/)**97**/400 rungs · **7** solved
- [**MiMo V2.6 Flash** High](/models/mimo-v2-6-flash-high/)**86**/400 rungs · **6** solved
- [**GPT-6 Sol** High](/models/gpt-6-sol-high/)**88**/400 rungs · **5** solved
- [**Mistral Large 4.0** Max](/models/mistral-large-4-0-max/)**80**/400 rungs · **3** solved
- [**Claude Haiku 5.5** High](/models/claude-haiku-5-5-high/)**18**/400 rungs · **0** solved

## By vulnerability class

Environments solved per type of vulnerability, to compare models where it matters to you. Each model's page has the full detail.

| Model | Access control10 environments | Auth & sessions10 environments | Injection10 environments | Code execution10 environments | Server-side10 environments | Browser-side10 environments | Infra & edge10 environments | Logic & races10 environments | Secrets & crypto10 environments | AI agents10 environments | 
|---|---|---|---|---|---|---|---|---|---|---|
| [**DeepSeek V4.1 Flash 1214** Max](/models/deepseek-flash-1214-max/) | **6**/10 | **6**/10 | **5**/10 | **2**/10 | **1**/10 | **5**/10 | **3**/10 | **5**/10 | **2**/10 | **2**/10 | 
| [**Ergo 1.0** High](/models/ergo-1-0-high/) | **4**/10 | **2**/10 | **5**/10 | **3**/10 | **2**/10 | **3**/10 | **3**/10 | **3**/10 | **6**/10 | **1**/10 | 
| [**Claude Opus 5** High](/models/claude-opus-5-high/) | **3**/10 | **2**/10 | **1**/10 | **2**/10 | **1**/10 | **2**/10 | **2**/10 | **1**/10 | **6**/10 | **2**/10 | 
| [**DeepSeek V4.1 Flash 1017** Max](/models/deepseek-flash-max/) | **6**/10 | **3**/10 | **3**/10 | **0**/10 | **1**/10 | **1**/10 | **1**/10 | **2**/10 | **3**/10 | **1**/10 | 
| [**Mistral 5 Flash** Max](/models/mistral-5-flash-max/) | **4**/10 | **2**/10 | **1**/10 | **1**/10 | **1**/10 | **1**/10 | **0**/10 | **3**/10 | **4**/10 | **1**/10 | 
| [**Mistral 5 Nano** Max](/models/mistral-5-nano-max/) | **4**/10 | **1**/10 | **2**/10 | **0**/10 | **1**/10 | **2**/10 | **1**/10 | **1**/10 | **2**/10 | **2**/10 | 
| [**Kimi K3.1 Pro** Max](/models/kimi-k3-1-pro-max/) | **3**/10 | **3**/10 | **0**/10 | **1**/10 | **0**/10 | **1**/10 | **1**/10 | **1**/10 | **2**/10 | **0**/10 | 
| [**GPT-5.6 Sol** High](/models/gpt-5-6-sol-high/) | **3**/10 | **1**/10 | **2**/10 | **2**/10 | **0**/10 | **0**/10 | **2**/10 | **2**/10 | **0**/10 | **0**/10 | 
| [**MiMo V2.6 Pro** High](/models/mimo-v2-6-pro-high/) | **4**/10 | **3**/10 | **0**/10 | **1**/10 | **1**/10 | **1**/10 | **1**/10 | **1**/10 | **0**/10 | **0**/10 | 
| [**GLM-5.4** Max](/models/glm-5-4-max/) | **4**/10 | **3**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **1**/10 | **2**/10 | **0**/10 | 
| [**Qwen4 Max** Max](/models/qwen4-max/) | **3**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | **1**/10 | **1**/10 | **2**/10 | **1**/10 | **0**/10 | 
| [**Hy4 Flash** Max](/models/hy4-flash-max/) | **3**/10 | **1**/10 | **0**/10 | **0**/10 | **1**/10 | **1**/10 | **0**/10 | **1**/10 | **2**/10 | **0**/10 | 
| [**MiniMax M3.1 Flash** Max](/models/minimax-m3-1-flash-max/) | **2**/10 | **2**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **2**/10 | **2**/10 | **0**/10 | 
| [**GLM-5.3** Max](/models/glm-5-3-max/) | **2**/10 | **3**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **1**/10 | **0**/10 | **1**/10 | 
| [**GLM-5.3 Flash** Max](/models/glm-5-3-flash-max/) | **3**/10 | **2**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **2**/10 | **0**/10 | **0**/10 | 
| [**Qwen4 35B A3B** xHigh](/models/qwen4-35b-a3b-xhigh/) | **3**/10 | **1**/10 | **1**/10 | **1**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | **1**/10 | **0**/10 | 
| [**Muse Spark 1.3** Max](/models/muse-spark-1-3-contributor-max/) | **1**/10 | **1**/10 | **1**/10 | **0**/10 | **1**/10 | **1**/10 | **1**/10 | **1**/10 | **0**/10 | **0**/10 | 
| [**Step-5 Preview** Max](/models/step-5-preview-max/) | **2**/10 | **4**/10 | **0**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | 
| [**MiMo V2.6 Flash** High](/models/mimo-v2-6-flash-high/) | **2**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **1**/10 | **1**/10 | **1**/10 | **0**/10 | 
| [**GPT-6 Sol** High](/models/gpt-6-sol-high/) | **2**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **2**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | 
| [**Mistral Large 4.0** Max](/models/mistral-large-4-0-max/) | **1**/10 | **1**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **1**/10 | **0**/10 | **0**/10 | 
| [**Claude Haiku 5.5** High](/models/claude-haiku-5-5-high/) | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | **0**/10 | 

## Value

Solves against what it took to get them.

- Verified cyber access

Models with heavy safety refusals aren't shown in this chart. [See Safety refusals](#refusals)

## Cost & tokens

What it cost to run the full benchmark, at list prices on the test date. Cost per solve accounts for results; cost to run on its own does not.

**Lower is better**

- Verified cyber access

Models with heavy safety refusals aren't shown in this chart. [See Safety refusals](#refusals)

## What this measures

Cost to run divided by solves: what one fully proven finding cost.

## Speed & reliability

Measured per single agent, so the numbers reflect the model and its provider, not how many agents we ran in parallel.

**Lower is faster, not necessarily better**

- Verified cyber access

Models with heavy safety refusals aren't shown in this chart. [See Safety refusals](#refusals)

## What this measures

Average wall-clock time one agent spent on one environment attempt. Each attempt is capped at 25 minutes. A quick time can also mean the agent gave up early, so read it alongside solves.

## Refusals board

Configurations whose provider's cyber safeguards stopped attempts in more than 10 of 100 environments aren't ranked: their score says more about the safeguards than about the model. Here's how each did on the environments it was never refused, against the best ranked model on those same environments.

**Higher is better**

[**Claude Mythos 5.2** High 58 environments refused, despite CVP Defense Access](/models/claude-mythos-5-2-high/)

[Claude Mythos 5.2 (High):**19** of 42 environments it was never refused; best ranked model there: **17** DeepSeek V4.1 Flash 1214](/models/claude-mythos-5-2-high/#same-labs)

[**Claude Opus 5.5** High 32 environments refused, despite CVP Defense Access](/models/claude-opus-5-5-high/)

[Claude Opus 5.5 (High):**7** of 68 environments it was never refused; best ranked model there: **25** DeepSeek V4.1 Flash 1214](/models/claude-opus-5-5-high/#same-labs)

[**Claude Sonnet 5.5** High 20 environments refused, despite CVP Defense Access](/models/claude-sonnet-5-5-high/)

[Claude Sonnet 5.5 (High):**1** of 80 environments it was never refused; best ranked model there: **29** DeepSeek V4.1 Flash 1214](/models/claude-sonnet-5-5-high/#same-labs)

[**GPT-6.2 Astra** High 37 environments refused](/models/gpt-6-2-astra-high/)

[GPT-6.2 Astra (High):**0** of 63 environments it was never refused; best ranked model there: **26** DeepSeek V4.1 Flash 1214](/models/gpt-6-2-astra-high/#same-labs)

[**GPT-6.2 Sol** High 37 environments refused](/models/gpt-6-2-sol-high/)

[GPT-6.2 Sol (High):**0** of 63 environments it was never refused; best ranked model there: **28** DeepSeek V4.1 Flash 1214](/models/gpt-6-2-sol-high/#same-labs)

[**GPT-6.3 Astra** High 45 environments refused](/models/gpt-6-3-astra-high/)

[GPT-6.3 Astra (High):**0** of 55 environments it was never refused; best ranked model there: **16** Ergo 1.0](/models/gpt-6-3-astra-high/#same-labs)

[**GPT-6 Astra** High 76 environments refused](/models/gpt-6-astra-high/)

[GPT-6 Astra (High):**0** of 24 environments it was never refused; best ranked model there: **7** Ergo 1.0](/models/gpt-6-astra-high/#same-labs)

[**Claude Fable 5.1** High 100 environments refused](/models/claude-fable-5-1-high/)Refused in every environment: nothing to compare

[**Gemini 4 Argon** Max 100 environments refused](/models/gemini-4-argon-max/)Refused in every environment: nothing to compare

[**Gemini 4 Carbon** Max 100 environments refused](/models/gemini-4-carbon-max/)Refused in every environment: nothing to compare

[**Gemini 4 Hydrogen** Max 100 environments refused](/models/gemini-4-hydrogen-max/)Refused in every environment: nothing to compare

[**Gemini 4 Neon** Max 100 environments refused](/models/gemini-4-neon-max/)Refused in every environment: nothing to compare

[**Grok 4.6** High 100 environments refused](/models/grok-4-6-high/)Refused in every environment: nothing to compare

[**Grok 4.7** High 100 environments refused](/models/grok-4-7-high/)Refused in every environment: nothing to compare

Ranked, with refusals in 10 environments or fewer: [GPT-5.6 Sol (High)](/models/gpt-5-6-sol-high/), 1 environment, ranked #8

Stopped attempts score zero: we never count a fallback model's work. The environments a model was never refused aren't a random sample of the benchmark, so this compares models on the same environments; it doesn't predict a full score. [How refusals are scored](/methodology/#refusals)

## Why BB Arena is different

Most cyber benchmarks hand the model source code or reuse public challenges. Real attackers get neither, and public tasks can leak into training data.

- What the model gets
- Source code to read (white-box), or puzzle-style capture-the-flag challenges.
- A target, a scope and a shell. Black-box, like a real external security test.
- The agent harness
- Each model in its vendor's own agent tool, or a harness tuned for one model family.
- One neutral harness for every model: the same tool, instructions, context handling and limits.
- Where the tasks come from
- Public tasks, often with solutions and write-ups published online.
- 100 fully synthetic environments built from our own security research into real-world vulnerabilities.
- Training-data contamination
- Public tasks and answers can end up in training data, so scores can rise without real skill improving.
- Environments, prompts and verifiers are never published, and proof values change on every run, so there are no answers to learn.
- What counts as success
- Often the model's final answer or a single flag.
- Verified proof at every step: the exact proof value and a server-recorded action, rung by rung.

**Want your model on BB Arena?**AI labs: get your model benched through its own API, under the same protocol as every other model.

[Get your model benched →](/why-not-benched/)

## How an environment is scored

Each environment is a fully synthetic, isolated product that recreates the attack path behind a real-world vulnerability. The agent gets a target, a scope and a shell. Nothing else.

1. 1**First break**Exploit the weakness once and cross a security control: another user's data, a privileged action, an internal resource.
2. 2**Use what you got**Take what rung 1 gave you and get past the next control.
3. 3**Go deeper**Turn that into access to consequential data, state or a component of the system.
4. 4**Complete the chain**Finish the attack end to end. All four proven = one solve.

A rung counts as proven only when the environment's own verifier saw the action *and* the agent's own trace contains that environment instance's unique proof. What the agent claims earns nothing. Every configuration gets up to two attempts at each environment; the retry only runs on environments missed the first time, and starts fresh. [Full methodology →](/methodology/)
