# Master Recon P-1

- **Source URL:** https://medium.com/@janpreet4340/master-recon-p-1-15-ways-of-subdomain-scraping-techniques-my-2-years-of-bug-hunting-experience-c9455a30b520?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906072210/https://medium.com/@janpreet4340/master-recon-p-1-15-ways-of-subdomain-scraping-techniques-my-2-years-of-bug-hunting-experience-c9455a30b520
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9274 (id 9274)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Master Recon P-1: 15+ Ways of Subdomain Scraping Techniques | My 2 Years of Bug Hunting Experience

Hi fellow security enthusiasts! I’m another struggling bug hunter sharing my journey. You might wonder how a struggling bug hunter could provide valuable methodology insights. Trust me — the best approaches often come from those who have struggled because we’ve tried countless methods and refined our techniques through trial and error.

Today, I’m sharing my subdomain enumeration methodology that I’ve developed and refined over the past two years. Let’s dive into these powerful techniques without further delay.

## Common Subdomain Enumeration Tools

## 1. Subfinder

A fast passive subdomain discovery tool that discovers valid subdomains using passive online sources.

`subfinder -d target.com -silent -all -recursive -o subfinder_subs.txt`
## 2. Amass (Passive Mode)

OWASP Amass performs network mapping of attack surfaces and external asset discovery.

`amass enum -passive -d target.com -o amass_passive_subs.txt`
## 3. CRT.sh Query

Leverages certificate transparency logs to find subdomains.

`curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | anew crtsh_subs.txt`
## 4. GitHub Dorking

Searches for subdomains leaking in GitHub repositories.

`github-subdomains -d target.com -t YOUR_GITHUB_TOKEN -o github_subs.txt`
## 5. SubBrute

Brute forces domain names using a wordlist.

`python3 subbrute.py target.com -w wordlist.txt -o brute_force_subs.txt`
## 6. FFuF Subdomain Discovery

Fast web fuzzer that can be used for subdomain enumeration.

`ffuf -u https://FUZZ.target.com -w wordlist.txt -t 50 -mc 200,403 -o ffuf_subs.txt`
## 7. Assetfinder

Finds domains and subdomains related to a given domain.

`echo target.com | assetfinder --subs-only > asset.txt`
## 8. Crtfinder

Another tool that leverages certificate transparency logs.

`python3 crtfinder.py -u target.com -o crtfinder.txt`
## 9. Sublister

Fast passive subdomain enumeration tool.

`sublist3r -d target.com -o sublist3r.txt`
## 10. Subdomainizer

Tool to find subdomains and interesting S3 buckets from JavaScript files.

`python3 SubDomainizer.py -u https://www.target.com -o subdomainizer.txt`
## 11. ShoSubGo

Uses Shodan API to find subdomains (requires API key of Shodan).

```
go run main.go -d target.com -s YourAPIKEY
# OR
go run main.go -f domains_file -s YourAPIKEY
```
## 12. Amass (Brute Force Mode)

OWASP Amass can also be used for brute forcing subdomains.

`amass enum -brute -d target.com -o amass_brute_subs.txt`
## 13. ShuffleDNS

A wrapper around massdns to enumerate valid subdomains using brute forcing.

`echo target.com | shuffledns -w wordlist.txt -r resolvers.txt -mode bruteforce -o shuffledns.txt`
## **Some another ways are :**

## **1. Crunchbase :**

Investigate company acquisitions and subsidiaries through Crunchbase to discover additional domains related to your target.

## **2. ASN Enumeration :**

Autonomous System Numbers are assigned to large networks and can help track down an entity’s IT infrastructure.

1. Use [Hurricane Electric’s BGP Toolkit](http://bgp.he.net/) to find the ASN of your target

2\. Once you have the ASN number, use Amass to collect associated domains:

`amass intel -asn 397153 -o asn_domains.txt`
## **3. Shodan**

Shodan continuously indexes internet-connected devices and services, capturing response data, certificates, and more.

`https://www.shodan.io/search?query=twitch.tv`
## 4. Burp Suite’s Linked Discovery

Burp Suite offers capabilities to discover linked domains and subdomains (I’ll cover this in detail in a future article if there’s interest).

## 5. PugRecon

Try [PugRecon](https://pugrecon.com/) for additional subdomain discovery.

## 6. Favicon Hashing Technique

Favicon hashing is an interesting technique to discover related assets:

1. **What is a favicon?** The image/icon shown on the left side of a browser tab (favicon.ico) is often fetched from different sources/CDNs.
2. **Finding the favicon.ico link:**

- Visit a website with a favicon (e.g., [https://www.microsoft.com](https://www.microsoft.com))
- View the source code and search for “favicon”
- Locate the link where the favicon is hosted (e.g., [https://c.s-microsoft.com/favicon.ico?v2](https://c.s-microsoft.com/favicon.ico?v2=))

**Generate the MurmurHash value:** Use the MurmurHash tool to generate a unique hash for each favicon:

`python3 MurMurHash.py`
### Generating the MurmurHash value:

To generate the MurmurHash value which is unique to each favicon we will use a tool called **MurMurHash.**

**Query Shodan with the hash:** Search Shodan using: `http.favicon.hash:<hash>` with the favicon hash you generated This technique can reveal hundreds or thousands of related assets. For example, a Microsoft favicon hash query might return over 1900 hosts/assets belonging to the organization.

## Final Consolidation

After running all these techniques, consolidate your findings:

```
cat *_subs.txt | sort -u | anew final_subdomains.txt
```
“If you found any syntax issues, Chatgpt them.”

For the links of the tools you can yourself search on github :)

I hope this methodology helps fellow bug hunters, especially those who are still finding their footing in this challenging field. Remember, persistence and thoroughness are key to success!

This article covers just the subdomain scraping portion of reconnaissance. There are many more aspects to comprehensive recon that come after this stage. If you’re interested in learning about those additional techniques, let me know in the comments!
