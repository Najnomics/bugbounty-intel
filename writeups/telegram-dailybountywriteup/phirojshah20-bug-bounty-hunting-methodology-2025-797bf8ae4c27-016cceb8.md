# Bug Bounty Hunting Methodology 2025

- **Source URL:** https://medium.com/@phirojshah20/bug-bounty-hunting-methodology-2025-797bf8ae4c27?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260324073349/https://medium.com/@phirojshah20/bug-bounty-hunting-methodology-2025-797bf8ae4c27
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8354 (id 8354)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Bug Bounty Hunting Methodology 2025**

In the rapidly evolving landscape of cybersecurity, staying ahead requires innovation, adaptability, and a sharp methodology. My **Bug Bounty Hunting Methodology 2025** dives into the refined strategies and tools I’ve developed over years of experience, tailored to uncover vulnerabilities efficiently in modern web applications, APIs, and mobile ecosystems.

## 📜 Table of Contents

Section Description

1. **Reconnaissance Subdomain Enumeration & Initial Scanning**
2. **Discovery HTTP Probing & Asset Discovery**
3. **Enumeration Advanced Techniques & Parameter Discovery**
4. **Testing Vulnerability Assessment**
5. **Two-Eye Approach Explained in Detail**
6. **POC Creation Proof of Concept & Documentation 7**
7. **Reporting Final Report Preparation**

## 1. Reconnaissance and Subdomain Enumeration

## 1.1 Passive Subdomain Enumeration

**🔧 Tools Used:** Subfinder, Amass, CRTSH, GitHub Search

### Subfinder

- **Purpose**: Rapid, passive discovery of subdomains
- **Command**:

`subfinder -d target.com -silent -all -recursive -o subfinder_subs.txt`
### Amass

- **Purpose**: Comprehensive attack surface mapping
- **Command**:

`amass enum -passive -d target.com -o amass_passive_subs.txt`
### CRTSH

- **Purpose**: Monitoring certificate transparency logs
- **Command**:

`curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | anew crtsh_subs.txt` ### GitHub Search

- **Purpose**: Scanning repository contents for subdomains
- **Command**:

`github-subdomains -d target.com -t YOUR_GITHUB_TOKEN -o github_subs.txt`
### Combining Results

`cat *_subs.txt | sort -u | anew all_subs.txt`
## 1.2 Active Subdomain Enumeration

**🔧 Tools Used:** MassDNS, Shuffledns, DNSX, SubBrute, FFuF

### MassDNS

- **Purpose**: High-speed DNS resolution
- **Command**:

`massdns -r resolvers.txt -t A -o S -w massdns_results.txt wordlist.txt`
### Shuffledns

- **Purpose**: Active enumeration of subdomains
- **Command**:

`shuffledns -d target.com -list all_subs.txt -r resolvers.txt -o active_subs.txt`
### DNSX

- **Purpose**: Validating DNS results
- **Command**:

`dnsx -l active_subs.txt -resp -o resolved_subs.txt`
### SubBrute

- **Purpose**: DNS brute-forcing
- **Command**:

`python3 subbrute.py target.com -w wordlist.txt -o brute_force_subs.txt`
### FFuF

- **Purpose**: Fuzzing and web resource discovery
- **Command**:

`ffuf -u https://FUZZ.target.com -w wordlist.txt -t 50 -mc 200,403 -o ffuf_subs.txt`
## 1.3 Handling Specific (Non-Wildcard) Targets

## URL Discovery Tools

### GAU (Get All URLs)

- **Purpose**: Fetch known URLs from various sources
- **Key Features**:
- Pulls from AlienVault, Wayback, Common Crawl
- Handles rate limiting automatically
- Supports multiple target inputs
- **Usage**:

`gau target.example.com | anew gau_results.txt`
### Waybackurls

- **Purpose**: Historical URL discovery from Wayback Machine
- **Key Features**:
- Fast retrieval
- Simple filtering options
- Raw URL output
- **Usage**:

`waybackurls target.example.com | anew wayback_results.txt`
### Katana

- **Purpose**: Smart crawler for modern web applications
- **Key Features**:
- JavaScript parsing
- Crawling customization
- Automatic handling of SPAs
- **Usage**:

`katana -u target.example.com -silent -jc -o katana_results.txt`
### Hakrawler

- **Purpose**: Web crawler focused on security testing
- **Key Features**:
- JavaScript file discovery
- Depth control
- Custom header support
- **Usage**:

`echo "https://target.example.com" | hakrawler -depth 2 -plain -js -out hakrawler_results.txt`
## Advanced Enumeration Techniques

### Cloud Asset Discovery

CloudEnum

- **Purpose**: Multi-cloud asset discovery
- **Key Features**:
- Supports AWS, Azure, Google Cloud
- Custom keyword generation
- Automated bruteforcing
- **Usage**:

`cloud_enum -k target.com`
AWSBucketDump & S3Scanner

- **Purpose**: AWS S3 bucket discovery and analysis
- **Usage Guidelines**:
- Always respect bucket permissions
- Document findings carefully
- Follow responsible disclosure

### Network Analysis

Reverse DNS

- **Purpose**: Domain to IP mapping
- **Usage**:

`dnsx -ptr -l resolved_subs.txt -resp-only -o reverse_dns.txt`
ASN Enumeration

- **Purpose**: Network range discovery
- **Usage**:

`amass intel -asn <ASN_NUMBER> -o asn_results.txt`
## Results Validation

- **Purpose**: Verify live targets
- **Usage**:

`cat all_subs.txt | httpx -silent -title -o live_subdomains.txt`
\[Best Practices\]

1. Combine passive and active enumeration results for better coverage.
2. Use multiple tools to cross-validate findings.
3. Generate custom wordlists tailored to the target’s context.
4. Respect rate limits to avoid detection or blocking.
5. Organize and document findings meticulously.

Next Recon step is in upcoming section
