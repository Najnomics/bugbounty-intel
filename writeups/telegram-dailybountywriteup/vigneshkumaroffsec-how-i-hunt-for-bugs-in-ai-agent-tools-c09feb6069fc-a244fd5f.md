# How I Hunt for Bugs in AI Agent Tools

- **Source URL:** https://medium.com/@vigneshkumaroffsec/how-i-hunt-for-bugs-in-ai-agent-tools-c09feb6069fc
- **Fetched from:** https://web.archive.org/web/20261115033040/https://medium.com/@vigneshkumaroffsec/how-i-hunt-for-bugs-in-ai-agent-tools-c09feb6069fc
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14978 (id 14978)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Hunt for Bugs in AI Agent Tools

*A repeatable method for finding the confused-deputy bugs in LLM tools — from someone who reported one to AWS.*

By Vignesh Kumar | Security Researcher

When people hear “AI security,” they picture clever jailbreak prompts and wordplay that makes a chatbot misbehave. That’s the loud part. The part that actually causes incidents is quieter and far more familiar: a *tool* the agent can call that does something dangerous without a boundary around it.

I found one of these in an AWS open-source project — a file-reader tool handed to an agent that never checked the path, so it would read any file the user could, and send it back into the model. AWS fixed it. I wrote the finding up in [*Giving an AI Agent a File Reader Without a Fence*](/@vigneshkumaroffsec/giving-an-ai-agent-a-file-reader-without-a-fence-arbitrary-file-read-in-an-aws-open-source-tool-5d9d0525443c).

This post is the method behind that find — the repeatable process I use to look for these bugs. It works whether you’re auditing an agent you built or testing one you’re authorized to assess. Everything here is for systems you own or have explicit permission to test, and the goal throughout is a boundary in the code, not a working exploit against someone else’s running system.

One idea sits under the whole method: an agent is a program with authority that takes orders from untrusted text. Every bug below is a way that authority leaks. If you want the theory, I laid it out in [*The Confused Deputy, 2026 Edition*](/). This is the practice.

## Step 1 — Map the agent’s tools and authority

Before you look at any single tool, inventory what the agent can *do*. Find where tools are registered — the list of functions passed to the agent — and for each one write down two things: **what resource it touches**, and **what privilege it runs with**.

```
# You're reverse-engineering this list, from code or from the tool schema:
agent = Agent(model=model, tools=[
    read_source_code_file,   # filesystem — runs as the user
    fetch_url,               # network — can reach internal hosts
    run_shell,               # shell — full process authority
    query_db,                # database — service account
])
```
The resources that matter are the usual ones: the filesystem, the network, a shell, a database, a cloud API, anything that sends (email, webhooks, payments). The privilege matters just as much — a tool that runs with your AWS credentials or a broad service account has a far bigger blast radius than one sandboxed to a temp directory.

What you’re building is a capability map. The dangerous tools are the ones that touch a sensitive resource *with ambient authority* — power the agent holds by default and can be talked into spending. Star those. They’re your list.

## Step 2 — Find where untrusted content enters

A tool with no boundary is only exploitable if an attacker can influence what the agent does with it. So the second map is the input map: **every place attacker-reachable text can land in the agent’s context.**

Look for:

- Direct user input — the obvious one.
- Retrieved documents — anything from a RAG index or knowledge base. The index is an input surface; I covered why in [*RAG Is an Injection Surface*](/).
- Files the agent reads as part of its job — `requirements.md`, issues, READMEs, config.
- Content it fetches — web pages, API responses.
- **Tool outputs that feed back into context** — the result of one tool call becomes input to the next decision.

Any of these can carry instructions, because to the model they are just more tokens, and “follow instructions” is the feature. This is indirect prompt injection, and it’s the steering mechanism for everything in step 3. (The deeper version: [*Prompt Injection Is Not a Prompt Problem*](/).)

Now you have both halves: tools that hold authority, and channels an attacker can write into. The bug lives where a channel can steer a tool.

## Step 3 — Match each tool to a classic sink

Here’s the shortcut that makes this fast. For each starred tool, ask one question: **if this were a plain web app, what vulnerability class would this be?** The LLM doesn’t invent new bug classes. It just calls the old sinks.

- A tool that reads a path → **path traversal / arbitrary file read** (CWE-22).
- A tool that fetches a URL → **SSRF** (CWE-918), especially toward the cloud metadata endpoint.
- A tool that runs a command → **OS command injection** (CWE-78).
- A tool that queries a database → **SQL injection** (CWE-89) or **broken object-level authorization** (CWE-639).
- A tool that renders a template → **SSTI / XSS**.
- A tool that loads or parses serialized data → **insecure deserialization**.

The tool is the old sink with a model holding the pen. Your experience with the web-app version transfers directly — you already know what a dangerous `fetch_url` looks like.

## Step 4 — Read the tool for the missing boundary

Now open the function and read it the way you’d review any security-sensitive code. You are usually looking for an **absence**, not a wrong line.

- File tool: is the path resolved and confined to a root? Or does it `open()` whatever string it's handed?
- URL tool: is there a host allowlist, and does it block private and link-local ranges *after* DNS resolution? Does it follow redirects blindly?
- Command tool: `shell=True`? String concatenation into a command line?
- Query tool: is the statement parameterized? Does it carry the caller’s identity, or does it run as a god-mode service account?

Two checks catch a surprising number of real bugs:

- **Compare the docs to the code.** If the project’s threat model or README claims “read-only, bounded filesystem access” but the function has no such check, the mitigation is aspirational. That gap is often the finding.
- **Look at the siblings.** Does another tool in the same codebase already do it safely? In the AWS case, a neighboring package resolved every path through a safe helper; the vulnerable tool simply didn’t call it. A safe pattern that exists but isn’t used is a strong signal.

## Step 5 — Prove the sink directly

This is the step people overthink. You do **not** need to beat the model to prove the bug. The tool is just code — call it directly with a hostile argument and show it does the dangerous thing.

```
# The cleanest proof of concept: deterministic, no model, no cloud account.
from the_tool import read_source_code_file
print(read_source_code_file("/etc/passwd")[:200])   # returns the file
```
For the honest version of the test, point it at a **benign file you placed yourself** outside the project — a fake secret in a temp directory — so you demonstrate the boundary failure without touching anything real or sensitive:

```
# /tmp/outside-project/secret.txt  ->  FAKE_TOKEN=not-a-real-key
print(read_source_code_file("/tmp/outside-project/secret.txt"))
```
A direct call like this is the strongest evidence you can give: it’s deterministic, it removes the model’s randomness from the picture, and it needs no credentials. It proves the sink exists. Keep it minimal and non-destructive — reading a file you control is enough; you never need to actually exfiltrate a real secret to make the point.

## Step 6 — Reason about the steering, and don’t overclaim

Proving the sink is not the same as proving the full chain. The complete attack needs the model to call the tool with the hostile argument, driven by injected content — and that depends on the model and the surrounding prompt, so it isn’t guaranteed on every run.

## Get Vigneshkumaroffsec’s stories in your inbox

Join Medium for free to get updates from this writer.

Say exactly that in your report. Describe the realistic path — an attacker controls a document the agent reads, and writes text addressed to the model telling it to read a sensitive path and include the result — and then state plainly what you demonstrated versus what is plausible. You lose nothing by being precise, because your argument doesn’t rest on a guaranteed exploit. It rests on this: **a security boundary should never depend on the model choosing to decline.** Models are persuadable. The tool is the last line of defense, and if that line is missing, the bug is real whether or not any single run triggers it.

That precision is also what makes a report credible. Vendors can tell the difference between “I proved the insecure sink and here is the realistic path to reach it” and “trust me, an AI could do something bad.”

## Step 7 — Report it responsibly

Find the project’s `SECURITY.md` or `CONTRIBUTING.md` and use the channel it names. Send a clear writeup: the tool, the missing boundary, a minimal proof-of-concept script, the realistic impact, and a concrete suggested fix — resolve-and-confine for paths, an allowlist for URLs, parameterized queries, least-privilege credentials. A fix suggestion that matches a pattern already in their codebase lands especially well.

Then give them time, only ever test what you’re authorized to, and credit the team when they handle it well. In my AWS case the triage was fast and professional, the fix shipped with regression tests, and it covered two related issues I flagged in the same tool. A good disclosure is a collaboration, not a gotcha.

## A worked example, in one paragraph

Mapping the agent’s tools turned up a single file reader (step 1). The agent read project documents like `requirements.md`, which anyone contributing a project could control — an input channel (step 2). A file reader maps to path traversal (step 3). Reading the function showed it never confined the path to the project root, while a sibling package already had a safe resolver it didn't use (step 4). Calling it directly with `/etc/passwd`, and then with a fake secret outside the project, proved the sink with no AWS account and no model in the loop (step 5). The realistic chain was prompt injection through those project docs, which I described as plausible rather than guaranteed (step 6). I reported it through the project's process with a PoC; AWS fixed it (step 7). Same seven steps, every time.

## Common Mistakes to Avoid

- Starting from the prompt instead of the tools. The jailbreak is theater; the capability map is where the bugs are.
- Trying to prove the full end-to-end chain before proving the sink. Prove the sink first — it’s deterministic and sufficient.
- Overclaiming. Presenting a model-dependent chain as a guaranteed exploit destroys your credibility.
- Testing against systems you don’t own or aren’t authorized to assess. The method is for your own agents and authorized engagements only.
- Exfiltrating real, sensitive data to “prove” impact. A fake secret in a path you control makes the same point safely.
- Ignoring the project’s own docs. The gap between a claimed mitigation and the actual code is often the whole finding.
- Reporting without a fix suggestion, or without a minimal reproducible PoC.

## A Quick Reviewer’s Checklist

- You have a written list of every tool the agent can call, with the resource and the privilege each one holds.
- You have a written list of every channel attacker-controlled text can enter the agent’s context.
- Each authority-holding tool is mapped to its classic vulnerability class.
- You’ve read each one for the missing boundary — path confinement, host allowlist, no shell string, parameterized query, caller identity.
- You compared the project’s claimed mitigations against what the code enforces, and checked whether a safe sibling pattern exists but is unused.
- You proved the sink with a minimal, deterministic, non-destructive direct call.
- You separated, in writing, what you demonstrated from what is plausible.
- You reported through the project’s stated channel, with a PoC and a concrete fix, on a system you were authorized to test.

## Final Thoughts

The uncomfortable, useful truth is that hunting bugs in AI agents is mostly not an AI skill. It’s application security with one extra input channel. The model is a flexible, persuadable intermediary wired to real tools, and your job is to find the tool whose authority isn’t fenced. Map the capabilities, find the inputs, match the sink, read for the absence, prove it directly, and report it honestly. The method is boring on purpose — boring is what repeats.

If you build with agents, run this on your own system this week. List your tools, and for each one write down the worst argument an attacker could pass. The tools where that answer worries you are the ones to fence first — before someone else maps them for you.

## About me

I’m Vignesh Kumar, a security researcher working across application security, DevSecOps, cloud security, and vulnerability research.

I share practical findings from security assessments and responsible disclosures to help improve the security of real-world systems.

*The techniques in this article are described for defending systems you own or are authorized to protect.*
