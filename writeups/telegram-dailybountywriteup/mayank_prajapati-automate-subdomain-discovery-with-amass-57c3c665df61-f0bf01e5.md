# Automate Subdomain Discovery with Amass

- **Source URL:** https://medium.com/@mayank_prajapati/automate-subdomain-discovery-with-amass-57c3c665df61?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905083114/https://medium.com/@mayank_prajapati/automate-subdomain-discovery-with-amass-57c3c665df61
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10420 (id 10420)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Automate Subdomain Discovery with Amass

Hi Hackers,

I am back with another writeup on subdomain collection tool called amass. I hope you have gone through my previous blog post **The Art of Subdomain Enumeration.** Below is the link to cover the same if you have not already.

Lets have a quick glimpse on what topics we would be covering today.

## **Topics that we will cover📗**

1. Why Amass?
2. Intel vs Enum
3. Intel Mode Use Cases
4. Configuring Data Sources for Enum mode
5. Enum mode Use Cases

## 1. Why amass?🤔

amass is an open-source tool developed by the OWASP Project that is specifically designed for extensive network mapping and attack surface discovery/mapping. It is considered as more advanced tool as compared to other tools such as subfinder, sublist3r etc. as it supports integration with many data sources such as Virus Total, security trails etc.

## 2. Intel vs Enum Mode👨💻

amass supports two modes namely intel and enum that can be used for gathering or collecting relevant data specific to your target such as ASN, CIDR block, root domains, subdomains etc.

### Intel Mode

This mode is used for information gathering about a target/company before actual subdomain discovery starts. It mostly relies on passive information gathering techniques. Intel mode can be utilized but not limited to following use cases:

- Discovering root domains that are owned by target organization
- Finding (ASNs) and netblocks related to an organization.
- Finding domains associated with ASN or CIDR block

The data that we collect using intel mode can be fed to enum mode to gather subdomains and expand testing scope further.

`amss intel --help`
### Enum mode

This is the primary enumeration mode available with amass which is used to discover subdomains of a given domain. With the help of this mode we can perform:

- Active, Passive or brute-force subdomain discovery.
- Resolve domains to IP addresses
- Uncover DNS records (A, AAAA, CNAME, etc.).
- DNS Zone transfer etc.

`amass enum --help`
## 3. Intel Mode Use Cases🔨

### (i). Enumerating ASN Number and IP ranges

ASN is a unique number assigned to an Autonomous System (AS) which could be a large network or group of networks under a single administrative domain (like Google, Amazon, Microsoft). We need to know the exact organization name before proceeding with ASN number and IP block enumeration. To do so we can utilize below website.

Now, the next step is to supply this organization name (present in Description column in above figure) in amass intel mode.

`amass intel -org "Google LLC"` ### (ii). Enumerating root domains with ASN

Amass can also query various sources such as **WHOIS**, **RIR databases**, **passive DNS**, etc., to find out domains that are hosted under an ASN or CIDR block.

`amass intel -asn 36384`
## 4. Configuring Data Sources for enum mode📱

### Listing Current Data Sources

amass is highly configurable tool. We can configure the API key of different data sources to achieve its best efficiency. Let’s check what are the data sources available in default settings.

`amass enum -list`
### Configuring API Keys

We will require two files namely config.yaml and datasources.yaml that are present on below Github repository.

Lets download config.yaml, in my case I have placed this file under configs folder that I have created manually in home directory. It is required to comment or remove the lines which are not required. We will keep only data sources under options uncommented in the file. It would look like below.

Now create datasources.yaml file in the same configs directory and configure your data sources accordingly with the API keys. To achieve maximum efficiency of amass, configure as many data sources you can. You can refer to the amass offcial github repo as shown earlier and copy the data sources as per your need. We have configured Virus total API key for demonstration purpose.

While listing data sources earlier, Virus Total didn’t come with \* in output that means it was not configured. Lets try to list data sources with the current configuration.

`amass enum -list -config ~/configs/config.yaml`
## 5. Enum Mode Use Cases🔨

### (i). Gathering Subdomains without Data Sources Configuration

`amass enum -d google.com -v -o subdomains1.txt`
It will take some time, and finally the output would be stored in subdomains1.txt file. As this file will have other redundant details such as IP, whois records, ASN Numbers etc, we need to extract subdomains by filtering the result with the help of awk and sed.

`cat subdomains1.txt | sed $'s/\x1b\\[[0-9;]*m//g' | grep -Eo "([A-Za-z0-9-]+\.)+google\.com" | sort -u`
### (ii). Gathering Subdomains with Data Sources Configuration

As we have already have configured Virus Total as data source with appropriate API key, lets try once again to enumerate subdomains with this configuration. It would give us better result.

`amass enum -d google.com -config ~/configs/config.yaml -v -o vt_subdomains.txt`
We can see that amass will also query virus total database to discover subdomains. This would create a huge impact on the result and we will see the increased number of subdomains in the output. As, we have saved the output to vt\_subdomains.txt file. Lets extract only unique subdomains.

`cat vt_subdomains.txt | sed $'s/\x1b\\[[0-9;]*m//g' | grep -Eo "([A-Za-z0-9-]+\.)+google\.com" | sort -u`
### (iii). Subdomains Enumeration using Bruteforce

Brute-forcing subdomains is though slower and more resource consuming activity than the methods discussed earlier in this blog but it has its own advantages. Sometimes subdomains are not even listed in public sources such as Certificate Transparency logs etc. Brute-forcing can reveal those subdomains which can be private/internal or less-used subdomains.

We will require a wordlist to perform bruteforce, in our case we will be using seclists wordlist from the below URL. You can use your own custom or any wordlist.

`amass enum -d google.com -brute -w ~/wordlists/subdomains-top1million-110000.txt -v`
We have to wait for some time until amass starts bruteforcing subdomains. It does start it after passively collecting subdomains.

Hope you have learnt something new through this blog🙂🙂

**LinkedIn:** [https://www.linkedin.com/in/mayank-kumar-prajapati/](https://www.linkedin.com/in/mayank-kumar-prajapati/)
