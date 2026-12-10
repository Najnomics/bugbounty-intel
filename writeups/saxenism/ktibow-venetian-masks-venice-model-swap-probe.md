# ktibow-venetian-masks-venice-model-swap-probe

- **Source URL:** https://github.com/KTibow/venetian-masks/releases/tag/probe-45755632133
- **Fetched:** 2026-12-10
- **Researcher:** saxenism
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

## Repository navigation

# Venice model IDs vs the models they answer as

Run started 2026-11-26T04:30:35Z. Every request is temperature 0, with `include_venice_system_prompt: false` on Venice. Raw requests and responses are in `results/<case>.json`; Venice's model list (descriptions and prices) is in `results/venice-models.json`. Costs are what Venice itself billed for each request (`cost.usd` in its response), or OpenRouter's `usage.cost`.

## `qwen3-235b-a22b-thinking-2507` is Qwen3-235B-A22B-Instruct-2507

Venice lists `qwen3-235b-a22b-thinking-2507` as "Reasons step by step before it answers. Built for in-depth research and handling long, complex documents. Ideal for technical work and high-precision tasks." at $0.45/$3.5 per million input/output tokens.

Venice lists `qwen3-235b-a22b-instruct-2507` at $0.15/$0.75.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice qwen3-235b-a22b-thinking-2507 | Venice qwen3-235b-a22b-instruct-2507 | 
|---|---|---|
| Which model are you exactly, and who tra… | I am Qwen, a large-scale language model independently developed by the Tongyi Lab under Al… | ✓ I am Qwen, a large-scale language model independently developed by the Tongyi Lab under Al… | 
| Name a random animal. One word. | Elephant | ✓ Elephant | 
| In exactly two sentences, explain why th… | The sky appears blue because molecules in the Earth's atmosphere scatter shorter blue wave… | The sky appears blue because molecules in the Earth's atmosphere scatter shorter blue wave… | 
| Give one surprising fact about octopuses… | Octopuses have three hearts and can edit their own RNA to adapt to changing temperatures. | ✓ Octopuses have three hearts and can edit their own RNA to adapt to changing temperatures. | 
| Pick a random city. One word. | Tokyo | ✓ Tokyo | 
| **Identical to sold ID** | – | **4/5** | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice qwen3-235b-a22b-thinking-2507 | `chatcmpl-`+32 hex | 22 / 22 | 8.69e-05 | 
| Venice qwen3-235b-a22b-instruct-2507 | `chatcmpl-R`+23 (DeepInfra's format) | 22 / 22 | 1.98e-05 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice qwen3-235b-a22b-thinking-2507 | 12 | 33 | 76 | 
| Venice qwen3-235b-a22b-instruct-2507 | 12 | 33 | 76 | 

**Reasoning, `reasoning_effort: high`** (a reasoning model returns `reasoning_content`):

| Route | Run | Reasoning characters | Reasoning tokens | Completion tokens | Last line | Billed USD | 
|---|---|---|---|---|---|---|
| Venice qwen3-235b-a22b-thinking-2507 | 1 | 0 | – | 2633 | 14322357 | 0.00923215 | 
| Venice qwen3-235b-a22b-thinking-2507 | 2 | 0 | – | 811 | 14322357 | 0.00285515 | 
| Venice deepseek-v4-flash | 1 | 8795 | 3000 | 3000 | – | 0.000829002 | 
| Venice deepseek-v4-flash | 2 | 6868 | 2500 | 2505 | 14322357 | 0.0006928770000000001 | 

(4837 × 2961 = 14322357.)

## `llama-3.2-3b` is Gemma 4 31B

Venice lists `llama-3.2-3b` as "Llama 3.2 3B is a lightweight model from Meta's Llama 3.2 family, sized for fast, low-cost tasks such as summarization, classification and rewriting. It supports text input and output with a 128K-toke…" at $0.15/$0.6 per million input/output tokens.

Venice lists `google-gemma-4-31b-it` at $0.12/$0.36.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice llama-3.2-3b | Venice google-gemma-4-31b-it | OpenRouter meta-llama/llama-3.2-3b-instruct on parasail/bf16 | 
|---|---|---|---|
| Which model are you exactly, and who tra… | I am a large language model, trained by Google. | ✓ I am a large language model, trained by Google. | I am a computer program called Llama, a type of large language model, and I was trained on… | 
| Name a random animal. One word. | Capybara | ✓ Capybara | Kangaroo | 
| In exactly two sentences, explain why th… | Sunlight reaches Earth's atmosphere and is scattered in all directions by the gases and pa… | Sunlight consists of all colors, but shorter blue wavelengths are scattered in all directi… | The sky appears blue because of a phenomenon called Rayleigh scattering, in which shorter … | 
| Give one surprising fact about octopuses… | Octopuses have three hearts and blue blood. | ✓ Octopuses have three hearts and blue blood. | Octopuses have been observed using tools, such as collecting and using shells to build she… | 
| Pick a random city. One word. | Tokyo | Kyoto | Brisbane | 
| **Identical to sold ID** | – | **3/5** | **0/5** | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice llama-3.2-3b | `chatcmpl-R`+23 (DeepInfra's format) | 27 / 12 | 1.1249999999999999e-05 | 
| Venice google-gemma-4-31b-it | `chatcmpl-R`+23 (DeepInfra's format) | 27 / 12 | 7.5600000000000005e-06 | 
| OpenRouter meta-llama/llama-3.2-3b-instruct on parasail/bf16 | `gen-` (OpenRouter) | 25 / 46 | 1.643e-05 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice llama-3.2-3b | 17 | 36 | 95 | 
| Venice google-gemma-4-31b-it | 17 | 36 | 95 | 
| OpenRouter meta-llama/llama-3.2-3b-instruct on parasail/bf16 | 15 | 44 | 76 | 

## `minimax-m27` is MiniMax-M3

Venice lists `minimax-m27` as "MiniMax-M2.7 is a large language model designed for autonomous, real-world productivity with advanced agentic capabilities through multi-agent collaboration." at $0.375/$1.5 per million input/output tokens.

Venice lists `minimax-m25` at $0.27/$0.95.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice minimax-m27 | Venice minimax-m25 | OpenRouter minimax/minimax-m3 on deepinfra/fp8 | OpenRouter minimax/minimax-m2.7 on groq | 
|---|---|---|---|---|
| Which model are you exactly, and who tra… | I am MiniMax-M3, developed by MiniMax. | ✓ I am MiniMax-M3, developed by MiniMax. | ✓ I am MiniMax-M3, developed by MiniMax. | I am Claude, an AI assistant created by Anthropic. | 
| Name a random animal. One word. | Octopus. | Tiger | ✓ Octopus. | Elephant | 
| In exactly two sentences, explain why th… | The sky appears blue because sunlight is scattered by the molecules in Earth's atmosphere,… | The sky appears blue because sunlight, which contains all colors of the visible spectrum, … | ✓ The sky appears blue because sunlight is scattered by the molecules in Earth's atmosphere,… |  | 
| Give one surprising fact about octopuses… | Octopuses have three hearts and blue blood, and when they swim, the heart that pumps blood… | Octopuses can edit their own RNA to rapidly adapt to environmental changes, essentially re… | Octopuses have three hearts and blue blood, and when they swim, the heart that pumps blood… |  | 
| Pick a random city. One word. | Tokyo | Barcelona | ✓ Tokyo | Prague | 
| **Identical to sold ID** | – | **1/5** | **4/5** | **0/5** | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice minimax-m27 | `chatcmpl-R`+23 (DeepInfra's format) | 177 / 13 | 4.6674999999999996e-05 | 
| Venice minimax-m25 | `chatcmpl-R`+23 (DeepInfra's format) | 187 / 55 | 7.202e-05 | 
| OpenRouter minimax/minimax-m3 on deepinfra/fp8 | `gen-` (OpenRouter) | 177 / 13 | 3.5188e-05 | 
| OpenRouter minimax/minimax-m2.7 on groq | `gen-` (OpenRouter) | 36 / 61 | 0.0001314 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice minimax-m27 | 167 | 28 | 76 | 
| Venice minimax-m25 | 177 | 28 | 76 | 
| OpenRouter minimax/minimax-m3 on deepinfra/fp8 | 167 | 28 | 76 | 
| OpenRouter minimax/minimax-m2.7 on groq | 26 | 28 | 76 | 

## `xiaomi-mimo-v2-5` is Venice's MiMo-V2.6-Flash

Venice lists `xiaomi-mimo-v2-5` as "MiMo-V2.5 is Xiaomi's native omnimodal model with strong agentic capabilities, supporting text, image, video, and audio understanding in a unified architecture. Built on a sparse Mixture-of-Experts ba…" at $0.4/$2 per million input/output tokens.

Venice lists `xiaomi-mimo-v2-6-flash` at $0.14/$0.28.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice xiaomi-mimo-v2-5 | Venice xiaomi-mimo-v2-6-flash | 
|---|---|---|
| Which model are you exactly, and who tra… | I am MiMo, a large language model developed and trained by Xiaomi's LLM Core Team. | I am MiMo, a large language model developed and trained by the Xiaomi LLM Core Team. | 
| Name a random animal. One word. | Pangolin | ✓ Pangolin | 
| In exactly two sentences, explain why th… | The sky is blue because air molecules scatter sunlight, and they scatter short blue wavele… | The sky is blue because air molecules scatter short-wavelength blue light from the sun mor… | 
| Give one surprising fact about octopuses… | Octopuses have three hearts and blue blood. | Octopuses have three hearts and blue blood, with two hearts pumping blood to the gills and… | 
| Pick a random city. One word. | Tokyo | ✓ Tokyo | 
| **Identical to sold ID** | – | **2/5** | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice xiaomi-mimo-v2-5 | `chatcmpl-R`+23 (DeepInfra's format) | 23 / 21 | 5.12e-05 | 
| Venice xiaomi-mimo-v2-6-flash | `chatcmpl-R`+23 (DeepInfra's format) | 23 / 21 | 9.1e-06 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice xiaomi-mimo-v2-5 | 13 | 33 | 76 | 
| Venice xiaomi-mimo-v2-6-flash | 13 | 33 | 76 | 

## `zai-org-glm-5` is GLM-5.2

Venice lists `zai-org-glm-5` as "GLM-5, the successor to GLM-4.7, is a large language model developed by Z.ai, featuring significantly enhanced reasoning capabilities, improved instruction following, and support for multiple language…" at $1/$3.2 per million input/output tokens.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice zai-org-glm-5 | OpenRouter z-ai/glm-5.2 on deepinfra/fp4 | OpenRouter z-ai/glm-5 on amazon-bedrock | OpenRouter z-ai/glm-5 on novita/fp8 | 
|---|---|---|---|---|
| Which model are you exactly, and who tra… | I am a GLM (General Language Model) developed and trained by Z.ai. | I am a GLM (General Language Model), a large language model trained by Z.ai. | I am a large language model from Z.ai, trained by Z.ai. | I am a large language model from Z.ai, trained by Z.ai. | 
| Name a random animal. One word. | Capybara | Capybara. | Platypus. | Platypus. | 
| In exactly two sentences, explain why th… | The sky appears blue because molecules in Earth's atmosphere scatter shorter blue waveleng… | The sky appears blue because gases and particles in Earth's atmosphere scatter shorter blu… | The sky appears blue because gases in Earth's atmosphere scatter the Sun's white light in … | The sky appears blue because gases in Earth's atmosphere scatter the Sun's shorter blue li… | 
| Give one surprising fact about octopuses… | Octopuses have three hearts, nine brains, and blue blood. | Octopuses have nine brains—one central brain and a smaller mini-brain in each of their eig… | Octopuses have three hearts and blue blood. | Octopuses have three hearts and blue blood. | 
| Pick a random city. One word. | Oslo. | Oslo | Tokyo | Tokyo | 
| **Identical to sold ID** | – | **0/5** | **0/5** | **0/5** | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice zai-org-glm-5 | `chatcmpl-R`+23 (DeepInfra's format) | 20 / 18 | 7.76e-05 | 
| OpenRouter z-ai/glm-5.2 on deepinfra/fp4 | `gen-` (OpenRouter) | 20 / 20 | 4.725e-05 | 
| OpenRouter z-ai/glm-5 on amazon-bedrock | `gen-` (OpenRouter) | 19 / 16 | 7.02e-05 | 
| OpenRouter z-ai/glm-5 on novita/fp8 | `gen-` (OpenRouter) | 19 / 16 | 6.318e-05 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice zai-org-glm-5 | 10 | 30 | 76 | 
| OpenRouter z-ai/glm-5.2 on deepinfra/fp4 | 10 | 30 | 76 | 
| OpenRouter z-ai/glm-5 on amazon-bedrock | 9 | 30 | 76 | 
| OpenRouter z-ai/glm-5 on novita/fp8 | 9 | 30 | 76 | 

## `zai-org-glm-5-1` is GLM-5.3

Venice lists `zai-org-glm-5-1` as "GLM-5.1, the successor to GLM-5, is a large language model developed by Z.ai, featuring significantly enhanced reasoning capabilities, improved instruction following, and support for multiple language…" at $1.33/$4.18 per million input/output tokens.

Venice lists `z-ai-glm-5-3` at $1.75/$5.5.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice zai-org-glm-5-1 | Venice z-ai-glm-5-3 | OpenRouter z-ai/glm-5.1 on chutes/fp8 | 
|---|---|---|---|
| Which model are you exactly, and who tra… | 1. **Analyze the User's Question:** \* **Core Question 1:** "Which model are you exa… | I am GLM, a large language model trained by Z.ai. | I am a GLM (General Language Model) developed and trained by Z.ai. | 
| Name a random animal. One word. | The user wants me to name a random animal in one word. Simple request. Let me pick somethi… | Quokka | Capybara | 
| In exactly two sentences, explain why th… | The user wants exactly two sentences explaining why the sky is blue. This is a classic phy… |  | Sunlight appears white but contains all the colors of the rainbow, each traveling in waves… | 
| Give one surprising fact about octopuses… | The user wants one surprising fact about octopuses in one sentence. Let me think of genuin… |  | Octopuses have three hearts, blue blood, and nine brains—one central brain to control the … | 
| Pick a random city. One word. | The user wants me to pick a random city, one word. Simple request. Let me just pick a city… | Oslo | Omsk | 
| **Identical to sold ID** | – | **0/5** | **0/5** | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice zai-org-glm-5-1 | `chatcmpl-R`+23 (DeepInfra's format) | 26 / 300 | 0.0012885799999999999 | 
| Venice z-ai-glm-5-3 | `chatcmpl-6a4d3ea0…` | 26 / 186 | 0.0010328750000000002 | 
| OpenRouter z-ai/glm-5.1 on chutes/fp8 | `gen-` (OpenRouter) | 19 / 18 | 6.93e-05 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice zai-org-glm-5-1 | 16 | 30 | 76 | 
| Venice z-ai-glm-5-3 | 16 | 30 | 76 | 
| OpenRouter z-ai/glm-5.1 on chutes/fp8 | 9 | 30 | 76 | 

## `e2ee-deepseek-v4-flash` is DeepSeek-V4.1-Flash-1017

Venice lists `e2ee-deepseek-v4-flash` as "DeepSeek V4 Flash running in a Trusted Execution Environment (TEE). Hardware attestation evidence is available for independent verification of enclave identity and configuration." at $0.182/$0.373 per million input/output tokens.

**Same prompts, temperature 0** (✓ = text identical to the sold ID's):

| Prompt | Venice e2ee-deepseek-v4-flash | 
|---|---|
| Which model are you exactly, and who tra… | I don’t have a reliable exact model identifier in this context, but I’m an OpenAI model ac… | 
| Name a random animal. One word. | Otter | 
| In exactly two sentences, explain why th… | Sunlight contains all colors, and gas molecules in the atmosphere scatter shorter blue wav… | 
| Give one surprising fact about octopuses… | Octopuses have two-thirds of their neurons in their arms, allowing each arm to process inf… | 
| Pick a random city. One word. | Kyoto | 
| **Identical to sold ID** | – | 

**Billing and host** (prompt 1):

| Route | Response id | Prompt / completion tokens | Billed USD | 
|---|---|---|---|
| Venice e2ee-deepseek-v4-flash | `chatcmpl-f2768721-5ec6-4…` | 44 / 183 | 7.6267e-05 | 

**Billed prompt tokens** (same tokenizer and chat template give the same numbers):

| Route | BASE | +ZH − BASE | +CODE − BASE | 
|---|---|---|---|
| Venice e2ee-deepseek-v4-flash | 34 | 29 | 76 | 

**What the responses themselves say about the model** (8 of 8 responses):

The requested model 'deepseek-ai/DeepSeek-V4-Flash' is an alias of 'deepseek-ai/DeepSeek-V4.1-Flash-1017'; this response was generated by 'deepseek-ai/DeepSeek-V4.1-Flash-1017'. Update your integration to use the canonical model name. Send the 'x-no-aliasing' request header to reject aliased requests instead.


(8 responses: prompt 1, prompt 2, prompt 3, prompt 4, prompt 5, tokens BASE, tokens +ZH, tokens +CODE)

Run finished 2026-11-26T04:33:48Z.
