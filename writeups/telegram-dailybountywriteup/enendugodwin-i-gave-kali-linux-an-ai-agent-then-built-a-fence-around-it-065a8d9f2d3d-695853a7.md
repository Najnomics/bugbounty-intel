# I Gave Kali Linux an AI Agent — Then Built a Fence Around It

- **Source URL:** https://medium.com/@enendugodwin/i-gave-kali-linux-an-ai-agent-then-built-a-fence-around-it-065a8d9f2d3d
- **Fetched from:** https://medium.com/feed/@enendugodwin
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15059 (id 15059)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How I built kali-pentest-mcp, a scope-enforced security assessment framework that turns a messy pile of pentest tools into a review-ready pipeline.*

If you have spent any time around AI agents, you know the pitch: give the model tools, and it will plan, act, and get things done.

Now hand it a Kali Linux toolbox. Give it nmap, nuclei, nikto, feroxbuster, nxc, and sqlmap. Point it at a bug-bounty target. What could go wrong?

Quite a lot — and that is exactly the point.

The hardest part of building an autonomous security tool is not getting an LLM to run a scanner. It is making sure the thing **only runs the right scanner, against the right target, in the right way** — and that when it produces a report, a human can actually trust what is in it.

That is the gap kali-pentest-mcp was built to fill. It is an AI-native, deny-by-default security assessment framework for Kali Linux, exposing a CLI, an MCP server, and a live web console on top of the tools I already used. Platforms like ARTEX show how far autonomous multi-agent pentesting has come; this project makes a different bet — that provable scope discipline is the feature, not the constraint. In this post I want to walk through what it does, how it compares, and the design decisions that matter most if you are building agentic tools for authorized security testing.

### The Problem: Powerful Tools, Fragile Workflow

A typical authorized assessment looks something like this:

1. Read the program brief and write down what is in scope.
2. Run reconnaissance.
3. Discover live web services.
4. Run content discovery and vulnerability templates.
5. Parse noisy outputs by hand.
6. Try to remember which findings are real and which are scanner noise.
7. Write a report somebody else can review.

Every step is a separate command, a separate file, and a separate judgment call. Automate it naively and you get a machine that:

- scans an out-of-scope host because a domain resolved to an IP you did not intend to touch,
- runs an intrusive check because one command-line flag was missing,
- floods you with duplicates from three tools describing the same endpoint,
- reports a Cloudflare block page as a “finding,”
- and produces a report nobody can audit.

So the project started with a constraint that shaped everything else: **it must be easy for the agent to do the right thing, and hard for it to do the wrong thing.**

### What kali-pentest-mcp Actually Is

At its core, the project is an orchestrator that sits in front of a curated set of hardened Kali tools. You declare your authorization boundary in a single file, scope.yaml, and every action flows through that boundary before a scanner runs.

program:

name: "My Bug Bounty Program"

authorization: "Testing authorized under program rules."

rules:

max\_requests\_per\_second: 5

max\_concurrency: 10

allowed\_ports: \[80, 443\]

allowed\_schemes: \["https", "http"\]

allow\_intrusive: false

allow\_destructive: false

in\_scope:

domains: \[www.example.com\]

wildcards: \["\*.example.com"\]

cidrs: \[10.0.0.0/24\]

out\_of\_scope:

domains: \[admin.example.com\]

paths: \["/logout", "/admin/delete"\]

The rule is simple: a target must match in\_scope **and** must not match out\_of\_scope. Exclusions always win. The scope file is the ground truth — not the prompt, not the model's memory, not a command-line flag someone forgot to remove.

From there, the same engine is available through three interfaces:

- **CLI** — python -m src.cli assess \<target> --profile web
- **MCP server** — tools like scope\_info, assess\_target, cve\_agent, infra\_agent, waf\_check
- **Web GUI** — a live console with status bars, crawlable scan history, a scope editor, and report downloads

The project includes profiles for different kinds of work — this is **not just a web scanner**. It puts the breadth of the Kali Linux toolset behind one scope-aware agent interface:

- **Web assessment (web)** — httpx fingerprinting, Nikto, feroxbuster (gobuster fallback) discovery, and an optional nuclei sweep.
- **Network assessment (network, full)** — nmap service scanning, with full combining network and web in one run.
- **CVE hunting (cve)** — a nuclei severity sweep plus the newest CVE templates, searchsploit lookup, and opt-in nmap vuln scripts.
- **Infrastructure and internal networks (infra)** — service-driven checks for SMB/AD (enum4linux-ng, nxc), LDAP, WinRM, RDP, SSH, NFS, SNMP, IKE, and TLS; accepts a single host or a CIDR subnet such as 10.0.0.0/24.
- **Full tool matrix (matrix)** — every applicable installed tool in one aggregated report, including whatweb, dnsrecon, dig, gobuster, ffuf, dirb, nikto, wapiti, wpscan, nuclei, searchsploit, and gated intrusive tools such as sqlmap.
- **Exploitation, AD, and credential tooling** — nxc/netexec, impacket, hydra, evil-winrm, john, and hashcat are available when a program explicitly authorizes intrusive testing.

Every one of those capabilities goes through the same deny-by-default scope gate, rate limits, and audit trail — the agent gets Kali’s reach without bypassing authorization.

### The Part That Matters: A Gate Before Every Tool

The scope engine is not a helper function. It is the architecture.

Every tool execution passes through src/runner.py, which handles timeouts, rate limits, audit logging, and raw artifact capture. The orchestrator (src/assess.py) checks scope before planning and again before each step. A domain in scope does **not** silently authorize its resolved IP — if you want to probe an origin address, that IP has to be listed explicitly.

Path exclusions get the same treatment. If a program excludes /logout, the web profile filters its discovery wordlist and the collected endpoints against scope. A scanner that cannot honor path exclusions gets skipped rather than guessed.

Then there is the opt-in intrusive layer. Tools like SQLMap, credential attacks, or nmap --script vuln are not "just another step." They require three independent gates:

1. allow\_intrusive: true in scope.yaml,
2. an explicit --intrusive --confirm-intrusive on the request, and
3. a target that passes the scope check.

The scope rule alone never launches SQLMap. That separation between “this is permitted” and “I am deliberately doing it right now” is a small design choice with large consequences.

Even the one intrusive validation feature — proving an exposed Werkzeug/Flask debug console — defaults to a harmless arithmetic probe (40+2), with no OS commands, no writes, and no data access. Every attempt lands in the audit log.

### Making the Report Worth Reading

Running tools is the easy part. The value is in the report — and scanner output is famously noisy.

### 1. Detection is not confirmation

After discovery, high-value HTTP 200 findings are re-checked once, within rate limits and scope. If the endpoint is still live, the finding is confirmed. If it disappeared, it is marked unconfirmed and downgraded. Cross-tool agreement produces a scanner\_match signal. Informational noise gets dropped. Findings derived from content signatures — exposed .env files, Flask debug consoles, phpinfo(), directory listings, Django DEBUG=True — are classified by what the body actually contains, not just what the URL looks like. Secrets are redacted before they hit the report, the artifacts, or the RAG memory.

### 2. Context beats a wall of severities

Findings that reference a CVE are enriched with **EPSS** from FIRST.org and **CVSS** scores, preferring the scanner’s own score and topping up from NVD when needed. Lookups are batched, cached on disk, and only ever talk to the public intelligence sources — never the target. The report then includes a *Top Risk by EPSS* section, which is a far better prioritization signal than raw severity alone.

### 3. Edge blocks are not findings

This one came from real-world pain.

A WAF or edge provider often answers a scanner with a challenge or block page. A naive pipeline sees HTTP responses and reports whatever is in them. Before the web, cve, and matrix profiles run, the framework sends a single polite probe. If the edge returns a block or challenge page from Cloudflare, Imperva, Akamai, Sucuri, F5, AWS WAF, or similar, the assessment stops and is marked **INCONCLUSIVE**. If a scanner still captures a block artifact, a quarantine step removes it from findings and notes the omission.

A normal 200 with a Cloudflare cf-ray header is not treated as blocked. Being shielded is not the same as being turned away. And if a program explicitly permits testing through its WAF, --ignore-block lets you proceed.

The principle: **the tool should say “I could not see” rather than invent something to fill the page.**

### Standing Apart in an ARTEX-Shaped World

Autonomous pentest platforms are no longer a novelty. ARTEX is the name that comes up most often now: a self-hosted, multi-agent engine written in Go with a Next.js console, PostgreSQL-backed fact graph, worker agents driving real tools, and a recording proxy that keeps the HTTP traffic behind every finding. It is a serious piece of engineering — and the comparison is useful, because it sharpens what this project is actually optimizing for.

ARTEX asks: *how much can the machine do on its own?* kali-pentest-mcp asks: *how much can the machine do without ever stepping outside the rules?*

That difference shows up in four concrete places.

- **Core stance** — *ARTEX:* Planner-driven autonomy; findings verified by an adversarial gate
*kali-pentest-mcp:* Deny-by-default authorization gate in front of every tool call
- **Scope model** — *ARTEX:* Asset/company scoping at the task level
*kali-pentest-mcp:* scope.yaml with domains, wildcards, IPs, CIDRs, path exclusions, allowed ports/schemes, and RoE rate limits — checked before planning *and* before each step
- **Footprint** — *ARTEX:* Go engine + Next.js + PostgreSQL + Docker stack
*kali-pentest-mcp:* Python orchestrator, SQLite, a single scope.yaml; runs in a venv, a systemd unit, or a container
- **Report trust** — *ARTEX:* Traffic and tool evidence bound to findings
*kali-pentest-mcp:* Findings normalized, deduplicated, re-checked live, marked confirmed/unconfirmed, enriched with CVSS/EPSS, with WAF block pages quarantined as INCONCLUSIVE
- **Uncertainty** — *ARTEX:* Autonomous pipeline tends to keep going
*kali-pentest-mcp:* The tool is allowed to stop and say “I could not see”
- **Interfaces** — *ARTEX:* Web console + MCP
*kali-pentest-mcp:* CLI + MCP (with per-call confirmation parameters) + live web console with scope editor and report downloads
- **Intrusive actions** — *ARTEX:* Policy and approval controls
*kali-pentest-mcp:* Triple-gated: scope rule + explicit request confirmation + in-scope target, and every attempt goes to the audit log

The real differentiator is the **scope gate as architecture, not configuration**. In an autonomous pipeline, it is easy for a worker to try “one more thing” because a plan said so. Here, no agent — human or LLM — gets to reinterpret the boundary. A wildcard that matches \*.example.com does not authorize example.com. A domain in scope does not silently authorize the IP it resolves to. A global allow\_intrusive: true never starts SQLMap on its own. And if the edge answers with a challenge page, the assessment ends with an honest INCONCLUSIVE banner instead of a confident report full of nonsense.

There is also a deliberate difference in operational weight. ARTEX is a platform you stand up and operate. kali-pentest-mcp is something you can have running on a Kali box in minutes — deploy/install.sh --user gives you a user systemd service, python -m src.cli serve gives you the MCP server, and python -m src.webgui --port 8080 gives you the console. For a solo researcher, a small team, or a lab that needs an auditable trail more than a swarm of workers, that trade-off matters.

To be fair: ARTEX has capabilities this project does not — a distributed worker model, persistent fact graphs, a recording proxy, and a larger ecosystem around it. But on the thing that keeps security teams up at night with autonomous tooling — **provable scope discipline and reportable confidence** — kali-pentest-mcp is the one setting the stricter bar.

### Under the Hood

The architecture is deliberately boring in the places where boring is good.

- scope.py - Deny-by-default authorization decisions
- assess.py - Scoped orchestration and reparse
- cve.py / matrix.py / infra.py - Profile-specific workflows
- findings.py - Tool parsers, normalization, enrichment
- report.py - Markdown + JSON reports
- runner.py - Safe subprocess execution, rate limits, audit
- jobs.py - SQLite-backed cross-process scan status
- memory.py - RAG search over previous findings
- webgui.py - Starlette + uvicorn live console

Reports are written twice: Markdown for humans, JSON for machines. Every assessment also leaves raw artifacts under artifacts/ and an append-only command trail in logs/audit.log.

A useful side effect of keeping raw artifacts is reparse: I can tune a parser or a heuristic and re-derive findings without touching the target again. That is both politer and a lot faster during development.

The web console follows the same model. It shows an overall progress bar, per-tool status, duration, exit code, agent ownership, findings counts, and report links. It auto-attaches to running scans — including ones started from the CLI or an MCP client — and persists job state in SQLite so a browser refresh does not erase what happened. Scope editing and live scope checks are built in.

### What I Learned Building It

A few lessons that generalize beyond this project:

**Scope must be code, not vibes.** Prompting an agent to “please stay in scope” is not a control. A deterministic gate that runs before every tool call is.

**The dangerous features are the ones with two yeses.** Anything intrusive should require both a standing policy permission and a per-request confirmation. Those two moments fail independently.

**Report your uncertainty.** Marking findings as confirmed, unconfirmed, or heuristic-only is not a weakness. It is the difference between a report a reviewer trusts and a report they have to re-verify line by line.

**Design for the artifact.** Keeping raw output and an audit log lets you debug false positives, re-run analysis offline, and explain exactly why a finding exists.

**Boring infrastructure earns its keep.** SQLite job state, a per-tool timeout, a token-bucket rate limiter, and a simple run\_id in the audit log solve more real problems than any clever prompt.

### What I’m Building Next

The framework is already useful, but the roadmap is where it gets interesting. Nothing below is shipped yet — this is the honest “future implementations” list.

**1. MITRE ATT&CK mapping.** Findings today carry severity, CWE, CVSS, and EPSS. The next step is mapping observed weaknesses and post-exploitation indicators to ATT&CK techniques and sub-techniques so reports line up with how blue teams already measure coverage.

**2. Richer report exports.** Markdown and JSON are solid for engineers and automation. A PDF/HTML report builder — with an executive summary, a *Top Risk by EPSS* chart, and a clean appendix — makes the output easier to hand to a client or attach to a disclosure.

**3. Authentication and multi-user access for the GUI.** The web console currently has no auth by design for a local lab setup; that is fine on 127.0.0.1 or behind a firewall, but not for shared hosting. Next up: token auth, role separation, per-operator attribution in the audit log, and a read-only viewer role.

**4. Streamable HTTP for the MCP server.** Today the MCP server runs over stdio, which is perfect for a local agent but limits remote use. Adding an authenticated HTTP transport — with scoped tokens and an origin allow-list, not just a bearer secret in a header — would let a laptop-based agent drive a Kali box safely.

**5. Prompt-injection hardening for tool output.** Target responses are untrusted text: a page can contain instructions aimed at the model reading the report. I want to add explicit instruction/data separation, content warnings on scraped bodies, and output tainting so injected text is never surfaced as agent guidance.

**6. Diffable assessments over time.** Right now each scan produces its own report. A lightweight timeline of findings — new, fixed, and regressed — would turn the tool from a point-in-time scanner into continuous assurance, with alerts when a previously fixed issue returns.

**7. Deeper coverage without losing discipline.** More profile work is planned: broader infrastructure checks for Active Directory and cloud identity, authenticated web scanning where credentials are explicitly provided, and additional parsers for tools already in the matrix. Every addition has to pass through the same scope gate, which is the point of the design.

**8. Signed audit trails.** Append-only logs are a good start; chained hashes and optional signing would let a third party verify that a report was generated from the exact commands and artifacts recorded. That is a small change with a big payoff for defensible assessments.

The rule for every item on this list is the same as the rule for everything already shipped: **if a feature makes it easier to act without being allowed to, it does not go in.**

### Try It (Responsibly)

The project is public:

- **Repository:** [https://github.com/Enendugodwin/Bug-Bounty---Kali-Linux-VM](https://github.com/Enendugodwin/Bug-Bounty---Kali-Linux-VM)
- **Deploy:** deploy/install.sh --user sets up a systemd web-GUI service; a Dockerfile and docker-compose.yml are included for hosts with Docker.
- **Run:** python -m src.webgui --port 8080 for the console, python -m src.cli serve for the MCP server.

One warning before you do: this is a tool for **authorized** testing only. If you point it at a target you do not have written permission to test, you are not using it correctly — and the deny-by-default scope gate is there to stop you before you make that mistake.

The code is intentionally modular. Adding a parser means writing a parse\_\<tool>() function and registering it. Adding a profile means extending one orchestrator. Adding a tool means adding it to the allow-list.

If you are building agentic tooling for security work — or any domain where an over-eager agent can cause real damage — I would love to hear how you handle the “agent can do it” versus “agent is allowed to do it” boundary.

*Godwin Enendu is a security engineer focused on detection, automation, and AI-native tooling. Follow for more on building safe agentic systems.*
