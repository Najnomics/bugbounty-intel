# I Automated My Entire Bug Bounty Recon Workflow Into One Open-Source CLI -Here’s How It Works

- **Source URL:** https://medium.com/@n.saivishwaa/i-automated-my-entire-bug-bounty-recon-workflow-into-one-open-source-cli-heres-how-it-works-f858779be3bb?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@n.saivishwaa
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15016 (id 15016)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
I Automated My Entire Bug Bounty Recon Workflow Into One Open-Source CLI — Here’s How It Works

SaiRecon chains 23 tools into a single pipeline so you spend time on vulnerabilities, not setup.

— -

Reconnaissance is the most time-consuming phase of bug bounty hunting — and also the most repetitive. After spending months running the same sequence of tools against every target, I decided to solve it properly.

The result is SaiRecon: an open-source, Python-native CLI that runs 23 recon modules in an intelligent, ordered pipeline and produces a single centralised report. Zero attack code. No payloads. Pure recon.

The Core Problem It Solves

When you receive a new scope, you need to:

1. Enumerate subdomains from multiple sources

2. Resolve which ones are live

3. Probe live hosts for ports, tech stack, security headers, WAFs

4. Crawl for URLs, parameters, and JavaScript endpoints

5. Check for misconfigurations — takeovers, exposed files, weak email security

6. Correlate everything against known CVEs

Doing this manually with individual tools takes hours and produces disconnected output files. SaiRecon does it in one command, feeding each tool’s output into the next.

How the Pipeline Works

sairecon scan target.com

The orchestrator runs three ordered phases:

Phase 1 (Domain-level): WHOIS → DNS → Subdomain enumeration (Subfinder + Assetfinder + Findomain + GitHub Subdomains + crt.sh) → ASN/CIDR mapping → Passive exposure (Shodan/Censys/FOFA via Uncover) → Email security (SPF/DMARC/DKIM/MTA-STS)

Phase 2 (Host-level): Live HTTP probing → Subdomain takeover detection → Port scanning (naabu top-100 + Nmap fingerprinting) → TLS certificate analysis → WAF detection → Security headers audit

Phase 3 (HTTP & vulnerability-level): Technology fingerprinting → WebSocket recon (RFC 6455 + CSWSH assessment) → URL discovery (Katana/GAU/Waybackurls) → Content discovery (FFUF) → Parameter discovery (Arjun) → JavaScript secret scanning → Wayback/robots analysis → Sensitive file probing → Screenshot capture → Breach lookup → NVD/CVE correlation

The key design: each phase passes its discoveries as shared context to the next. Nothing runs blind.

The Module That Surprised Me Most

The NVD correlation module (nvd\_correlate) takes tech fingerprinting output and correlates it against:

1. An offline curated knowledge base of high-severity CVEs (instant, no rate limiting)

2. The live NVD API v2.0 for extended coverage

So if you find Apache 2.4.49, SaiRecon surfaces CVE-2021–41773 (CVSS 9.8) automatically.

Installation

pip install git+[https://github.com/saivishwaa/sairecon.git](https://github.com/saivishwaa/sairecon.git)

sairecon doctor

sairecon scan yourtarget.com

For the full Go-tool experience:

git clone [https://github.com/saivishwaa/sairecon.git](https://github.com/saivishwaa/sairecon.git)

cd sairecon && chmod +x install\_tools.sh && ./install\_tools.sh

Docker and Windows PowerShell options also available.

🔗 GitHub: [https://github.com/saivishwaa/sairecon](https://github.com/saivishwaa/sairecon)

Use only against systems you are authorised to test.
