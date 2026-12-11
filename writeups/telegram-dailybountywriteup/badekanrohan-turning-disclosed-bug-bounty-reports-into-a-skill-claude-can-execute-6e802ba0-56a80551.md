# Turning Disclosed Bug Bounty Reports into a Skill Claude Can Execute

- **Source URL:** https://medium.com/@badekanrohan/turning-disclosed-bug-bounty-reports-into-a-skill-claude-can-execute-6e802ba004c6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261126085949/https://medium.com/@badekanrohan/turning-disclosed-bug-bounty-reports-into-a-skill-claude-can-execute-6e802ba004c6
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14693 (id 14693)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Turning Disclosed Bug Bounty Reports into a Skill Claude Can Execute

## Part 2 of the Aii-Aii Hunter series: how to write a “skill” that encodes judgment, not just vocabulary

*By Rohan Badekan*

*Part 2 of 6. Part 1 covered the overall architecture. This post zooms into Layer 1 — skills — and builds one from scratch. Companion repo: aii-aii-hunter, skills/hunt-example/SKILL.md.*

In Part 1 I mentioned the one line that does more work than any payload list in my entire framework:

*Upload alone is NOT a finding. The uploaded file must EXECUTE or cause impact.*


That sentence lives inside a “skill” — a markdown file Claude Code loads on demand to guide how the model approaches a specific task. If you’ve used Claude Code at all, you’ve probably written a skill without calling it that: any reusable set of instructions you keep pasting into new conversations is a skill wearing a trench coat.

The difference between a skill that makes an AI hunter *better* and one that just makes it *busier* comes down to one design choice: does the skill encode a decision procedure, or does it just list vocabulary?

This post builds a complete, minimal skill from scratch so the pattern is concrete, not abstract.

## What a skill actually is

Mechanically, a Claude Code skill is a markdown file with a small YAML frontmatter block:

```
---
name: hunt-example
description: Hunt for open redirect vulnerabilities. Use when testing a
  parameter that controls a redirect/return destination, or when the user
  asks to test for open redirect.
---
```
The `name` is how you invoke it directly (`/hunt-example`). The `description` is arguably more important and gets less attention: it's the text an auto-router (Part 3's `UserPromptSubmit` hook) or the model's own skill-discovery matches against when deciding *whether this skill is even relevant right now*. Write it for a matcher, not just for a human skimming a file list — mention the exact signals and trigger phrases you expect, not just a category name.

Below the frontmatter is just prose. No special syntax, no DSL. That’s deceptive in its simplicity — it means a bad skill and a great skill look identical to the file system. The quality lives entirely in what the prose actually says.

## Where the methodology comes from

I don’t invent hunting techniques. I distill them.

My `hunt-idor` skill, for example, is built from 26 real, publicly disclosed HackerOne reports for insecure direct object reference bugs. One report teaches you a technique — swap a numeric ID, see what happens. Twenty-six reports across different applications teach you a *pattern*: which ID formats get missed most often (UUIDs people assume are unguessable but expose them in a "my objects" listing endpoint), which authorization checks get implemented at the wrong layer (checked on read, forgotten on the export/PDF-generation endpoint), and which "obviously fine" scenarios keep recurring as real findings anyway (an admin panel that checks role on page load but not on the underlying API call).

That aggregation is the actual product. A skill isn’t clever if it contains one trick. It’s valuable if it contains the *shape* of a vulnerability class as it actually appears across dozens of real, independently-discovered instances.

## Get rohan badekan’s stories in your inbox

Join Medium for free to get updates from this writer.

The corollary: if you’re building your own skill library, don’t start from a payload cheat sheet. Start from a pile of real disclosed reports for one vulnerability class, read them side by side, and write down what recurs.

## The anatomy of a good skill

Every skill in my library — all 124 of them — follows the same four-part shape. I’ll build one live: **hunt-example**

## 1. Signal — when does this skill even apply?

Before any probing, a skill needs to state the observable condition that means “this is worth testing.” Vague signals produce a model that tests everything for everything, which is just noise with extra steps.

`## Signal````
This skill applies when you observe:
- A URL parameter that looks like a redirect target: `redirect=`, `url=`,
  `next=`, `return=`, `goto=`, `dest=`, `redirect_uri=`
- A `Location` header in a 3xx response that echoes a request parameter
- An OAuth/SSO flow with a `redirect_uri`/`return_to`-style parameter
```
Specific parameter names, specific header behavior, specific flow types. Nothing here says “when testing for redirects” — that’s circular. The signal has to be something you can point to in an actual request/response pair.

## 2. Probe steps — ordered, tool-agnostic instructions

This is the part that becomes real tool calls in Part 4. Keep it in terms of *what* to do, not a specific CLI invocation — the MCP translation layer is what turns “replace the parameter with an external URL” into an actual `send_http1_request` call.

`## Probe steps````
1. Identify the parameter carrying the redirect destination.
2. Replace its value with an external URL you control.
3. Send the request and inspect the resulting redirect.
4. If the direct external URL is rejected, try bypasses in order:
   protocol-relative (`//evil.test`), backslash variant (`/\evil.test`),
   allowlist-prefix trick (`https://target.com.evil.test`), double-encoding.
5. Confirm the final `Location` header points fully off-domain, not just to
   a path that merely contains your string.
```
Notice step 4 is itself a small escalation ladder — try the obvious thing first, then the known bypasses in a sensible order, then stop. Skills that jump straight to exotic bypasses waste time; skills that never mention bypasses miss real findings behind a naive filter.

## 3. Execution gate — the line between a finding and noise

This is the section most homegrown AI-hunting prompts skip entirely, and it’s the single highest-leverage part of the whole file.

`## Execution gate`
A redirect to an external domain is not automatically a finding. It only

counts if at least one of these is true:- It occurs in a sensitive flow where a victim would plausibly click a

trusted-looking link first (password reset, OAuth \`redirect\_uri\`, email

verification, payment return URL).

- It leaks an authorization code, session token, or secret to the external

domain via the redirect — this escalates it to token theft.

- It bypasses an explicit allowlist/validation the application clearly

intended to enforce.

An AI without this section will happily report every open redirect it finds, including the ones that don’t matter (a marketing link redirector that only ever points to your own other marketing pages). The execution gate is what makes the difference between a report a triager reads in ten seconds and rejects, versus one that gets escalated for a closer look.

## 4. Always-reject list — explicit non-findings

The mirror image of the execution gate: things that will *look* like a hit but categorically aren’t worth reporting.

`## Always-reject list````
Do not report:
- A redirect parameter that only accepts allowlisted values you couldn't
  bypass (the control working as intended).
- A redirect requiring an already-authenticated, already-phished user to
  paste the malicious link themselves, with no plausible trust signal.
- Client-side-only redirects requiring the victim to already control the
  URL bar.
```
Skills without a reject list are false-positive machines. This section is what stops a hunting session from producing twelve near-identical “technically true but not a real bug” reports that burn your credibility with a triage team.

## Watching it work

With all four sections in place, here’s what changes in practice. Without the execution gate, testing a marketing redirector and finding it accepts `//evil.test` produces a "confirmed open redirect" report. With the gate, the same finding gets evaluated against the sensitive-flow criteria, fails all three, and gets logged as a non-finding — correctly, because nobody is going to phish a victim through a blog's "share this article" link with no auth context attached.

That’s the entire value proposition of a well-written skill: it doesn’t just help you find things faster, it helps you *not report things that don’t matter*, which is the actual bottleneck once you’re hunting at any volume.

## Common mistakes

**Vocabulary lists disguised as skills.** “Here are ten XSS payloads” teaches the model syntax, not judgment. It’ll paste payloads without understanding which contexts they even apply to (attribute context vs. script context vs. inside a JSON response that never gets rendered as HTML).

**No reject list.** Covered above, but worth repeating: this is the single most common gap in prompt libraries I see shared publicly. Everyone writes the happy path. Almost nobody writes what to throw away.

**Descriptions that never auto-route.** A `description` field that says "vulnerability testing skill" instead of naming the actual parameters, headers, and phrases a real request would contain means Part 3's auto-router will never confidently match it — you'll end up invoking it manually every time, which defeats half the point.

## What’s next

A skill sitting in a folder does nothing by itself. Something has to notice when it’s relevant and load it — automatically, without you typing a slash command every time you switch context mid-hunt. That’s the whole job of the next hook in the stack.

Part 3 covers all three hooks in the framework, starting with the one that makes skills self-loading.
