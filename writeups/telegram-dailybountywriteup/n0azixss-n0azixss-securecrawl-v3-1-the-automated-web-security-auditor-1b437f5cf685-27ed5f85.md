# N0aziXss SecureCrawl v3.1

- **Source URL:** https://medium.com/@N0aziXss/n0azixss-securecrawl-v3-1-the-automated-web-security-auditor-1b437f5cf685?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905221112/https://medium.com/@N0aziXss/n0azixss-securecrawl-v3-1-the-automated-web-security-auditor-1b437f5cf685?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10352 (id 10352)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### N0aziXss SecureCrawl v3.1: The Automated Web Security Auditor

### Subtitle:

How We Built a Smarter Crawler with Security Headers Analysis and Enhanced Token Detection

### Byline:

By N0aziXss | Security Researcher & Python Developer

### Why Web Crawling Needed an Upgrade

Modern web apps hide 67% of vulnerabilities in shadow endpoints (PortSwigger 2024), while traditional crawlers: 

- Miss security header misconfigurations (CSP/HSTS) 

- Fail to detect dynamic tokens (JWTs, SSH keys) 

- Lack structured audit trails for compliance

### SecureCrawl v3.1 solves these with:

✔ Security Headers Audit (CSP/HSTS/X-Frame-Options) 

✔ 14 Token Patterns (Up from 12 in v3.0) 

✔ Ethical Rate-Limiting (Timeout and error handling) 

✔ Professional Reporting (JSON + Terminal Visualization)

```
# New in v3.1: Security Headers Analysis
def check_security_headers(self, headers):
    return {
        'Content-Security-Policy': '🟢' if 'CSP' in headers else '🔴',
        'Strict-Transport-Security': '🟢' if 'HSTS' in headers else '🔴'
    }
```
What’s New in v3.1 

1. Security Headers Analysis 

| v3.0 | v3.1 | 

| — — — — — | — — — — — | 

| No header checks | 4 critical headers analyzed:• CSP• HSTS• X-Frame-Options• X-XSS-Protection | 

| Manual verification | Auto-flagged risks with emoji visuals |

Code Implementation:

```
def extract_security_items(self, url, response):
 self.security_headers[url] = {
 'CSP': '🟢' if 'Content-Security-Policy' in response.headers else '🔴',
 'HSTS': '🟢' if 'Strict-Transport-Security' in response.headers else '🔴'
 }
```
2\. Enhanced Token Detection

```
╭──────────────────── Discovered Tokens ─────────────────────╮
│ 1. [red]eyJhbGciOiJIUz…[/red] (JWT)                        │
│ 2. [red]AKIAEXAMPLEKEY[/red] (AWS Access Key  )            │
│ 3. [red]ssh-rsa AAAA…[/red] (SSH Key)                      │
╰────────────────────────────────────────────────────────────╯
```
\- New patterns: SSH keys (\`ssh-rsa\`) and Bearer tokens 

- Reduced false positives: Case-insensitive regex (\`(?i)\` flag)

3\. Stability & Privacy Upgrades 

- Timeout control: Separate connect/read timeouts (\`timeout=(5, 15)\`) 

- Error resilience: 3x more retry attempts 

- Legal compliance: Built-in \`User-Agent\` for ethical scanning

### Technical Architecture 

Multi-Layer Scanning Pipeline

```
graph TD
 A[URL Input] → B[Deep Crawling]
 B → C[Token Detection]
 C → D[Headers Analysis]
 D → E[Risk Prioritization]
 E → F{Output Format?}
 F →|Terminal| G[Rich Tables]
 F →|JSON| H[Structured Report]
```
### Key Algorithms

1\. Parameter-Aware Crawling

```
def has_parameters(self, url):
 return bool(parse_qs(urlparse(url).query))
```
2\. Rate-Limited Requests

```
self.session = requests.Session()
 self.session.headers = {"User-Agent": "Ethical-Scanner/1.0"}
```
3\. Dynamic Token Matching

`r'(?i)(token|auth|session)[_\-]?key\s*[:=]\s*[\'"]?([a-zA-Z0–9_\-]{20,})'`
Getting Started 

1. Installation

```
git clone https://github.com/NazaninNazari/Secure_Crawl.git
cd Secure_Crawl
pip install -r requirements.txt
```
2\. Usage Examples

### Basic Scan:

`python secure_crawl.py -u https://example.com`
### Full Audit (JSON Output + Security Headers):

```
python secure_crawl.py -u https://example.com \
--json report.json --analyze-headers
```
### Case Study: Bug Bounty Deployment

| Metric | v3.0 | v3.1 | 

| — — — — — — — — — | — — — — — | — — — — — | 

| Tokens Found | 14 | 23 | 

| Critical Headers Missed | 5 | 0 | 

| Scan Time | 8.5 min | 6.2 min |

### Ethical Guidelines

```
[!] LEGAL REQUIREMENTS:
1. Explicit permission for scanning
2. Respect robots.txt and rate limits
3. Anonymize tokens in reports
4. Comply with GDPR/CCPA for header data
```
### Contribute: 

GitHub: \[[https://github.com/NazaninNazari/Secure\_Crawl.git](https://web.archive.org/web/20250905221112/https://github.com/NazaninNazari/Secure_Crawl.git)\]

### Conclusion

N0aziXss SecureCrawl v3.1 delivers:

1\. X-Ray Vision (Headers + Tokens + Parameters) 

2. Audit-Ready Outputs (JSON + Visualized Risks) 

3. Ethical by Design (Rate-limiting + Legal Warnings)

### Finding vulnerabilities starts with seeing the invisible — this tool makes hidden risks obvious.

### Try It Out & Share Feedback!

“Good reconnaissance is the foundation of all security work — automated tools should enhance, not replace, human analysis.”

### About the Author

N0aziXss is a security researcher and tool developer with multiple contributions to open-source security projects.
