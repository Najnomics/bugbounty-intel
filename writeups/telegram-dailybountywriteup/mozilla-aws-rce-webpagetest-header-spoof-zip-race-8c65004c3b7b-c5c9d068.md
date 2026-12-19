# Mozilla AWS RCE

- **Source URL:** https://masimshahzad.medium.com/mozilla-aws-rce-webpagetest-header-spoof-zip-race-8c65004c3b7b
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15053 (id 15053)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How Assetnote chained a spoofed Fastly IP header and a post-extraction cleanup race into RCE on Mozilla’s AWS network.

This Mozilla AWS RCE case shows how two seemingly small shortcuts — trusting a proxy IP header and cleaning uploaded files *after* writing them to disk — combine into remote code execution. In November 2017, Assetnote researchers Shubham Shah and Mathias discovered unauthenticated WebPageTest instances on Mozilla’s AWS environment and audited the open-source PHP codebase into a zero-day RCE chain, earning a $500 bounty and an upstream fix.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Zero-day Remote Code Execution via IP header spoofing and post-extraction TOCTOU race condition
- **CWE (analytical mapping, not source-reported):** CWE-367 (Time-of-Check Time-of-Use Race Condition), CWE-290 (Authentication Bypass by Spoofing), CWE-434 (Unrestricted Upload of File with Dangerous Type)
- **CVE:** Not reported
- **CVSS / Severity:** Not reported
- **Bounty:** $500 (Mozilla bug bounty program)

### How the Mozilla AWS RCE Chain Worked

Assetnote’s attack-surface monitoring located two unauthenticated WebPageTest deployments in Mozilla’s staging and dev AWS accounts. Auditing the PHP source uncovered three interacting weaknesses:

1. **Spoofable localhost check:** workdone.php restricted ZIP result uploads to 127.0.0.1, checking $\_SERVER\['REMOTE\_ADDR'\]. However, common.inc unconditionally overwrote REMOTE\_ADDR whenever an incoming request supplied the FASTLY-CLIENT-IP header—even when the request did not arrive through Fastly.
2. **Direct extraction into a web-served directory:** Once a caller obtained a valid test ID and spoofed 127.0.0.1, workdone.php extracted an uploaded ZIP archive straight into the web-accessible test result folder.
3. **Cleanup after extraction (TOCTOU):** Only later in the request lifecycle did SecureDir() scan the folder and delete dangerous extensions such as .php. That gap created a classic race window where concurrent requests could invoke an extracted PHP script before SecureDir() unlinked it.

WebPageTest patched the issues upstream on January 17, 2018.

### Business Impact

Code execution on a staging or dev AWS host exposes IAM instance roles, internal VPC services, and deployment secrets. Unauthenticated performance-testing tools are frequent entry points because teams treat them as harmless utilities rather than internet-facing attack surface.

### Developer Fixes and Defense-in-Depth

Never trust forwarded-IP headers unless the direct socket peer is a verified reverse proxy, and always validate archive entries *before* writing them to disk — never extract untrusted archives into an executable webroot:

import os, zipfile

TRUSTED\_PROXIES = {"10.0.0.5"}

ALLOWED\_EXTS = {".json", ".txt", ".png", ".jpg"}

def resolve\_client\_ip(socket\_ip, header\_ip):

if socket\_ip in TRUSTED\_PROXIES and header\_ip:

return header\_ip.strip()

return socket\_ip

def safe\_extract\_zip(zip\_path, dest\_dir):

real\_dest = os.path.realpath(dest\_dir)

with zipfile.ZipFile(zip\_path) as zf:

for info in zf.infolist():

ext = os.path.splitext(info.filename)\[1\].lower()

target = os.path.realpath(os.path.join(real\_dest, info.filename))

if not target.startswith(real\_dest + os.sep) or ext not in ALLOWED\_EXTS:

raise ValueError(f"Blocked archive entry: {info.filename}")

zf.extractall(real\_dest)

Serve uploaded artifacts from a non-executable object store or static domain with script execution disabled.

### Key Takeaways

1. **Validate before writing, never after:** Post-extraction cleanup creates a guaranteed race window under concurrent traffic.
2. **Gate proxy headers on peer IP:** Only accept X-Forwarded-For or FASTLY-CLIENT-IP from known edge proxy subnets.
3. **Require auth on internal tools:** Staging and diagnostic utilities exposed to the internet still hold real cloud blast radius.

*Source credit: Original disclosure by Shubham Shah (with Mathias; Assetnote), Discovering a zero day and getting code execution on Mozilla’s AWS Network (Mar 19, 2019); discovered via Awesome-Bugbounty-Writeups. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: another real bug bounty case. Follow @masimshahzad for daily bug bounty breakdowns.
