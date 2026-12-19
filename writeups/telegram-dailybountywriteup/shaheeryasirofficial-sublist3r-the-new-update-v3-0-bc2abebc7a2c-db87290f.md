# Sublist3r

- **Source URL:** https://medium.com/@shaheeryasirofficial/sublist3r-the-new-update-v3-0-bc2abebc7a2c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251001223628/https://medium.com/@shaheeryasirofficial/sublist3r-the-new-update-v3-0-bc2abebc7a2c
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11141 (id 11141)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# *Sublist3r: The New Update (V3.0)*

*Remember the old Sublist3r? The 2015-era Python script that promised full-scope subdomain enumeration and usually delivered one lonely result — www — after a dramatic crash? Yeah. That one. I resurrected it, gave it modern lungs, and built v3.0: a fast, practical, and surprisingly polite recon tool for anyone who does offensive recon, bug bounties, or audits.*

## *Why subdomain enumeration still matters*

*Subdomains are the often-forgotten attack surface:*

- *They host forgotten staging sites, undocumented APIs, single-purpose services, and misconfigured SAML endpoints.*
- *A single orphaned subdomain can leak credentials, expose sensitive endpoints, or provide an easy path for takeover.*
- *Passive enumeration minimizes noise and gives you a reliable map before you go loud with active scans.*

*Sublist3r used to be a decent idea trapped in legacy Python and broken APIs. v3.0 fixes that — and then some.*

## *What I fixed (short version)*

- *Upgraded to* ***Python 3.6+*** *and removed all Python 2 baggage.*
- *Rewrote engines and added modern OSINT sources* ***(Certificate Transparency, updated VirusTotal v3 support, passive DNS engines).***
- *Added* ***JSON output*** *for automation friendliness.*
- *Repaired and modernized the brute-force engine (SubBrute v1.3): better generators, Windows-friendly threading, and sane defaults.*
- *Turned up the performance: smarter threading, modern User-Agent profile, and fewer gratuitous sleeps.*

## *What’s new in v3.0 (quick checklist)*

- *✅ Python 3 support*
- *✅ CertSpotter & Certificate Transparency scraping*
- *✅ BufferOverRun passive DNS engine*
- *✅ VirusTotal v3 integration (set* *VT_API_KEY*
*)*
- *✅* *-j*
 *JSON output*
- *✅ Speed Demon mode (highly parallel)*
- *✅ SubBrute v1.3 for bruteforce enumeration*
- *✅ Clean importable API for scripting*

## *Installation & first runs*

*Clone, install, run. No drama.*


```
git clone https://github.com/shaheeryasirofficial/Sublist3r.git
cd Sublist3r
pip install -r requirements.txt
```
*Basic enumeration (passive + engines):*


`python sublist3r.py -d example.com -v`
*Bruteforce (use responsibly — throttled and targeted):*


`python sublist3r.py -d example.com -b -t 50`
*Save JSON + text:*


`python sublist3r.py -d example.com -p 80,443 -o example_subs.txt -j`
*Scriptable use:*


```
import sublist3r
subs = sublist3r.main('example.com', threads=40, verbose=False, enable_bruteforce=True)
print(f"Found {len(subs)} subdomains")
```
## *A little bit of engineering detail (for the curious)*

- ***Certificate Transparency (CertSpotter)****: CT logs are gold for finding newly minted hostnames. v3.0 parses certificate entries and extracts SANs and common names reliably, dedupes results, and timestamps each hit for audit purposes.*
- ***Passive DNS engines****: Combining multiple passive DNS sources reduces single-source blind spots and respects rate limits. Results are merged by canonicalization to avoid* *a.example.com*
 *vs* *A.EXAMPLE.COM*
 *duplicates.*
- ***VirusTotal v3****: The v2 API used to choke; v3 is stricter but more stable. If you set* *VT_API_KEY*
 *you’ll get richer historical DNS data.*
- ***Bruteforce improvements****:*
- *Wordlist generators now support wildcard insertion and permutations (e.g.,* *dev-*
*,* *-staging*
*, numeric suffixes).*
- *Threading was reworked to avoid global interpreter lock (GIL) bottlenecks on I/O-bound tasks.*
- *DNS validation uses concurrent lookups with timeouts and exponential backoff to avoid noisy retries.*

## Why resurrect this one, not rewrite the whole ecosystem?

*There are heavyweight tools (Amass, AssetFinder, Aquatone workflows) and they’re great. Sublist3r’s niche is fast, easy, and scriptable recon that you can slot into pipelines without a huge dependency list. Think Swiss Army knife, not sledgehammer.*

*If you liked the original for its simplicity, v3.0 gives you that simplicity back — but with modern reliability.*

## Where to get it and contribute

*Grab it from the repo and please file issues/PRs if you find edge cases or want engine suggestions:*

**Repo:** [https://github.com/shaheeryasirofficial/Sublist3r](https://github.com/shaheeryasirofficial/Sublist3r)

*Star if it saved you time. Open issues if you find bugs. PRs welcome for more engines (Shodan? maybe later — rate limits are a nightmare).*

## Closing note

*Fixing Sublist3r felt like therapy with a soldering iron. The codebase had good bones but was stuck in 2015. v3.0 is the version I want in my toolkit: fast, dependable, and useful whether you’re triaging an engagement or hunting for forgotten assets. Run it. Improve it. And if it finds a juicy staging site for you, buy me a coffee. You know where my repo is. 🚀*
