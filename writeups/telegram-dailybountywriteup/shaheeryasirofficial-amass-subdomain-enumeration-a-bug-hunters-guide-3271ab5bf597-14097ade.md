# Amass Subdomain Enumeration

- **Source URL:** https://medium.com/@shaheeryasirofficial/amass-subdomain-enumeration-a-bug-hunters-guide-3271ab5bf597?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250910152950/https://medium.com/@shaheeryasirofficial/amass-subdomain-enumeration-a-bug-hunters-guide-3271ab5bf597
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9717 (id 9717)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Amass Subdomain Enumeration : A Bug Hunter’s Guide

Alright, fellow digital explorers! Ever feel like you’re hunting for buried treasure online, but all you have is a rusty shovel? When it comes to bug bounty hunting or pen-testing, finding every nook and cranny of a company’s online presence is *crucial*. That’s where **Amass** swoops in, turning your rusty shovel into a high-tech metal detector for subdomains.

Amass isn’t just some fancy scanner; it’s a full-blown intelligence agency for uncovering an organisation's digital footprint. It uses all sorts of clever tricks to sniff out those hidden online assets. In this guide, we’re going to dive into some of Amass’s best moves, showing you how it can make your recon game seriously strong.

## Why Amass is Your New Best Friend

Before we get our hands dirty with commands, let’s talk about why Amass is a total game-changer:

- **It Finds EVERYTHING (Well, Almost!):** Amass doesn’t just scratch the surface. It combines tons of different techniques — from peeking at public records to smart guessing games — to unearth way more subdomains than simpler tools.
- **It Thinks Like a Spy:** This tool goes beyond just listing subdomains. It helps you map out an organisation's entire online world, giving you crucial context for finding those juicy vulnerabilities.
- **It’s Super Flexible:** Whether you need to be a quiet ninja or a bit more “in your face,” Amass has modes for every situation.

## 1. Passive Subdomain Enumeration: The Sneaky Approach

When you need to be as silent as a whisper, passive enumeration is your go-to. Amass pulls this off by checking out publicly available info from various threat intelligence sources and APIs. Think of it like looking up public records without actually knocking on anyone’s door.

`amass enum -d target.com -passive -o passive.txt`
This command acts like a digital detective, gathering data from sources that have already indexed `target.com`'s subdomains. It's super safe, keeps you off the radar (no direct DNS lookups from Amass itself!), and it's perfect for getting that initial lay of the land.


## 2. Active + Passive (Hybrid): The Full Recon Sweep

For a truly thorough hunt, you’ll want to mix your sneaky passive tactics with some more direct approaches. This hybrid method usually uncovers a mountain more subdomains.

`amass enum -d target.com -o all.txt`
This command goes all in, combining passive checks with active brute-forcing, scraping, and direct DNS lookups.

**Heads up!** This mode **can trigger alerts**. Only use it when you have *clear permission* to perform active reconnaissance on your target. Seriously, don’t get yourself in trouble!


## 3. Bruteforce Subdomains with a Wordlist: The Educated Guessing Game

Sometimes, you need to go beyond what’s publicly known and try to *guess* potential subdomains. That’s where brute-forcing comes in, like a well-informed guessing game.

`amass enum -d target.com -brute -w wordlist.txt -o brute.txt`
To get the best results, use carefully chosen wordlists. I’d recommend starting with:

`SecLists/Discovery/DNS/bitquark.txt`

`commonspeak2-wordlists/subdomains.txt`

This command will try to find new subdomains like `dev.target.com` or `vpn.target.com` that might not be publicly listed. It's like finding secret doors!


## 4. Recursive Enumeration: Digging for Deeper Secrets

Amass is smart enough to go down the rabbit hole. If it finds subdomains confirmed by multiple sources or IPs, it’ll dig even deeper. This helps you unearth those really nested subdomains.

`amass enum -d target.com -o recursive.txt -brute -src -ip -active -min-for-recursive 2`
This mode helps you spot complex structures like `prod.dev.target.com` or `test.api.dev.target.com`. Often, these are forgotten or internal assets that could be goldmines for vulnerabilities.


## 5. DNS Resolution + IP Output: Getting Ready for the Next Move

Once you have a list of subdomains, you’ll usually want their corresponding IP addresses. This is super handy for feeding into other network scanning tools.

`amass enum -d target.com -ip -o resolved.txt`
The output from this command is like a shopping list for your next steps. You can directly feed it into tools like `masscan`, `nmap`, `httprobe`, `httpx`, and more, quickly showing you which hosts are alive and what ports are open.


## 6. Infrastructure Mapping (CIDR, ASN): Understanding the Big Picture

Amass isn’t just about subdomains; it also helps you understand the larger network landscape of your target. Think of it as drawing a map of their entire digital kingdom, including CIDR blocks and ASNs.

`amass intel -org "Target Corp" -whois -asn -o infra.txt`
This command gathers network block info from Whois and ASN (Autonomous System Number) data from registries like RIPE and ARIN.


You can even take these results and use them to find more external assets within those identified ranges:

Bash

`amass enum -df domains.txt -ip -cidr 1.2.3.0/24 -asn 12345 -o external-assets.txt`
This lets you target your scans more precisely.


## 7. Chaining With Other Tools: The Recon Pipeline Power-Up

Amass really shines when you plug it into your existing recon workflow. It’s like building a high-powered assembly line for finding bugs. Here are a couple of cool examples:

**Feeding to httpx (to find live websites):**

`cat all.txt | httpx -title -status-code -tech-detect -o alive.txt`
This command takes all the subdomains Amass found and passes them straight to `httpx`. `httpx` then quickly checks which ones are actually live websites, grabbing their titles, status codes, and even telling you what tech they're running. Super efficient!


*Feeding IPs to nmap (for port scanning):*

```
amass enum -d target.com -ip -o ips.txt
nmap -iL ips.txt -p- --open -oN nmap-output.txt
```
First, you get a list of all those juicy IPs from Amass, and then you tell `nmap` to scan every single port on those machines. Talk about a thorough checkup!


## 8. Output Formats: Easy Integration

Amass can dish out its results in different flavors, making it a breeze to plug into your other tools and custom scripts. **JSON** is especially sweet for this.

```
amass enum -d target.com -json output.json
amass db -show target.com -json
```
Why JSON? Because it’s super easy to parse automatically. You can feed it into tools like Elastic/Logstash for deep data analysis, custom Burp extensions, or any automated recon pipeline you’ve cooked up.


## 9. Advanced Modes: Customizing Your Hunt

Amass also has some clever advanced options for when you want to get really specific.

*Using your own config (for even richer intel):*

`amass enum -d target.com -config ~/.config/amass/config.ini -o all-rich.txt`
By setting up a custom configuration file, you can plug in your API keys for various threat intelligence services. This just means Amass can grab *even more* data, giving you a deeper look.


*Using In-Scope domains (for bug bounty hunters):*

`amass enum -df inscope.txt -o all-scope.txt`
This is a godsend for bug bounty work! If you have a list of specifically “in-scope” domains, Amass will focus its efforts only on those, keeping you perfectly aligned with the program rules.


## 10. Bonus: DNS Permutation Mode (Dangerous but Powerful!)

For the truly fearless bug hunters, Amass has a “permutation” mode. It’s like taking a creative guess at subdomains that are often missed by standard methods.

`amass enum -d target.com -active -src -ip -brute -o permutations.txt`
What does it find? This mode generates clever variations based on common patterns and what it’s already found, potentially revealing oddities like `dev-login.target.com` or `api-stage-login.target.com`.

**A big word of warning here:** This mode is *very* active and can be noisy. Use it with extreme caution and *only* when you have explicit permission to be so aggressive. You’ve been warned!


## The Bottom Line

Amass isn’t just about finding subdomains; it’s a complete recon powerhouse that can seriously level up your bug bounty and penetration testing game. By mastering these commands and understanding its different modes, you’ll uncover a much broader range of digital assets, dramatically increasing your chances of finding those critical vulnerabilities.
