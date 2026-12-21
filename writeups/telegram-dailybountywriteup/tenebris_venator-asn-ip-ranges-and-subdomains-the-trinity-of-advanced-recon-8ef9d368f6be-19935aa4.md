# ASN, IP Ranges, and Subdomains

- **Source URL:** https://medium.com/@Tenebris_Venator/asn-ip-ranges-and-subdomains-the-trinity-of-advanced-recon-8ef9d368f6be?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905213950/https://medium.com/@Tenebris_Venator/asn-ip-ranges-and-subdomains-the-trinity-of-advanced-recon-8ef9d368f6be
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10076 (id 10076)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **ASN, IP Ranges, and Subdomains: The Trinity of Advanced Recon!**

## 👋 Hey hacker friends, how are you?

Today I want to share how I do a very important step during my recon.

In bug bounty and penetration testing, your ability to map the target’s true surface area often determines whether you find a vulnerability — or miss it entirely. Most researchers focus on subdomains and forget that organizations expose much more through **ASNs, IP ranges, and forgotten infrastructure**.

In this article, we’ll break down how **ASN (Autonomous System Numbers)**, **IP ranges**, and **subdomains** can help you **pivot and expand your attack surface**, using powerful tools like asnmap, massdns, and more.

## 🔎 What is an ASN?

An **ASN (Autonomous System Number)** represents a block of IPs managed by a single entity (like a company, ISP, or university). Large organizations often have **entire networks registered under one or more ASNs**.

## ✅ Why ASNs Matter in Recon

- They help you **identify IP space** controlled by a company.
- You can discover **unregistered assets** (non-resolving IPs, legacy systems, forgotten apps).
- They are a **pivot point**: from one domain to entire networks.

## 🔍 How to Find an ASN

You can look up an organization’s ASN manually:

whois example.com | grep “OriginAS”

Or visit [https://bgp.he.net/](https://bgp.he.net/) and search by domain or company name.

You can also use

asnmap -d example.com

This will resolve the domain and pull ASN info automatically.

## 🌐 IP Ranges — The Next Pivot

Once you identify the ASN, you can collect all IP ranges (CIDRs) associated with it.

## 🛠 Extracting IP Ranges from ASN

### Using asnmap:

asnmap -a AS15169 -silent

*(Replace AS15169 with your target ASN — that one belongs to Google.)*

### Using RADb:

whois -h whois.radb.net — ‘-i origin AS15169’ | grep ^route

This will give you all the IP ranges registered under that ASN.

## 🔁 How to Use IP Ranges

Once you have the IPs, you can:

**Port scan** them with Nmap or RustScan:

nmap -p 80,443,8080 -Pn -n -T4 8.8.8.0/24

- **Reverse DNS scan** to find subdomains:
- Tools: dnsx, massdns, or reconftw
- **VHost fuzzing**: in cloud setups, many domains share the same IP. Tools like vhostscan help.

## 🌍 Subdomains — The Familiar, Yet Essential

Subdomains remain crucial, especially when **combined with ASN and IP recon**.

## 🔍 How to Find Subdomains

Use a combination of passive and brute-force techniques:

subfinder -d target.com -all

To dig deeper:

amass enum -passive -d target.com

Once you have the list, resolve them using:

dnsx -l subs.txt -resp -a

Now, **pivot again**: take the resolved IPs, map them to ASN, find more ranges, and repeat. This loop often leads to **shadow infrastructure** or **forgotten staging environments**.

## 🔄 Chaining Everything: Practical Workflow

1. **Start with a domain** → Find ASN via asnmap.
2. **Get IP ranges** from ASN.
3. **Port scan / reverse DNS** on those IPs.
4. **Enumerate subdomains** from those results.
5. **Repeat the process** for discovered domains and IPs.

Each pivot gives you more surface, more targets — and more chances of finding vulnerabilities.

## 🧰 Recommended Tools

**Tool**

**Purpose**

asnmap

Get ASN and associated IPs

amass

Passive subdomain enumeration

subfinder

Fast subdomain enumeration

massdns

High-performance DNS resolver

nmap

Port scanning

dnsx

Resolve and filter subdomains

vhostscan

Virtual host fuzzing

## 🧠 Final Thoughts

If you’re stuck in a recon rut — scanning the same domains everyone else is — it’s time to pivot deeper. **ASNs and IP ranges** open up a world of forgotten services, internal dashboards, and legacy systems. When combined with smart subdomain enumeration, this trinity becomes a **powerful recon methodology**.

Recon isn’t about how many tools you run — it’s about how smartly you pivot.

## 📜 Conclusion

That’s it for today, hacker friends! If you enjoyed this write-up, don’t forget to **clap, share, and follow** for more content like this.

Thanks for reading — **happy hunting!**
