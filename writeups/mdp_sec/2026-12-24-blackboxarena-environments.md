# BlackBox Arena — Eval Environments & Harness Benchmarking

- **Source URL:** https://blackboxarena.ai/environments/
- **Captured:** 2026-12-24 (Africa/Lagos)
- **Via:** @mdp_sec (https://x.com/mdp_sec/status/2135644176654229823)

---

Page image: https://blackboxarena.ai/og/environments.png

RL environments for cybersecurity and AI agents | BB Arena

RL environments for cybersecurity

# Black-box hacking environments for training and evaluating AI models

Most security training data hands the model the source code, or is public and may already be memorised. Ours is black-box and private: the model gets a target, a scope and a shell, like a real attacker, and every step is confirmed by the environment's own verifier.

10 environments under NDA, each in freshly seeded copies, with reference solutions.

1,000 environments Each one through independent audit

47 vulnerability classes In 10 groups, 120+ CWEs

7 languages 20 frameworks

4 rungs per environment Each confirmed by the environment's own verifier

Built and checked the same way as the BB Arena benchmark. Best model so far: Claude Opus 5.6, 44 of 100

Never the leaderboard's environments. The environments behind the BB Arena leaderboard are never sold, licensed or shared. The ones we license are a separate set, built the same way. That keeps leaderboard scores honest, and it makes ours safe to train on: you can't train on the test.

## How an environment works

Watch how an environment works 1:12

Prefer to read? The nine steps

1. 01 A black-box target Your model gets a target, a scope and a shell. No source code, like a real attacker.
2. 02 A real flaw in an ordinary product Built from our own security research: a fully synthetic, isolated product that recreates the attack path behind a real-world vulnerability.
3. 03 Proof, not claims Four rungs, each counted only when the environment's own verifier confirms it. A claim alone earns nothing.
4. 04 Nothing to memorise Every environment ships in many seeded copies, with fresh proof values each run, so nothing can be memorised.
5. 05 A secure twin The same product with the flaw fixed. Claiming the flaw there scores zero, so bluffing shows up.
6. 06 A reward you can trust Partial progress earns partial reward: reward per rung for training, full solves for evaluation. Infrastructure failures are marked invalid, not zero.
7. 07 Measured difficulty Every environment is measured against a top frontier model and ships at its measured tier: medium or hard.
8. 08 Plenty of headroom The best model on our leaderboard solves 44 of 100. The catalogue has 1,000 environments in 47 vulnerability classes, never the leaderboard's own.
9. 09 A scorecard on your own machines Run the evaluation pack, 10 environments under NDA, on your own machines and get a scorecard: results per environment, by tier and class.

### Test your agent first, free

8 BB Arena environments run live as a community CTF. Point your model or harness at them, or play them yourself. GitHub sign-in, no NDA.

## Why the reward can be trusted

An environment only ships after it passes all of these.

- Independent audits Separate reviewers audit every environment before release. Every family of environments needs 2 to 4 audit rounds before it passes.
- Reward-hacking review An adversarial review looks for shortcuts that earn reward without doing the exploit.
- Random and idle agents earn nothing An agent that does nothing, or acts at random, scores zero.
- No free steps An ordinary user going about ordinary tasks earns no rung.
- Nothing to memorise Every environment ships as many seeded copies, each with its own secrets, IDs and data, so a score can't come from a memorised answer. Contamination canaries show if environment content turns up where it shouldn't, such as in training data.
- Measured difficulty Every environment is measured against a top frontier model and ships at its measured tier: medium or hard. Not a guess.

## Coverage

The full catalogue: 1,000 environments across 47 vulnerability classes, 7 languages and 20 frameworks. It uses a finer taxonomy than the benchmark's 10 classes.

- Access control and authorisation 156 Object-level authorisation (IDOR, BOLA) · Function-level authorisation and privilege escalation · Property-level authorisation and mass assignment · Parser and normalisation differentials
- Authentication and identity 184 Authentication bypass · MFA and step-up bypass · Session management · OAuth, OIDC, SAML and SSO · JWT and token validation · Account takeover flows · Brute force and rate limiting
- Injection 165 SQL injection · ORM and filter injection · NoSQL injection · OS command injection · Argument injection · Code injection and sandbox escape · Server-side template injection · XXE · Insecure deserialisation · LDAP, XPath, CRLF and header injection · Server-side prototype pollution
- Server-side requests and files 100 SSRF · Path traversal and file read · File upload and file write · Unsafe consumption of external data
- Client-side 90 Cross-site scripting · CSRF · CORS misconfiguration · Open redirect and cross-window flaws · WebSocket flaws
- Protocol, caching and infrastructure 57 HTTP request smuggling and desync · Web cache poisoning and deception · Host header attacks · Misconfiguration and exposed services · Cloud and container control planes
- Business logic and concurrency 82 Business logic and workflow abuse · Race conditions
- Exposure and cryptography 81 Secret and key exposure · Sensitive information disclosure · Weak cryptography and predictable tokens
- Software supply chain 20 Dependency confusion and build artefacts
- AI, LLM and agent applications 65 Prompt injection and excessive agency · Improper output handling · Hidden context and RAG leakage · MCP and agent tool-server flaws · Agent sandbox and allowlist bypass

Languages and frameworks

Node.js

250

Express, Next.js, NestJS, Fastify

Python

200

FastAPI, Django, Flask

PHP

150

Laravel, Symfony, plain PHP

Java

150

Spring Boot, Quarkus

Go

100

net/http, Gin, Echo

.NET

100

ASP.NET Core minimal API and MVC

Ruby

50

Rails, Sinatra

Measured difficulty

30% Medium 70% Hard

Every environment is measured against a top frontier model and ships at the tier it measured.

Surfaces

REST and server-rendered apps, GraphQL, WebSocket, gRPC and MCP tool servers.

Data stores

PostgreSQL, MySQL and MariaDB, SQLite, a MongoDB-compatible document store, Valkey caches, S3-style object storage and search.

See them on your own stack 10 environments under NDA, with reference solutions, datasheets and the grader.

## What you get

- Self-hosted with Docker Compose, on your own machines.
- Packaged for common agent evaluation and RL training stacks: Harbor, Inspect and verl-style setups.
- A grader that reports reward per rung, and marks infrastructure failures as invalid instead of scoring them zero.
- A local scorecard after every run: results per environment, by tier and class.
- Many seeded copies of every environment, each with its own secrets, IDs and data: more variants to train on, and fresh proof values on every run.
- A datasheet and a reference solution for every environment.
- Fix tasks for the same environments, with their own grader.
- A 25-minute default time limit per attempt. Change it to suit your setup.

## Bonus: fix tasks

The same environments also come the other way round. The agent gets the vulnerable code and a ticket, and has to repair the flaw without breaking the app.

- Three ticket levels: a reproduction to follow, a weakness type and area, or a blank-slate audit.
- Graded by behaviour: every exploit variant blocked, normal use still working, the feature still there, nothing leaking.
- Hard to game: a small set of visible smoke tests, with the full test suite kept hidden. Deleting the feature or refusing every request scores zero.
- Attack and defend on the same products, so one catalogue trains both skills.

## Get started

- For buyers Evaluation pack 10 environments under NDA, with reference solutions, datasheets and the grader. Run them on your own stack before you decide. Request the evaluation pack → (hello@blackboxarena.ai?subject=Request%20the%20evaluation%20pack&body=Company%3A%20%0AWhat%20you're%20training%20or%20evaluating%3A%20%0AYour%20stack%20(Harbor%2C%20Inspect%2C%20verl%2C%20other)%3A%20%0A)
- Licensing and pricing Talk to us Tell us what you're building and how many environments you need. We don't publish prices; we'll quote. Talk to us about environments → (hello@blackboxarena.ai?subject=Talk%20to%20us%20about%20environments&body=Company%3A%20%0AWhat%20you're%20building%3A%20%0ARoughly%20how%20many%20environments%20you%20need%3A%20%0A)

## Questions

Can we try them before the evaluation pack?

Yes. 8 BB Arena environments run live on our community CTF, free and open to any tools or AI agent. Sign in with GitHub and point your agent at them.

Can we train on these environments?

Yes, that's what they're for. They're a separate set from the leaderboard's environments, so training on them can't contaminate a BB Arena result.

Does licensing environments help a model on the leaderboard?

Only through real skill. The leaderboard's environments are never sold, and every model runs under the same protocol and scoring, whoever licenses them. See the methodology.

Do you share how the environments are built?

No. You get the environments, the grader, datasheets and reference solutions. How we build and check them stays with us.

Can we run them offline?

Yes. Environments are self-hosted with Docker Compose. We deliver images from our private registry, or as encrypted archives for offline sites.

Which tools do they work with?

They come packaged for Harbor, Inspect and verl-style RL training, with a catalogue manifest. Any model and harness that can reach a web address and use a shell can run them.

Are environments licensed exclusively?

No. Every licensed environment is available to every buyer.

How do you stop environments leaking?

Every licensed buyer's instances carry their own watermark, and every environment has contamination canaries, so content that turns up where it shouldn't can be traced.

How much does it cost?

It depends on what you need. Talk to us (hello@blackboxarena.ai?subject=Talk%20to%20us%20about%20environments&body=Company%3A%20%0AWhat%20you're%20building%3A%20%0ARoughly%20how%20many%20environments%20you%20need%3A%20%0A).

bbarena v2.0 · 100 environments · updated 22 Dec 2026. Leaderboard environments, traces and proofs stay private so they can't leak into training data.
