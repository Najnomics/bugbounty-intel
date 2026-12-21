# domainsniffer

- **Source URL:** https://medium.com/@ashishkrishnanvs/domainsniffer-a-bash-powered-subdomain-extraction-tool-for-osint-and-bug-bounty-recon-ac8026449d2f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905090454/https://medium.com/@ashishkrishnanvs/domainsniffer-a-bash-powered-subdomain-extraction-tool-for-osint-and-bug-bounty-recon-ac8026449d2f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9755 (id 9755)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# domainsniffer: A Bash-Powered Subdomain Extraction Tool for OSINT and Bug Bounty Recon

**Keywords:** domain enumeration, crt.sh, OSINT, bug bounty recon, subdomain discovery, bash tools, information gathering, open-source intelligence, cybersecurity tools

## Introduction

In the fast-paced world of cybersecurity, having reliable tools for information gathering is crucial. Whether you’re an OSINT investigator, bug bounty hunter, or penetration tester, domain and subdomain enumeration is often your starting point. This is where `domainsniffer`, a lightweight Bash tool, becomes invaluable.

`domainsniffer` is built to streamline subdomain discovery from [crt.sh](https://crt.sh/) and other URLs. It automates the tedious parts of extracting, cleaning, and filtering domain names—providing a ready-to-use domain list in seconds.

## What is domainsniffer?

`domainsniffer` is a command-line tool that extracts domains and subdomains from certificate transparency logs or live web pages. It's especially useful when analyzing crt.sh queries, a goldmine for discovering SSL certificates and associated subdomains.

This tool is ideal for:

- OSINT professionals seeking public domain insights
- Bug bounty hunters performing surface enumeration
- Red teamers mapping attack surfaces
- Security researchers automating recon workflows

## Features at a Glance

- ✨ **Easy-to-use CLI**
- 🔗 Accepts `crt.sh` URLs or any standard web URL
- 📄 Outputs to timestamped files for easy tracking
- 📂 Supports `--base` and `--filter` options for precise results
- ♻️ Removes wildcard prefixes like `*.` from domains
- 🛠️ Built-in deduplication and cleaning
- ✅ Saves excluded domains for audit/reference
- ❓ Integrated help and usage menu

## Installation

[https://github.com/Ashsih10/domainsniffer](https://github.com/Ashsih10/domainsniffer)

To install `domainsniffer` globally:

```
git clone https://github.com/Ashish10/domainsniffer.git
cd domainsniffer
chmod +x domainsniffer
sudo mv domainsniffer /opt
```
Now you can run it from anywhere using:

`domainsniffer [options] <URL>`
## Requirements

Install the following utilities if not already present:

`sudo apt install wget grep sed coreutils`
## How It Works

Here’s a breakdown of what happens when you run `domainsniffer`:

1. **Download** the specified webpage (e.g., crt.sh search result).
2. **Extract** all strings that look like domain names.
3. **Remove duplicates** using `sort` and `uniq`.
4. **Clean** wildcards like `*.example.com` to `example.com`.
5. **Filter** domains with user-defined patterns (optional).
6. **Store** results in organized, timestamped files.

Each run creates a directory structure like:

```
output/<domain>/
├── raw_<timestamp>.txt
├── domains_extracted_<timestamp>.txt
├── unique_domains_<timestamp>.txt
├── clean_domains_<timestamp>.txt
├── final_domains_<timestamp>.txt
├── excluded_domains_<timestamp>.txt
```
## Usage Examples

it will be good that you search for the webpage first and see if it is showing the result then add the url to the tool

## Basic Extraction

`domainsniffer 'https://crt.sh/?q=netflix.com'`
## Save to Custom Directory

`domainsniffer -o recon 'https://crt.sh/?q=google.com'`
## Base Domain Filtering

`domainsniffer -b google.com 'https://crt.sh/?q=google.com'`
Only domains and subdomains matching `google.com` will be retained.

## Wildcard Filtering (Exclusion)

`domainsniffer -f '*.google.com.*' 'https://crt.sh/?q=google.com'`
Removes domains like `cdn.google.com.br`, `mail.google.com.hk`, etc.

## Combine Filters

`domainsniffer -b google.com -f 'google.com.*' 'https://crt.sh/?q=google.com'`
Retains only base and subdomains, excluding regional TLDs like `google.com.hk`.

## Filter Pattern Reference

Pattern Effect `google.com` Removes `google.com` and direct subdomains `*google.com` Removes only subdomains of `google.com`, not the domain itself `google.com.*` Removes regional domains like `google.com.br`, `google.com.au` `*.google.com.*` Removes both subdomains and TLD variants `*.gov.*` Removes any subdomain across government TLDs (e.g., `cia.gov.us`)

These patterns are interpreted as regular expressions and applied to the cleaned domain list.

## Practical Use Cases

## Bug Bounty Recon

Running recon on a large target like `tesla.com`?

`domainsniffer -b tesla.com -f '*.tesla.com.*' 'https://crt.sh/?q=tesla.com'`
Clean list, no duplicates, and no noisy TLD variants.

## OSINT Investigations

Analyzing digital footprint of a government organization:

`domainsniffer -f '*.gov.*' 'https://crt.sh/?q=gov'`
Filter out irrelevant subdomains to focus on your target.

## Why Choose domainsniffer?

Unlike bulky recon tools, `domainsniffer` is:

- **Lightweight** — written entirely in Bash
- **Offline-friendly** — no API keys or subscriptions
- **Hackable** — customize it to suit your workflow
- **Fast** — get results in seconds, not minutes

## Conclusion

If you’re into OSINT, bug bounty recon, or penetration testing, `domainsniffer` is an indispensable tool. With support for base domain matching, wildcard exclusion, and clean output handling, it empowers you to perform targeted domain enumeration efficiently.

**Try it today, and add it to your recon toolbox.**
