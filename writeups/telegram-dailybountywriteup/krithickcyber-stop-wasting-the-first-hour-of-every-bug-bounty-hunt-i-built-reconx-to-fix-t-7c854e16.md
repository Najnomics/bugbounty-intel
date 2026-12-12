# Stop Wasting the First Hour of Every Bug Bounty Hunt — I Built ReconX to Fix That.

- **Source URL:** https://medium.com/@krithickcyber/stop-wasting-the-first-hour-of-every-bug-bounty-hunt-i-built-reconx-to-fix-that-ccdce8a09bf2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260519134810/https://medium.com/@krithickcyber/stop-wasting-the-first-hour-of-every-bug-bounty-hunt-i-built-reconx-to-fix-that-ccdce8a09bf2
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13489 (id 13489)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Stop Wasting the First Hour of Every Bug Bounty Hunt — I Built ReconX to Fix That.

*From subdomain enumeration to GraphQL introspection — one command, seven phases, everything organized.*

You know the first hour of any bug bounty engagement. New target lands in your inbox. You open a terminal, start running subfinder, then DNS resolution, then port scan, then HTTP fingerprinting, then API discovery. Each tool in a separate window. Output scattered across files. Half an hour gone and you have not tested a single endpoint yet.

I got tired of that workflow. So I built ReconX.

## What Is ReconX

ReconX is a 7-phase automated recon framework for pentesters and bug bounty hunters. One command against a target domain runs the entire pipeline — subdomain enumeration through content discovery — and prints live findings as they are discovered, then summarizes everything in clean tables at the end.

bash

`python main.py --target example.com`
That is it. Seven phases run automatically in sequence.

## The 7 Phases

**Phase 1 — Subdomain Enumeration** Pulls from crt.sh certificate transparency logs, runs DNS brute force against a wordlist, and integrates external tools — subfinder, findomain, assetfinder — if they are installed. More sources, more subdomains, more attack surface.

**Phase 2 — DNS Resolution** Resolves every discovered subdomain to an IP address and drops dead hosts. No point running five more phases against a subdomain that does not resolve.

**Phase 3 — Port Scanning** Socket-based scan across 20 common web and API ports. Fast, lightweight, no nmap dependency. Non-web hosts — SMTP, MX, NS — are automatically skipped after this phase so you do not get timeout storms on mail servers.

**Phase 4 — HTTP Fingerprinting** Server identification, WAF detection, tech stack fingerprinting, missing security headers, and cookie analysis across every live host. This is where you find out if Cloudflare is in the way before you start fuzzing.

**Phase 5 — API Endpoint Discovery** Hunts for Swagger and OpenAPI documentation, extracts endpoints from JavaScript files, and runs path fuzzing. This phase consistently finds endpoints that are not linked anywhere in the UI.

**Phase 6 — GraphQL Detection** Probes 7 common GraphQL paths and tests introspection on every one. Open GraphQL introspection is still shockingly common and often leads to full schema disclosure — mutations, queries, internal types — in one request.

**Phase 7 — Content Discovery** robots.txt parsing, sensitive path checks — `/.env`, `/.git/config`, `/actuator`, `/admin` — and `.well-known` endpoint enumeration. This is where exposed git repos and environment files show up.

## What Makes It Different

**Everything runs async.** Built on httpx with async/await throughout — not threads blocking each other, actual async I/O. Scans that used to take an hour finish in minutes.

**WAF-aware by design.** HTTP fingerprinting runs before any fuzzing. If a WAF is detected, you know before you start hammering endpoints and getting your IP burned.

**Live output as findings are discovered.** Status codes are color-coded in real time — green for 2xx, yellow for 3xx, red for 5xx. You see interesting findings the moment they hit.

**Graceful Ctrl+C.** Interrupt a scan mid-run and partial results still print. If you set `--output`, the JSON saves before the process exits. No lost work.

**JSON export for everything.** Every finding — subdomains, live hosts, open ports, fingerprints, API endpoints, GraphQL findings, sensitive paths — goes into a structured JSON file you can pipe into other tools.

## Installation

bash

```
git clone https://github.com/KrItHiCk007/ReconX.git
cd ReconX
pip install -r requirements.txt
```
Python 3.10+ required. Optional external tools — subfinder, findomain, assetfinder — are detected at runtime and used automatically if they are in your PATH.

## Usage Examples

bash

```
# Standard scan
python main.py --target example.com
```
\# Fast — no brute force, higher threads, save output

python main.py --target example.com --no-brute --threads 200 --output results.json# Deep — more subdomains, longer timeout

python main.py --target example.com --max-subdomains 5000 --timeout 10# Run specific modules only

python main.py --target example.com --modules subdomain dns ports http

## Sample Output

After a scan, ReconX prints five summary tables:

Live hosts with IP, open ports, server, WAF, tech stack, and missing security headers count.

API endpoints found — Swagger docs, JS-extracted paths, fuzzed results, unauthenticated count.

GraphQL findings — which hosts have introspection open and how many types were enumerated.

A Critical Findings panel — exposed paths returning 200, open GraphQL introspection, unauthenticated endpoints.

Scan statistics — totals and elapsed time.

GitHub — **https://github.com/KrItHiCk007/ReconX**

Built for authorized targets only. Star it if it saves you time. 🔍

**Tags:** `Bug Bounty` `API Security` `Cybersecurity` `Ethical Hacking` `Web Security`
