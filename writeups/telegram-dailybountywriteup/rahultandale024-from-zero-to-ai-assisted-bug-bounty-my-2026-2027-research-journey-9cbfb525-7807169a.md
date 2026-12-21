# From Zero to AI-Assisted Bug Bounty

- **Source URL:** https://medium.com/@rahultandale024/from-zero-to-ai-assisted-bug-bounty-my-2026-2027-research-journey-9cbfb5255389
- **Fetched from:** https://medium.com/feed/@rahultandale024
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15055 (id 15055)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*A first-hand log of installing local LLMs on a 16 GB MacBook Air, wrestling with numasec, comparing agents, and building a zero-cost-to-low-cost IDOR testing workflow — written for newcomers who are learning AI for cybersecurity.*

### Why I Wrote This

I did not start with a plan. I started with a question: “Can I run a local LLM on my MacBook Air M2 and use it for IDOR bug bounty at zero cost?”

What followed was two parallel chat threads:

1. The main thread — my actual research journey: target selection, local LLM setup, tool installation, agent comparison, bug bounty strategy.
2. The side thread — every time I hit an error or a silly doubt, I asked a second chat: “pip not found”, “how to check RAM/CPU/GPU”, “can I use Qwen3 as Claude Code’s brain?”, “how much can $5 of free credit test?”

This article reconstructs both threads time-wise, with the errors, the detours, and the lessons. If you’re a newcomer learning AI for cybersecurity, this is the map I wish I had.

### Part 1 — The Main Thread: My Research Journey, Node by Node

### Node 1: The IDOR Hunting Walkthrough (2027 Reality Check)

The main thread opened with a long walkthrough of how someone would find their first IDOR in 2027. The key ideas:

- IDOR = missing authorization check. Every authenticated HTTP request must identify the user; if the app lets you swap your user ID for someone else’s and still return their private data, that’s the bug.
- Target selection is the hardest part. The walkthrough used the Aon program on Hacker One (258 scope domains, no bounties — good for a first bug), an AI assistant (Claude) with MCP servers (Hacker One, Arsenal Framework, [Arsenal.io](https://arsenal.io/) scanner), and a browser extension capturing traffic.
- The AI failed twice. It confidently recommended a login portal and www.cocubes.com as great IDOR targets. Both were wrong: the login portal had no functionality after login, and cocubes had no visible registration despite the AI claiming "ungated self-registration."
- The human corrected it. “You told me both were right — I spent 30 minutes creating accounts. Why should I trust you again?”
- AI course-correction produced hosted.weblate.org (good but Hacker One intake "taking a break") and my.stripo.email (less mature app, backup).
- Human picked Smartsheet in 5 minutes while the AI had spent \~2 hours.

The one thing the AI got right: Smartsheet has a signal requirement for reports (only 3 trial reports for beginners) and automated scanning restrictions — a rule the human missed. “Great job finding that submit gate. This highlights the value of where AI fits in bug bounty hunting. I probably should have been more involved instead of putting everything to you.”

Recurring AI failure pattern:

1. Hallucinating good targets with high confidence.
2. Not looking deep enough (registration not actually visible).
3. “You’re right to push back” — repeated apology pattern.
4. Model behavior changing over time (Opus “getting worse”).
5. Human having to manually verify scope and registration.

Lesson for newcomers: Use AI for unstructured → structured data (scope parsing, rule extraction, pattern grouping), not for “being a hacker.” Always manually verify AI’s target claims before investing time.

### Node 2: The Real Question — Local LLM on a MacBook Air M2

After the walkthrough, I asked the practical question:

*“I have Mac Air M2. I want to run local LLM. Which are best? Purpose: test IDOR vulnerability locally, zero cost. I can keep on my Mac for 12 hours. How many tokens will I get? What is speed of hunting, compared to paid GPT/Claude/Gemini?”*

The answer that shaped everything:

- Best local model for 16 GB RAM: Qwen3:8B (or Qwen3:14B if memory permits). It can only serve as a screening assistant — it cannot replace paid cloud models for deep vulnerability validation.
- Speed reference (M2 16 GB): Qwen3:4B ≈ 28 tk/s; Qwen3.5:4B ≈ 13 tk/s; Qwen3.5:9B (4-bit) ≈ 0.3 tk/s (unusable).
- No “token quota” locally — generate as many tokens as you want, limited only by time and hardware. A 500-token analysis takes \~18 seconds at 28 tk/s; 100 endpoints ≈ 30–60 minutes.
- Gap vs paid models: Local Qwen3:8B is weak at complex reasoning, medium at tool calling, cannot reliably confirm IDOR, \~40K context vs 100K+. Paid GPT/Claude can analyze response differences and determine impact.
- Key evidence: Security agents like HERETIC (local qwen2.5:7b, \~0% false positive via deterministic replay) and numasec (96% recall on Juice Shop, 100% on DVWA, Ollama local mode, $0) use LLM for planning but deterministic engines for verification.

Bottom line: Local LLM is a zero-cost, 24/7 online screening assistant, not a replacement for deep reasoning.

My Mac configuration (verified via terminal):

FieldValueModelMacBook Air (Mac14,2)ChipApple M2CPU8 cores (4 performance + 4 efficiency)RAM16 GBGPUApple M2 integrated, 8 cores, Metal 3Display2560×1664 RetinaDisk245.1 GB total, \~69.6 GB free (container)System Firmware11881.81.4

*⚠️ My serial number, Hardware UUID, and UDID are sensitive — I’ve redacted them here. Don’t share that system\_profiler SPHardwareDataType output publicly.*

### Node 3: The Installation Journey (and Every Error)

Step 1 — Install Ollama. I used Homebrew (brew install ollama), then verified with ollama --version and curl [http://localhost:11434/api/version.](http://localhost:11434/api/version.)

Step 2 — Pull Qwen3:8B.

bash

ollama pull qwen3:8b

# 5.2 GB download, verified sha256, success

ollama list

# qwen3:8b 500a1f067a9f 5.2 GB

Step 3 — Install numasec. This is where the errors began.

ErrorCauseFixpip: command not foundmacOS system Python has no pip in PATHbrew install python + fix .zshrc PATHnpm: command not foundNode.js not installedbrew install nodepip install numasec failsnumasec migrated to npm (pure TypeScript); PyPI page is outdatednpm install -g numasecWrong .zshrc pathI wrote python@3.14 but installed 3.15brew --prefix python@3.15, then correct the PATH linezsh: command not found: #I pasted Chinese comments as commandsHarmless; comments aren't shell commands

The pip PATH fix that finally worked:

bash

\# Remove the wrong 3.14 line

sed -i '' '/python@3.14/d' \~/.zshrc

# Add the correct 3.15 path

echo 'export PATH="/opt/homebrew/opt/python@3.15/libexec/bin:$PATH"' >> \~/.zshrc

source \~/.zshrc

which pip && pip --version

Step 4 — Connect numasec to local Ollama. This was the most frustrating part. The TUI’s “Connect a provider” list only showed cloud providers and “Other” — no “Local Ollama” option.

What finally worked:

bash

numasec -m ollama/qwen3:8b

The -m, --model flag accepts provider/model format. Inside the TUI, /models is the command to switch provider/model. If neither works, select "Other" and manually enter:

- API address: [http://localhost:11434](http://localhost:11434)
- Model name: qwen3:8b
- API key: blank or any placeholder

Verify Ollama is running before blaming numasec:

bash

curl http://localhost:11434/api/tags

# Should return qwen3:8b in the list

Step 5 — Test the model. Two ways:

bash

\# Terminal chat

ollama run qwen3:8b

# Or disable thinking mode for faster answers

ollama run qwen3:8b --think=false

For a ChatGPT-like desktop feel: the Ollama desktop app, or Chatbox (select Ollama as provider, pick qwen3:8b).

Lesson: numasec’s own documentation says “Ollama detected automatically if running locally (free)” — but the TUI entry point is hidden. The -m ollama/qwen3:8b flag bypasses the menu entirely.

### Node 4: Can Qwen3 Be the “Brain” for Claude Code / OpenCode?

I asked: *“Can I use Llama Qwen3 8B as Claude Code — open tap search site, edit file, send mail, create folder? If yes, how?”*

Answer: Yes, with conditions. Ollama (v0.14+) natively provides an Anthropic-compatible API, so Claude Code can connect directly:

bash

\# Terminal 1

ollama serve

ollama pull qwen3:8b

\# Terminal 2

ANTHROPIC\_AUTH\_TOKEN=ollama \

ANTHROPIC\_BASE\_URL=http://localhost:11434 \

ANTHROPIC\_API\_KEY="" \

claude --model qwen3:8b

Key limitation: Claude Code sends \~18,000–26,000 tokens of system prompts and tool schemas per request. Qwen3:8B’s context window is limited — larger projects may trigger context truncation.

OpenCode is the smoother path (more explicit local-model support, looser context requirements, recommended 64K+):

json

// \~/.config/opencode/opencode.json

{

"provider": {

"ollama": {

"npm": "@ai-sdk/openai-compatible",

"name": "Ollama",

"options": { "baseURL": "http://localhost:11434/v1" },

"models": { "qwen3:8b": { "name": "qwen3:8b" } }

}

}

}

Then run opencode.

Web search and email don’t come built-in — they need MCP servers or plugins (OpenCode has web fetch; Gmail needs Janito4 or Synapse AI via MCP).

Realistic capability table:

CapabilityQwen3:8B + Claude Code/OpenCodePaid Claude/GPTFile editing✅ Can do, less stable✅ StableWeb search⚠️ Needs tools/MCP✅ Built-inEmail sending⚠️ Needs third-party tools✅ Built-inLong task stability❌ Prone to drift/loops✅ ReliableSpeedSlow (\~28 tk/s)FastCost$0Paid

### Node 5: What Skills/Connectors/Plugins for IDOR Bug Bounty?

This was the pivotal node. Local Qwen3:8B can be used for IDOR bounty hunting, but it needs specialized security agents or Burp Suite plugins — it cannot “find vulnerabilities” on its own.

Top two recommendations for my setup:

1\. poc-harness (most recommended — built specifically for IDOR)

- Autonomous bug bounty agent designed for local Ollama; IDOR/BOLA as core target.
- Defaults to local Ollama (zero cost), tested with qwen35-9b-256k, includes a differential response engine that strips timestamps/tokens before comparing two accounts' responses — distinguishes real per-user IDOR from "public data."
- Usage: poch init → poch doctor → automatically creates two test accounts via [mail.tm](https://mail.tm/) disposable email. All operations limited to authorized scope.

2\. AutorizePro (Burp Suite plugin + Ollama AI analysis)

- If you already use Burp Suite, this is the most hassle-free. Connects to Ollama for AI analysis, reducing false positives from \~95% to \~5%.
- Config: in the plugin’s AI settings, URL http://localhost:11434/v1/chat/completions, key blank, model qwen3:8b.
- You browse the target manually in Burp; the plugin injects auth headers and compares responses. The AI module only analyzes “suspicious but uncertain” responses.

Other available tools:

ToolTypeIDOROllamaNotesAIRecon + CaidoAgent + Proxy✅✅Needs Dockerpentester-mcpMCP Server✅✅80 tools, needs scope configautopentest-aiMCP Server✅✅Needs Docker + Claude Code CLIBurp-Ollama-PentesterBurp Plugin✅✅Uses xploiter/pentester:v2, not qwenclaude-bug-bountyClaude Code Skill✅❌Reference for methodology

What I needed to prepare: Ollama running (ollama serve), pick one tool (poc-harness for IDOR-specific, AutorizePro if using Burp), two test accounts (A and B), and a scope guard.

Realistic expectation: Qwen3:8B is a “screening and preliminary judgment” engine, not “autonomous discovery.” poc-harness’s philosophy is AI plans, deterministic replay verifies — so even weak local reasoning can still produce reliable verification.

### Node 6: The Model Zoo — Free vs Paid, Local vs Cloud

I asked about the models shown in my Ollama list: glm-5.3-flash:cloud, kimi-k3.1-pro:cloud, deepseek-v4.1-flash:cloud, plus local qwen3.5:4b, gemma4:12b, qwen3.8:27b, qwen3:8b.

Key distinction: Models with :cloud suffix are paid cloud models billed per token via Ollama account. Without suffix are free local models running on my M2.

Paid cloud:

- glm-5.3-flash:cloud — $0.15/M input, $0.50/M output. 320B total / 18B activated, 1M context, native multimodal. Cheap, strong coding/agent.
- kimi-k3.1-pro:cloud — $2/M input, $10/M output. 2.81T params / 104B activated. Most expensive; cannot run locally.
- deepseek-v4.1-flash:cloud — $0.30/M input, $1.20/M output. 763B params, 1M context, open model, positioned for coding/agent.

Free local (run on M2):

- qwen3.5:4b — 4B, very fast, Apache 2.0, 262K context, vision. High hallucination (80%), weak math.
- gemma4:12b — 12B, balanced, strong browser-agent tasks (269/272 steps), \~8.6 GB loaded. Slower on 16 GB.
- qwen3.8:27b — 27B, strongest (SWE-bench Pro 61.7, close to Opus 4.6 Max 53.4), multimodal. 4-bit ≈ 14 GB — very tight on 16 GB, "deep thinking" extremely slow.
- qwen3:8b — 8.2B, best balance (Q4\_K\_M \~6 GB, 20+ tok/s), Apache 2.0, 128K context, strongest hallucination resistance (only model that correctly identified fictional research). Thinking mode slows 2–3x.

One-sentence recommendation: Use local qwen3:8b for "screening," deepseek-v4.1-flash:cloud (\~$0.10 per scan) for "reasoning," Claude/GPT for "confirming high-value findings."

### Node 7: The Cost Ladder — From $0 to Top-Tier

TierOptionPricePositioning0qwen3:8b local$024/7 preliminary screening, endpoint classification1deepseek-v4.1-flash:cloud or glm-5.3-flash:cloud$0.30/M in, $1.20/M out (DeepSeek); $0.15/M in, $0.50/M out (GLM)Daily screening + moderate reasoning (\~$0.05–$0.20 per IDOR scan)2qwen3.8:27b (cloud) or kimi-k3.1-pro:cloud$0.50/M in, $3/M out (Qwen); $2/M in, $10/M out (Kimi)Stronger tool-calling stability, longer context3Claude Opus 4.6, GPT-5.5$5/M in, $25–$30/M outFinal report writing, complex exploit chain reasoning ($0.50–$2+ per deep analysis)

Technical terms explained (for IDOR context):

- Parameters — model size. 8B = 8 billion. Larger isn’t always better — 27B on 16 GB is slow or OOM.
- Active parameters (MoE) — only part of the parameters activated per inference. DeepSeek V4.1 Flash has 763B total but only a fraction active.
- Context window — how many tokens the model “remembers.” Qwen3:8B 128K; Qwen3.5:4B 256K; Claude Opus 4.6 1M (beta).
- Quantization — compressing weights to low precision. Qwen3:8b Q4\_K\_M ≈ 5–6 GB. Q4 is the sweet spot.
- Token — billing/processing unit. \~0.75 English words. Output usually 3–10x more expensive than input.
- Thinking mode — internal reasoning before answering, consumes extra tokens. Disable for IDOR preliminary screening (slow and expensive for simple classification).

### Node 8: The $5 Free Credit Experiment

I asked: *“With Vercel AI Gateway’s $5 free credit, how many endpoints can I test?”*

Answer: roughly 50–200 endpoints for simple IDOR request/response analysis; single digits if you use an Agent to deeply analyze each request.

Token budget per IDOR request:

ItemTokensRequest (URL, headers, body)\~200–500Response (status, headers, body)\~500–2,000System prompt\~200–500Model output\~100–300Total\~1,000–3,300 (mid \~2,000)

DeepSeek V4.1 Flash pricing (off-peak): $0.15/M input, $0.60/M output.

- Per request: 1,800 in + 200 out ≈ $0.00039
- $5 ÷ $0.00039 ≈ 12,800 requests theoretical

Realistic scenarios:

UsageTokens/req$5 tests (off-peak)$5 tests (peak)Simple JSON API, batch\~1,000\~25,000\~12,500Regular GET/POST\~2,000\~12,800\~6,400Large HTML response\~5,000\~5,100\~2,500Agent deep analysis\~100,000+\<100\<50

Caveats: Free Tier rate limits (429 errors); model availability (must be in Vercel’s free-tier list); real response sizes vary hugely. Test 2–3 requests first to see actual consumption before batching.

How to activate Vercel’s $5 free credit:

1. Register at [vercel.com](https://vercel.com/) (GitHub signup works).
2. Dashboard → AI Gateway → API Keys → create key (AI\_GATEWAY\_API\_KEY).
3. Model ID: deepseek/deepseek-v4.1-flash (or -1017, -1214, -1017-ultrafast).
4. In numasec: export AI\_GATEWAY\_API\_KEY="..." then select Vercel AI Gateway, or use OpenAI-compatible base URL [https://api.vercel.ai/v1.](https://api.vercel.ai/v1.)
5. Verify credit decreases in dashboard. Don’t top up — purchasing credits upgrades you to paid tier and the monthly $5 no longer applies.

### Node 9: Open Weight vs Open Source

I asked: *“Open weight vs open source — what’s the difference, examples, which do people prefer?”*

Core distinction:

DimensionOpen WeightOpen Source (OSI)What you getWeightsWeights + training data + training codeRun/fine-tune✅✅Audit training data❌ Usually no✅Fully reproduce training❌✅StatusMainstream “open source” modelsVery few

Open weight examples: Llama (3.1, 4), DeepSeek (V3.2, V4.1 Flash), Qwen (2.5, 3), Kimi (K3, K3.1 Pro), GLM (5.3).

Truly open source (rare): K2-Horizon (LLM360 definition, full training history/checkpoints/code), OLMo (AllenAI).

Which do people prefer? Open weight dominates. OpenRouter data: top 50 models by weekly token usage — open weight rose from 35.1% (Jan 2026) to 77.5% (Jul 2026), stayed above two-thirds in September. Reasons: cost (4–5x cheaper), control (run on own hardware, fine-tune, data stays in), narrowing performance gap (coding gap \~3% by some measures).

The imbalance: Open models are 20% of token usage but only 4% of revenue.

### Node 10: What Hardware Do the Big Models Need?

I asked: *“If I want to run these models locally, how much RAM/ROM/CPU/GPU?”*

Answer: basically none of them can run on my 16 GB MacBook Air except the 8B tier.

ModelTotal ParamsMin Memory (4-bit)Runs on 16 GB?Llama 3.1 8B8B\~6 GB✅Llama 4 Scout17B MoE\~60 GB❌DeepSeek V3.2685B\~415 GB❌DeepSeek V4.1 Flash763B\~458 GB❌Qwen 3 8B8B\~6 GB✅ (already installed)Qwen 3 32B32B\~23 GB❌Kimi K3.1 Pro2.8T\~1.56 TB❌GLM-5.3744B\~239 GB (2-bit)❌

Key reason: MoE models don’t save memory — all expert weights must reside in memory. My device’s realistic model ceiling is \~10–12 GB (system + apps take the rest).

Conclusion: Qwen3:8B and Llama 3.1 8B are the practical upper limit on my MacBook Air. To run GLM-5.3 (2-bit) you need 256 GB+ unified memory (Mac Studio); Kimi K3 needs 1.56 TB disk + multi-GPU node.

### Node 11: DeepSeek V4.1 Flash vs Opus/Fable/Sonnet

I asked: *“Can I run DeepSeek V4.1 Flash locally? Can it replace Opus/Fable/Sonnet in Codex or Claude Code? Compare technically.”*

Locally: №552B MoE (8B activated input / 16B output), 4-bit weights ≈ 276 GB. Only API.

Can it replace Opus/Fable/Sonnet? Yes, with limitations. DeepSeek provides Anthropic API and OpenAI Responses API compatibility:

text

claude-opus\*  → mapped to deepseek-v4-pro

claude-sonnet\* / claude-haiku\* → mapped to deepseek-flash

So in Claude Code, selecting Sonnet actually calls DeepSeek Flash; selecting Opus calls DeepSeek V4 Pro. To use V4.1 Flash explicitly, specify deepseek-flash in config.

Technical comparison:

DimensionDeepSeek V4.1 FlashClaude Sonnet 5.5Claude Opus 5.5Claude Fable 5.2Total params552B MoENot disclosedNot disclosedNot disclosedActivated8B in / 16B out — — — Context1M1M1M1MMax output384K128K128K128KInput /MTok$0.30 peak / $0.15 off-peak$2$4$8Output /MTok\~$0.21$10$20$40Coding (Respan)47.972.275.377.7Agent (Respan)76.5 — — 85.0Reasoning (Respan)61.2 — — 90.5Overall (Respan)59.3 (#24)72.2 (#8)75.3 (#5)81.9 (#1)

Conclusions: Performance gap is clear (coding 47.9 vs 77.7 — \~30 points). Cost advantage is enormous (6–27x cheaper). Agent score 76.5 approaches Fable’s 85.0 — with 1M context and low price, suitable for long-running high-volume agent tasks. Routine coding/agent work: reasonable Sonnet replacement. Top-tier reasoning/complex debugging: Opus/Fable still better.

### Node 12: The Agent Zoo — Claude Code, Codex, Hermes, Command Code, OpenClaw, fx, OpenCode

I asked: *“Explain all basics. Is OpenCode free? What’s the difference between these agents? Where is each good?”*

OpenCode is free and open source (MIT), but model calls cost money unless you use its time-limited free models (DeepSeek V4.1 Flash Free is explicitly listed).

Agent comparison:

AgentTypeCore StrengthSuitable ForLicenseClaude CodeCoding agent (Anthropic)Single-dev repo workspace, parallel sessions, subagents, pluginsDeep work in one repo: read, edit, diff, test, review, mergeProprietaryCodexCoding agent / command center (OpenAI)Worktrees, cloud envs, PR throughput, supervising many agents across reposRunning N supervised agents in parallelApache-2.0HermesMulti-channel coding agent (Nous)S-tier TGK; self-improving skill loop; 69 tools; Telegram/Discord/SlackAgent on VPS, chat via Telegram, self-improving skillsMITCommand CodeCoding agentLearns your coding taste: imports Claude/Codex/Cursor sessions, writes taste.mdHarness absorbs and replays your coding preferencesNot statedOpenClawChannel gateway (not coding agent)Self-hosted, connects WhatsApp/Telegram/Slack/iMessage; one gateway all channelsMessage AI from phone, data stays on your machineMITfxTerminal AI agentVercel account login, Token Pass credit by defaultAlready in Vercel ecosystem, quick experienceNot statedOpenCodeCoding agent (community)MIT, 155k+ stars, client/server, multi-provider, 13.6% survey shareFree tool + switch between multiple LLMsMIT

Where each is good: Claude Code → deep single-repo work. Codex → multi-agent command center. Hermes → multi-channel + self-improvement (24/7 on VPS). Command Code → learns your taste. OpenClaw → channel gateway (doesn’t write code). fx → Vercel ecosystem entry. OpenCode → free, open-source, multi-model.

My scenario (OpenCode + DeepSeek V4.1 Flash): Feasible and possibly free (limited-time free model, zero-retention). If free model expires, connect Vercel AI Gateway with $5 credit.

Reminder: OpenCode is a coding agent, not a general chat tool. TGK ranking C-tier — experience may not be as smooth as Claude Code/Codex.

### Node 13: The Final Path — Bug Bounty Strategy

I asked: *“My main agenda is bug bounty — complete manual doesn’t make sense now, it saves 70% time, reduces noise. I want to use this like Burp Suite fuzzing/scanning. Give me my next best path. I’ll test on DVWA, BWVA, PortSwigger Labs first, then move to real VDP targets.”*

The answer:

*Use an AI agent as the “hands,” DeepSeek V4.1 Flash as the “brain,” and Burp Suite as the “eyes.” But accept: AI agents accelerate “known vulnerability pattern matching” and “repetitive fuzzing” — they cannot replace your judgment. Submitting unverified AI output is “AI slop” and will get your account banned.*

Phase One (1–2 weeks): Build the “Agent + Burp” closed loop.

- BurpMCP-Ultra — Burp Suite extension exposing 150 tools (proxy history, fuzzing, scanning, IDOR testing) via MCP to AI agents like Claude Code.
- Lab process: install in Burp Pro → connect OpenCode/Claude Code → send an IDOR test request to Repeater → tell agent: “Read the last request in proxy history, analyze whether id has IDOR risk, generate 5 variant payloads and send via Burp's fuzzer." You review, confirm real vs false positive.

Phase Two (2–4 weeks): Introduce “evidence-based” agents.

- AutoPentest-AI — MCP server based on OWASP WSTG + PortSwigger techniques; role-specialized agents (Scout, Analyzer, Exploiter, Reporter); every finding must have reproducible evidence; 31 PortSwigger attack technique guides auto-loaded before testing each vuln class.
- Learn from Synack’s Sara: establish baseline response times, inject pg\_sleep, distinguish real delays from network noise; false positives → increase sleep and retry. This is the "evidence-based" workflow.

Phase Three: DeepSeek V4.1 Flash positioning.

- In a 22-model/108-vuln benchmark: V4.1 Flash found 23.67 vulns/run at $0.29. Claude Mythos 5.2 found 68 but cost \~34x more.
- Use V4.1 Flash for large-scale, low-cost preliminary screening (batch proxy history, generate payload variants, triage low-complexity IDOR/reflected XSS). Use stronger models or manual verification for deep confirmation.

Agent comparison for bug bounty:

Agent/FrameworkGood ForFit for Bug BountyOpenCode + DeepSeek V4.1 FlashLow-cost, open-source, any modelPreliminary screening, cheapest “first pass”Claude Code + BurpMCP-UltraDrive Burp’s 150 tools via MCPOperate Burp, fuzz, read proxy historyAutoPentest-AIEvidence-based WSTG, role agents, 31 guidesStructured lab practice; learn verificationPentestAgent / Strix / ShannonOpen-source autonomous pentest frameworksReference architecturesLocalHarnessLocal LLM agent runtime, Ollama, permission gatesIf running locally; Qwen3:8B limited

Bug bounty red lines (avoid “AI slop”):

- Bugcrowd has started cracking down on AI slop. The curl project’s paid HackerOne bounty had \<5% confirmed vulnerability rate and ended the program.
- Slop = AI-generated reports that look legitimate but lack reproducible PoC, evidence, human verification.
- Rules: Every AI-flagged finding must be manually reproduced. Reports must include a working PoC. Be transparent about AI assistance (Bugcrowd’s guidance: validate end-to-end, provide working PoC, honestly explain where AI helped).

Weekly workflow:

- Mon–Tue: DeepSeek V4.1 Flash + BurpMCP-Ultra batch-analyzes last week’s proxy history, flags suspicious endpoints, generates payload variants.
- Wed–Thu: Manually verify flagged points; use AutoPentest-AI’s evidence-based process to confirm real vulnerabilities.
- Fri: Write reports. Only submit findings you’ve personally reproduced.

### Part 2 — The Side Thread: Every Error and Silly Doubt

This thread was my “helpdesk” — every error, every “how do I…”, every comparison question while the main task was running.

### Error & Doubt Log (Chronological)

1. “pip not found on Mac” — Cause: macOS system Python has no pip in PATH; also numasec migrated to npm. Fix: brew install node → npm install -g numasec. Or python3 -m ensurepip --upgrade.
2. “npm: command not found” — Cause: Node.js not installed. Fix: brew install node (or nvm: curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh | bash).
3. “pip: command not found” after brew reinstall python@3.15 — Cause: I wrote python@3.14 in .zshrc but installed 3.15. Fix: sed -i '' '/python@3.14/d' \~/.zshrc, then add export PATH="/opt/homebrew/opt/python@3.15/libexec/bin:$PATH", source \~/.zshrc.
4. “numasec doesn’t show Ollama option” — Cause: TUI “Connect a provider” list only shows cloud providers + “Other”; local Ollama is auto-detected but hidden. Fix: numasec -m ollama/qwen3:8b, or /models in TUI, or "Other" with http://localhost:11434 + qwen3:8b.
5. “How to check RAM/CPU/GPU/cores on Mac?” — Commands:

- sysctl -n hw.memsize → RAM bytes (÷ 1073741824 = GB)
- sysctl -n machdep.cpu.brand\_string → CPU model
- sysctl -n hw.physicalcpu / hw.logicalcpu → cores
- system\_profiler SPDisplaysDataType → GPU (Chipset Model, Total Number of Cores)
- system\_profiler SPHardwareDataType → full overview incl. firmware
- Zsh error: zsh: command not found: # — I pasted Chinese comments; # isn't a command. Harmless.

1. “How much disk space remaining?” — df -h / (root, \~65 GiB avail), df -h /System/Volumes/Data (real data volume), diskutil info / (container free \~69.6 GB). On APFS, root is a read-only snapshot; container free space is the true figure.
2. “How to make my terminal look like a Linux ethical hacker?” — Quick: Terminal → Profiles → dark theme + green-on-black + Menlo/Monaco. Full: iTerm2 + Nerd Font + Oh My Zsh + Powerlevel10k + zsh-syntax-highlighting + zsh-autosuggestions. One-click: linuxify-color or macos-terminal-setup. Font must be a Nerd Font or icons render as squares.
3. “Compare Qwen3:8B with industry top 10 models” — Qwen3:8B (8.19B dense, Q4 ≈ 5.2 GB) is “strongest among 8B models” but not in the same tier as the top 10 frontier (mostly hundreds of billions MoE or closed commercial). BenchLM Dec 2026 top 10: GPT-6.3 Astra (94.2), Claude Fable 5.2 (93.3), Gemini 4 Neon (92.4), … GPT-6.1 Terra (80.7). Qwen3:8B’s value: local, free, privacy, “usable” — different use-case dimension.
4. “How to test model with basic math question — terminal or desktop app?” — ollama run qwen3:8b (interactive, >>> prompt); --think=false to disable thinking; /bye to exit. Desktop: Ollama app or Chatbox (select Ollama provider → qwen3:8b).
5. “How to run DeepSeek V4.1 Flash via Vercel API? Explain Claude Code, Codex, Hermes, Command Code, OpenClaw, fx.” — One API key, one model ID, works across agents. npx vercel ai-gateway setup auto-configures Claude Code, Codex, Hermes, OpenClaw, fx; Command Code needs manual \~/.commandcode/providers.json. Model ID: deepseek/deepseek-v4.1-flash-1017. Free credit only for free-tier eligible models.
6. “DeepSeek V4.1 Flash with OpenCode — is OpenCode free? Differences between agents?” — OpenCode MIT, free tool; models cost money unless using time-limited free models (DeepSeek V4.1 Flash Free listed). Agent comparison table (see Node 12 above).
7. “Can Qwen3 send mail, edit file, create folder?” — Qwen3 only outputs text; needs an Agent framework. ollama-agent-harness (npm, browser UI at 127.0.0.1:4000, tools: file\_write, file\_edit, email\_send via SMTP, run\_bash). Alternatives: Lydia CLI, Pengy, OpenClaw + Email Manager skill. Email needs SMTP config (Gmail App Password).
8. “How much can $5 Vercel credit test?” — \~50–200 endpoints simple analysis; \~12,800 requests theoretical off-peak; agent deep analysis \<100. See Node 8 for full math.

### What I Learned (For Newcomers)

### About AI for cybersecurity

1. AI is a data converter, not a hacker. Its strength is unstructured → structured (scope parsing, rule extraction, pattern grouping). Its weakness is confident hallucination about targets and vulnerabilities.
2. Always verify AI’s target claims manually. The main thread wasted \~30 minutes on two wrong targets because it trusted the AI’s confident recommendation.
3. AI + human > either alone. The AI caught Smartsheet’s signal gate and automated-scanning restriction that the human missed. The human caught the wrong targets the AI missed.
4. Local LLM is a screening assistant, not a replacement. Qwen3:8B at \~28 tk/s is for 24/7 batch endpoint classification; complex reasoning needs cloud models.
5. Deterministic verification beats LLM judgment. Tools like HERETIC (0% false positive via replay) and poc-harness (differential response engine) verify with code, not LLM opinion.
6. “AI slop” will get you banned. Bugcrowd cracks down; curl’s program ended at \<5% confirmed rate. Every finding must be manually reproduced with a working PoC; be transparent about AI assistance.

### About the tooling

- Ollama + Qwen3:8B is the practical ceiling for 16 GB MacBook Air. Bigger models (DeepSeek 763B, Kimi 2.8T, GLM 744B) need 239 GB–1.56 TB — cloud only.
- numasec’s TUI hides local Ollama — use -m ollama/qwen3:8b or "Other" with [http://localhost:11434.](http://localhost:11434.)
- pip vs npm confusion — numasec migrated to npm; fix pip PATH only if you need Python tools.
- The $5 Vercel credit is real but limited: \~50–200 simple endpoint analyses, or \~12,800 requests theoretical off-peak. Test 2–3 first; don’t top up (upgrades to paid tier).
- Agent landscape: Claude Code (deep single repo), Codex (multi-agent command center), Hermes (multi-channel + self-improvement), OpenCode (free, multi-model, MIT), OpenClaw (channel gateway, not coding agent), fx (Vercel entry).

### About the bug bounty path

- Phase 1: BurpMCP-Ultra + OpenCode/Claude Code on DVWA/PortSwigger — learn to drive Burp via MCP.
- Phase 2: AutoPentest-AI — learn evidence-based verification (reproducible PoC, no finding without proof).
- Phase 3: DeepSeek V4.1 Flash for cheap first-pass screening; stronger models/manual for confirmation.
- Weekly rhythm: Mon–Tue AI batch triage → Wed–Thu manual verification → Fri report writing (only personally reproduced findings).
- Target selection is the hardest part. A single good target (e.g., Smartsheet with 341 endpoints) can sustain months of testing. Use AI for the search, verify manually before committing.

### Final Note

This journey started with “can I run a local LLM on my Mac for zero-cost IDOR testing?” and ended with a full workflow: local Qwen3:8B for screening, DeepSeek V4.1 Flash via Vercel’s $5 credit for reasoning, BurpMCP-Ultra for hands, AutoPentest-AI for evidence, and a human-in-the-loop rule that no finding ships without manual reproduction.

If you’re a newcomer: start with the labs (DVWA, PortSwigger), build trust in your agent’s output quality, and never submit AI slop. The 70% time savings are real — but only if the remaining 30% (verification, judgment, reporting) stays in your hands.
