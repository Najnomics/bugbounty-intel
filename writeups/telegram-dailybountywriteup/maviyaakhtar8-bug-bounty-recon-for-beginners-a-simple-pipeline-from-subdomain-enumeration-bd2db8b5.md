# Bug Bounty Recon for Beginners

- **Source URL:** https://medium.com/@maviyaakhtar8/bug-bounty-recon-for-beginners-a-simple-pipeline-from-subdomain-enumeration-to-manual-testing-36ac8a5d0e07?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@maviyaakhtar8
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15030 (id 15030)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Bug Bounty Recon for Beginners: A Simple Pipeline from Subdomain Enumeration to Manual Testing (Part I)

Reconnaissance is the process of identifying, collecting and analyzing information about the target’s internet-facing assets before moving to manual testing with Burpsuite. A company might have a primary customer-facing website, but there are multiple subdomains, staging environments, directory listings, hard coded secrets, forgotten APIs and assets — all still reachable over the internet. This is where reconnaissance (recon) comes into picture.

In this two-part series, we’ll take a step-by-step look at practical web recon methodology, covering tools, commands and workflow used at each stage. Part I will cover passive and active subdomain enumeration, DNS resolution of the enumerated subdomains, HTTP probing for status codes, page titles, and technology fingerprinting — ending with a clean list of live, confirmed hosts.

#### Before You Start: Scope and Ground Rules

Recon only works if you stay inside the rules. Before running any tool, read the bug bounty program’s scope page. Note which domains are in scope, which are out of scope, and whether the program allows automated scanning. Only test what you are authorized to test.

Next, create a folder for the target. Keeping every output in one place makes the workflow much easier to follow and repeat.

```
mkdir -p target.com/{passive,active,resolved,live}
cd target.com
```
Each folder will hold the output of one stage, so you always know where your results came from.

#### The Big Picture

RECON

│

┌─────────────┴─────────────┐

│ │

Passive Discovery Active Discovery

│ │

├─ Subfinder ├─ DNS brute force (FFUF)

├─ Amass ├─ DNS permutation

├─ Assetfinder │

├─ CT logs │

└─ Search engines │

│ │

──────────────────────────────

│

▼

Combine results

│

▼

sort -u

│

▼

DNS Resolution

(dnsx / massdns)

│

▼

HTTPX / Probe

│

┌─────────┼─────────┐

▼ ▼ ▼

Status Title Tech

Code Detect Detect

│ │ │

────────────────────────

│

▼

LIVE HOSTS

│

▼

Prioritize Targets

│

▼

Part 2

The idea is simple. Each stage produces a list, and that list becomes the input for the next stage. We start with one root domain and end with a clean list of live hosts.

#### Subdomain Enumeration

A company’s main domain is the tip of the iceberg. A mid-sized company typically has between 50 to 500 subdomains, each representing a potential entry point. The goal of this stage is simple: to identify and document as many relevant assets, mapping the target’s external attack surface before you touch a single endpoint manually. We split enumeration into two approaches — **passive** and **active.**

#### **Passive Discovery**

Passive discovery finds subdomains without sending traffic to the target. It relies on public data sources such as search engines, certificate records, and databases that have already collected this information.

I start here because it is fast, quiet, and usually finds most of what exists.

**Subfinder, Amass, and Assetfinder** pull subdomains from many public sources. Each tool uses different sources, so running all three gives better coverage than any single one.

subfinder -d target.com -silent -o passive/subfinder.txt

amass enum -passive -d target.com -o passive/amass.txt

assetfinder --subs-only target.com > passive/assetfinder.txt

**Certificate Transparency (CT) logs** record every SSL/TLS certificate issued for a domain. Companies often request certificates for internal or forgotten subdomains, and those names show up in the logs. You can query them through crt.sh:

curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.\[\].name\_value' | sed 's/\\\*\.//g' | sort -u > passive/crtsh.txt

**Search engines** are a quick extra check. A search like site:target.com -www can show subdomains the other tools missed.

#### **Active Discovery**

In active discovery we directly query the target domain — guessing names and asking “does this exist?”. Active discovery traffic can be observed by the target, so it’s a deliberate trade for more coverage with less stealth.

**DNS Brute Force (via FFUF):** This tries a long list of common subdomain names against the target. I use the top 5,000 list from SecLists, you are free to use the wordlist of your own choice:

ffuf -u https://FUZZ.target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -mc all -fc 404 -o active/ffuf.json

**Permutations with dnsgen.** This takes the subdomains you have already found and creates variations. For example, if you found api.target.com, it will try names like api-dev.target.com and api2.target.com. Companies tend to follow naming patterns, so this finds assets that follow the same patterns.

cat passive/\*.txt | sort -u | dnsgen - > active/permutations.txt

#### Combine and Remove Duplicates

At this point you have several files with many repeated entries. Merge them and keep only unique names:

cat passive/\*.txt active/permutations.txt | sort -u > all-subdomains.txt

It is a small step, but it turns scattered results into a single list.

#### DNS Resolution

Many of the names you found won’t exist anymore. Some were guessed by permutation, and others belong to old records. Probing all of them over HTTP would be slow and noisy, so check which ones actually resolve to an IP address first.

**dnsx** does this quickly:

dnsx -l all-subdomains.txt -silent -a -resp -o resolved/resolved.txt

You can use dig to check a single name by hand, but dnsx is better for working through a whole list.

#### HTTP Probing

A name that resolves is not necessarily a website. This step finds out which hosts are actually serving web content, and what they are serving.

**httpx** checks each host and reports its status code, page title, and the technologies it detects:

httpx -l resolved/resolved.txt -silent -status-code -title -tech-detect -follow-redirects -o live/live-hosts.txt

A line of output looks like this:

https://dev.target.com \[200\] \[Admin Login\] \[nginx,PHP\]

That one line already tells you a lot. This is a development host with a login page, running PHP, and it deserves a closer look.

The result of this step is your **live host list**, and it is the real output of Part 1

#### Prioritizing Your Targets

A good recon run can leave you with hundreds of live hosts. You cannot test them all at once. Instead, I ask one question about every host:

**“How likely is it that this one is forgotten, misconfigured, or less protected than the main site?”**

Hosts that fit that description are where bugs tend to be. Here are the signals I use to find them.

#### **Look at the name**

Names that suggest non-production or internal systems come first:

dev, staging, test, uat, qa, beta, old, admin, internal, api, portal, vpn

Teams usually put less security effort into these environments than into production. They also tend to have weaker passwords, debug features left on, and real data copied in.

#### Check the status code

- **200 with a login page:** an application with authentication, which is a good target for manual testing.
- **401 and 403:** something is there, but it is protected. Note these for directory enumeration in Part 2.
- **500:** a server error can leak stack traces, file paths, or software versions.
- **301/302 to a login or SSO page:** usually an internal application exposed to the internet.

#### Read the title and technology

Page titles and detected technologies often tell you what the host is. Look for:

- Admin panels and dashboards (Jenkins, Grafana, Kibana, phpMyAdmin)
- API documentation pages (Swagger, GraphQL playgrounds)
- Default server pages (Apache, nginx, or IIS welcome pages), which suggest a half-configured server
- Old or unusual software versions

#### Find hosts that look different

If the main site runs on one stack and a subdomain runs on something completely different, that host often belongs to an older project or was set up by a different team. These are often the least maintained.

#### Skip the noise

Not every live host deserves your time. I deprioritize:

- Many hosts with the same title and response size, which are usually one application behind a wildcard or load balancer
- Third-party services such as help centers, status pages, and marketing tools
- Anything outside the program’s scope

#### A quick example

Say httpx returns these three lines:

https://www.target.com \[200\] \[Target Store\] \[nginx\]

https://staging-api.target.com \[200\] \[Swagger UI\] \[nginx\]

https://old-portal.target.com \[403\] \[Forbidden\] \[Apache,PHP\]

The main site is probably well tested by other hunters. staging-api has a non-production name and an exposed API documentation page. old-portal has "old" in the name, runs PHP, and sits behind a 403. I would start with the second and third.

#### What I do with the list

I keep the priority list short, usually 10 to 20 hosts depending upon the application. I go through these first and come back to the rest if time allows. That short list is what we carry into Part 2.
