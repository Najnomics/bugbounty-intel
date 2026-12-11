# I Turned Claude into an Autonomous Bug Bounty Hunter with 124 Skills, 3 Hooks, and a Kali Container

- **Source URL:** https://medium.com/@badekanrohan/i-turned-claude-into-an-autonomous-bug-bounty-hunter-with-124-skills-3-hooks-and-a-kali-container-928ad2761322?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260728075317/https://medium.com/@badekanrohan/i-turned-claude-into-an-autonomous-bug-bounty-hunter-with-124-skills-3-hooks-and-a-kali-container-928ad2761322
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14625 (id 14625)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I Turned Claude into an Autonomous Bug Bounty Hunter with 124 Skills, 3 Hooks, and a Kali Container

## How I built a self-routing offensive security framework on top of Claude Code — and what 35,000 lines of hunting methodology actually buys you

*By Rohan Badekan*

*Part 1 of a 6-part series on building Aii-Aii Hunter. This post covers the overview and architecture. Later parts walk through building each layer yourself, with a companion open-source repo.*

There’s a moment every bug hunter knows. You’ve got a target, a fresh cup of coffee, and 200 subdomains staring back at you. Where do you even start? Which vulnerability class fits this stack? Did you already test that endpoint for IDOR, or was that a different asset?

The bottleneck was never the tools. `nuclei`, `sqlmap`, `ffuf`, `subfinder` — they've been free and excellent for years. The bottleneck is **orchestration**: knowing what to run, when, against what, and turning a wall of raw scanner output into a finding worth submitting.

So I built a framework that does the orchestration for me. It lives inside Claude Code, it has 124 skills, it auto-routes my prompts to the right methodology, it runs 110 pentest tools through a Kali container, and it refuses to let me test out of scope. I call it **Aii-Aii Hunter**.

Here’s how it works — and how you can build your own.

## The Problem with “Just Use AI for Pentesting”

Most people’s version of AI-assisted hacking is pasting a scanner output into a chatbot and asking “is this exploitable?” That’s using a Ferrari to drive to the mailbox.

The real leverage comes from three things working together:

1. **Codified methodology** — not “find XSS” but the actual step-by-step reasoning a senior hunter uses, including what *isn’t* a finding.
2. **Tool execution** — the AI needs to actually run `subfinder` and read the results, not just tell you to.
3. **Guardrails** — scope enforcement, validation gates, and evidence hygiene, so you don’t submit garbage or test someone else’s asset.

Aii-Aii Hunter is my attempt to wire all three into a single loop.

## The Architecture

At a high level, the system has four layers:

Let me walk through each.

## Layer 1: Skills — Methodology as Code

A “skill” in Claude Code is a markdown file with instructions the model loads on demand. Mine aren’t generic prompts — each one is distilled from real, publicly disclosed bug bounty reports.

Take the IDOR skill. It’s built from 26 public HackerOne reports. The SQLi skill is 680 lines. The prompt-injection skill is 1,521 lines. The whole library is **35,545 lines of methodology** — roughly a 400-page book of nothing but “here’s exactly how this vulnerability class works and how to prove it.”

The 54 hunting skills break down like this:

- **37 vulnerability classes** — XSS, SQLi, SSRF, IDOR, XXE, SSTI, CSRF, deserialization, race conditions, cache poisoning, HTTP smuggling, and every other OWASP category plus the exotic ones.
- **7 platform-specific** — Next.js, Spring Boot, Laravel, Node.js, ASP.NET, SharePoint, and one for “vibe-coded” AI-generated apps (a real and growing attack surface in 2026).
- **11 enterprise/infra** — Active Directory, Kubernetes, CI/CD pipelines, cloud IAM, VPN appliances, M365/Entra, Okta, VMware vCenter.
- **4 AI/LLM** — prompt injection, MCP server attacks, agentic AI security, and Burp-driven triage.

The magic ingredient in every skill is the **execution gate** — a section that tells the model what does *not* count. My file-upload skill opens with:

*Upload alone is NOT a finding. The uploaded file must EXECUTE or cause impact.*


That one line prevents more bad reports than any amount of clever payload generation. A framework that only knows how to *find* things drowns you in false positives. A framework that also knows what to *reject* is one you can actually trust.

*(Part 2 of this series builds a skill from scratch, using this exact pattern.)*

## Layer 2: Hooks — The Automation Loop

This is where it stops being a fancy prompt library and becomes a system.

Claude Code lets you register hooks that fire on lifecycle events. I run three:

## `UserPromptSubmit` → Auto-Routing

Every prompt I type gets intercepted by a Python hook that matches it against **102 regex patterns** in a `triggers.json` file. Type "test this login form for auth bypass" and it silently loads the `hunt-auth-bypass` skill before Claude even responds. No `/slash` command needed.

It’s intent-gated too. “Found an SSRF in that report” is a *statement* — it fires softly, as a suggestion. “Test for SSRF” is an *intent* — it fires hard, loading the full methodology as mandatory context. The difference is a verb within 64 characters of the keyword.

## `PreToolUse` → Scope Guard

This is the one that lets me sleep at night. Before any Kali or Burp tool actually runs, a hook extracts the target URL, checks it against the nearest `scope.json`, and **blocks the call if it's out of scope**. You physically cannot fat-finger a scan against production when you meant to hit the staging box.

## `PostToolUse` → Telemetry

Every tool call gets logged with a timestamp, the engagement name, and the tool category. Over time this becomes a map of what you actually use versus what you think you use.

Three hooks, one clean loop: **route the intent → guard the action → log the result.**

*(Part 3 walks through all three hooks with real, runnable code.)*

## Layer 3: The Kali Bridge

The skills describe *what* to do. The MCP (Model Context Protocol) servers let Claude actually *do* it.

I run a Kali Linux container (via Podman) exposing 110 pentest tools over MCP. When a skill says “run `subfinder`," Claude calls `subfinder(domain)` on the container, gets the results back, saves them to loot, and reasons over them — all without me touching a terminal.

A config file holds a translation table so the model always knows the mapping:

Skill instructsMCP call`subfinder -d TARGETsubfinder(domain)nuclei -l hostsnuclei_list(file)sqlmap -u URLsqli_scan(url)ffuf -u URL -w WLffuf(url, wordlist)`

There’s also a full `reconftw` pipeline for broad sweeps, a Burp Suite integration (18 tools for intercept/replay/Collaborator OOB), and Playwright for anything that needs a real headless browser.

*(Part 4 covers standing up the Kali container and wiring the MCP bridge yourself.)*

## Layer 4: The Engagement Flow

Put it all together and a hunt looks like this:

```
/engage-scope acme      → interactive setup, scope.json
/web2-recon             → subfinder → dnsx → httpx →
                          katana → waymore → gf
[hunt skills fire       → auto-routed as you describe
 automatically]           what you're seeing]
/triage-validation      → 7-Question Gate kills weak findings
/evidence-hygiene       → redact cookies & PII
/report-writing         → CVSS 3.1, impact-first, PoC
```
There’s even an autopilot mode that runs the whole loop autonomously with configurable paranoia levels (`--paranoid`, `--normal`, `--yolo`) and checkpoints where it pauses for human sign-off.

Recently I added a static analysis layer too: a Claude-native SAST engine that reviews source code across 10 vulnerability categories, and a correlation engine that maps static findings against runtime (DAST) results. A bug that shows up in *both* the code and the live app gets flagged CONFIRMED — the highest-confidence finding you can have.

*(Part 5 walks the full pipeline end-to-end on one example engagement.)*

## The Validation Discipline

The part I’m proudest of isn’t the attack surface — it’s the brakes.

Before anything gets written up, it passes a **7-Question Gate**:

1. Is it reproducible?
2. Is it in scope?
3. Does it have real impact?
4. Is it new/unique?
5. Is it OOB-confirmed (if blind)?
6. Is it off the always-rejected list?
7. Can you write the PoC *right now*?

One “no” and the finding dies. This is the difference between a hunter with a 90% signal-to-noise ratio and one who gets banned from programs for spamming self-XSS reports.

*(Part 6 covers the full validation discipline, including evidence hygiene.)*

## What It Cost, What It Bought

Building this took weeks of consolidating disclosed reports, writing skills, tuning the trigger regexes, and debugging hooks. The current state:

- **124 skills**, 35,545 lines of methodology
- **3 hooks**, all wired and firing
- **102 trigger patterns** covering every hunt skill
- **110 Kali tools + 18 Burp tools** on tap
- **loot accumulating from active engagements**

What it bought me is **flow**. I describe what I’m looking at in plain English, the right methodology loads itself, the tools run themselves, and out-of-scope mistakes are impossible. I spend my attention on the interesting 5% — the logic bugs, the chains, the “wait, that shouldn’t work” moments — instead of the mechanical 95%.

## Should You Build One?

If you hunt regularly, yes — and you don’t need my exact setup. The pattern generalizes:

1. **Codify your methodology** into loadable skills. Start with your three best vulnerability classes.
2. **Add one hook** — auto-routing is the highest-leverage single addition.
3. **Bridge your tools** via MCP so the AI executes instead of advises.
4. **Build the brakes first.** A validation gate matters more than any payload.

The tools were never the hard part. Orchestration was. And orchestration is exactly what an AI framework is good at.

The rest of this series builds the whole thing with you, step by step, with a companion open-source repo (`aii-aii-hunter`) containing skeleton skills, all three hooks, and an example scope config — genericized so you can drop in your own targets and tools.

*Built on Claude Code with a Podman-hosted Kali MCP server. All testing is performed against authorized targets under active bug bounty scope or signed engagement letters. The framework enforces scope programmatically — but you’re still responsible for staying legal and ethical.*
