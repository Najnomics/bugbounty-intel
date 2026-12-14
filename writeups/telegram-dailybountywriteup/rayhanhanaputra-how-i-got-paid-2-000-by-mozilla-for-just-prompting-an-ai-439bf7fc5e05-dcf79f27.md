# How I Got Paid $2,000 by Mozilla for “Just Prompting” an AI

- **Source URL:** https://medium.com/@rayhanhanaputra/how-i-got-paid-2-000-by-mozilla-for-just-prompting-an-ai-439bf7fc5e05?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260519132253/https://medium.com/@rayhanhanaputra/how-i-got-paid-2-000-by-mozilla-for-just-prompting-an-ai-439bf7fc5e05
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13410 (id 13410)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How I Got Paid $2,000 by Mozilla for “Just Prompting” an AI**

## **Yes, really. No, it’s not what you think.**

If you clicked this, you probably think I’m about to sell you some “AI side hustle” course for $499.

I’m not.

But I *did* recently receive a **$2,000 bounty from Mozilla’s Firefox client-side bug bounty program** for a security vulnerability in the Firefox browser itself — and a huge part of how I found it really was, technically, “just prompting.”

Before the AI purists sharpen their pitchforks and the AI hype-bros start screenshotting this for their threads — let me be clear:

\> **The reality is more interesting.**

Let me walk you through how I actually do it.

**- — -**

### **The headline vs. the reality**

The headline version sounds magical:

\> *”Type words into AI. AI finds bug. Mozilla sends money. Profit.”*

The real version looks more like:

\> *”Spend hours designing a research workflow. Let AI do the parts it’s good at. Manually verify everything it claims. Build a working proof-of-concept. Write a real report. Defend it against skeptical engineers. Get paid.”*

Both are technically true.

One gets clicks.

The other pays the rent.

If you came here for the first one, congrats — you’ve been clickbaited. Stay anyway. The second one is the part that actually makes money.

**- — -**

**What I actually do: automated security research on open-source code**

I do **vulnerability research on open-source software.**

Specifically, I’ve been hunting bugs in the **Firefox browser itself** through Mozilla’s client-side bug bounty program.

For those who don’t know: Mozilla pays real money — sometimes a lot of it — to researchers who responsibly disclose security vulnerabilities in Firefox. Their public-facing source code is huge. Millions of lines of C++, Rust, JavaScript, build scripts, and decades of legacy decisions baked in.

That’s a lot of haystack. And somewhere in there are needles.

Traditionally, finding those needles meant:

\- Reading code for hours

\- Building a deep mental model of the security architecture

\- Auditing every suspicious-looking branch by hand

\- Hoping you’d notice something nobody else has noticed in 20 years

This still works. But it scales like a coffee shop with one barista.

So I built something else.

**- — -**

**My workflow: AI as a force multiplier, not an oracle**

Here’s the actual pipeline I use. None of this is magic. All of it is engineering.

**Phase 1 — Targeted exploration** *(AI-assisted)*

I don’t dump “*find me a Firefox 0day”* into ChatGPT or Claude. That doesn’t work, and anyone who tells you otherwise is either lying or selling you a Discord membership.

What I *do* is point AI at **specific subsystems** I want to understand — security-relevant areas where the logic is dense, the spec is complicated, and the consequences of a small mistake are huge. Things like content security, sandboxing boundaries, parsers, URL handling, permission checks.

I have the AI read code with me. Summarize logic. Trace control flow. Compare what the code does to what the spec says it should do. Flag suspicious branches, weird comments, inconsistent enforcement, and places where developers themselves left *”I’m not sure about this”* notes.

That last one is gold.

\> **Code reviewers’ uncertainty is a free vulnerability lead.**

**Phase 2 — Hypothesis generation** *(AI-assisted)*

Once I’ve identified a suspicious area, I ask the AI to generate hypotheses:

\- *”What would have to be true for this check to be bypassable?”*

\- *”What request types would skip this branch?”*

\- *”If the spec says X is forbidden, where in the codebase do we still allow X?”*

This is where AI shines. It’s a tireless brainstorming partner that can hold a 5,000-line file in working memory while you can’t.

But — and this is critical — **AI hallucinates.** Constantly.

It will confidently invent function names, misread control flow, hallucinate spec language, and produce beautifully written nonsense. I treat every single AI-generated hypothesis as a *suspect*, not a *witness*.

**Phase 3 — Manual verification** *(THE most important step)*

This is the phase nobody talks about. And it’s the one that actually pays.

Once I have a hypothesis, I switch off “vibes mode” and do the unglamorous work:

\- Read the actual code paths myself, line by line

\- Confirm function names, types, and conditions exist as the AI claims

\- Walk through call graphs by hand

\- Re-read the relevant W3C / IETF / WHATWG spec sections

\- Cross-reference past CVEs in the same area to understand prior art

\- Ask: *”would a real attacker actually be able to trigger this?”*

A meaningful percentage of AI-suggested “vulnerabilities” die in this phase. They were hallucinations. Or they were technically true but practically unreachable. Or someone already fixed them in a different file. Or the threat model already accounts for them.

**Phase 4 — Proof of Concept** *(AI-assisted, manually validated)*

Once I’m convinced a real bug exists, I build a minimal, reproducible proof of concept.

This is where AI is, again, extremely useful — generating boilerplate test servers, sample payloads, HTML/XML scaffolding, automation scripts. What used to take me an afternoon takes thirty minutes.

But I run it. I run it on a real Firefox build. I confirm the result with my own eyeballs. I produce a clean expected-vs-actual comparison so the engineer reading the report can reproduce it in under five minutes.

\> **No PoC, no payout. That rule is older than AI.**

**Phase 5 — Reporting and defense**

I ask AI to write the report. When the Mozilla engineer pushed back on my submission — questioning whether the fix was even appropriate — I responded with reasoning grounded in cross-browser behavior, prior CVEs in the same class, and spec interpretation.

Eventually the patch landed. Uplift to beta. Uplift to ESR. CVE-class fix shipped to millions of users. Bounty awarded. Wire transfer. Done.

**- — -**

**So… did you “just prompt”?**

Honestly? Kind of. I do a lot of prompting. AI is genuinely embedded in my workflow at every stage.

But “just prompting” is doing the same heavy lift that “just typing” did for novelists in the 1800s. The keyboard isn’t the work. The **thinking** is the work.

What AI changes is the **ratio**.

It used to be 95% reading code and 5% finding bugs.

Now it’s something like 60% reading code (with AI sherpa-ing me through it), 20% verifying AI claims, 10% writing PoCs, and 10% writing reports.

I cover more ground. I get more shots on goal. I find more bugs. I get paid more often.

That’s not magic. That’s a power tool.

**- — -**

**What this means for you**

If you’re reading this thinking *”oh I should fire up Claude and find Firefox bugs and get rich”* — please slow down.

Mozilla, Google, and every major project’s security team are currently being **buried** in low-effort AI-generated slop reports. They are tired. They are skeptical. They will reject you on sight if your report looks like ChatGPT vomit.

The opportunity isn’t *”AI now finds bugs for free.”*

The opportunity is:

\> **AI removes the bottleneck on the boring 80% of vulnerability research, so humans who actually understand security can do 5× more of the interesting 20%.**

If you have real security knowledge — read specs, understand threat models, can write a clean PoC, can argue your case with an engineer — then yes, AI is a genuine multiplier and the bounty programs are very real.

If you don’t have that foundation yet, build it.

Read CVEs. Read other people’s writeups. Audit small open-source projects for fun. Learn what a real bug looks like before you ask AI to find one.

The shortcut isn’t a shortcut. It’s a force multiplier on whatever you already are.

**- — -**

*If this was useful, hit follow — I’ll be writing more about how I structure my AI-assisted security research workflow, including the prompts, tooling, and habits I use to keep the AI honest.*

*And no, I’m not selling a course.*

*Yet.*

**- — -**
