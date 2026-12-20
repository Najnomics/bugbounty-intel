# Recon

- **Source URL:** https://medium.com/@mh5410457/recon-mohassan-f142ff07001d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250819093312/https://medium.com/@mh5410457/recon-mohassan-f142ff07001d
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10558 (id 10558)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Recon

4 min readJust now

- Recon is the first step in Penetration testing or Bug Hunting, it stands for reconnaissance, it is done to gather information about a target system, network, or organization, and it is used in Ethical hacking, penetration testing, or malicious hacking.

# There are two types of Recon:

1- Active : by Interacting with the target (e.g., port scanning, ping sweeps).

2- Passive : by Gathering info without direct interaction (e.g., WHOIS, social media).

# Why Recon is an Important step in Pentesting?

- suppose you have a website examle.com, that you want to pentest over it, and all you know about it is its domain → example.com
- the number of vulnerabilities you will find in this site will be very limited and you may not find any vulnerabilities.
- but when you follow a good Recon methodology you my find thousands of subdomains and assets of the original domain which will make the scope very wide giving you the opportunity to find dozens of vulnerabilities.

# **Recon Methodology:**

1- Small targets:

- for small websites you can use online websites that gathers information about the target like subdomains,CNAME,etc like:

1. [https://securitytrails.com/](https://securitytrails.com/) → this site is very useful and provides you with a great number of subdomains , records,CNAME,etc, you can also use their API but it is paid.
2. [https://subdomainfinder.c99.nl/](https://subdomainfinder.c99.nl/) → this also provides you with subdomains that you can easily copy and put them in a file, you can also use their API but it is also paid.
3. [https://shrewdeye.app/](https://shrewdeye.app/) → this site is very useful and powerful it provides you with a file that you can download locally and it is very arranged.

- Following these websites you will collect as much information as you need to start working over the target.

2- Large targets:

- in large websites you can use the past methodology of the small websites and enhance your methodology with tools and automation as follow:
- [assetfinder](https://github.com/tomnomnom/assetfinder) → tool that you can download from GitHub , this tool works passively to collect the subdomains

- [Subfinder](https://github.com/projectdiscovery/subfinder) → tool that you can download from GitHub, this tool also works passively to collect the subdomains but, you can provide it with apis to make it more stronger
- use → $HOME/.config/subfinder/provider-config.yaml and add the apis for subfinder

- [amass](https://github.com/owasp-amass/amass) → tool that you can download from GitHub, this tool also works passively to collect the subdomains but, you can provide it with apis to make it more stronger,
- use → $HOME/.config/amass/provider-config.yaml and add the apis for amass
- you can use amass to get the ASN of a company like:amass intel -org “CompanyName”
- after getting the ASN use → amass intel -active -asn (the company ASN , without the Brackets)
- then you will get a domains related to the company
- you can use amass also if you have the CIDR of the company to get related domains like → amass intel -active -cidr (the CIDR, without Brackets)

- there are some tools that you can provide a word-list like:
- [dnscan](https://github.com/rbsec/dnscan) → python3 \~/dnscan/dnscan.py -d [example.com](http://example.com/) -w The\_word\_List\_Path.txt -t 1000

- after you have collected all possible subdomains and but them in a single file , you will get a lot of duplicates so to get off these duplicates use a tool called anew to remove duplicates:
- suppose you have put the subdomains in a file called duplicatedsubs.txt, then
- use → cat duplicatedsubs.txt | anew >> subs.txt
- now you have all subdomains without any duplication

- now after you\`ve collected all possible subdomains this does not mean that all of the subdomains are working , to know the working subdomains we use a tool called httpx
- use → subs.txt | httpx -o sites.txt , this let you collect all sites from the subdomains you\`ve collected
- use → sites.txt | httpx -mc 200 -o workingSites.txt , this let you collect the working sites only.

- after you\`ve collected the working sites, you can collect urls that are related to those sites
- put the urls in a file called urls.txt for example
- [Katana](https://github.com/projectdiscovery/katana) → katana -list urls.txt -v -jc -o katanaurls
- [waybackurls](https://github.com/tomnomnom/waybackurls) → cat urls.txt | waybackurls
- [gospider](https://github.com/jaeles-project/gospider) →gospider -S workingSites.txt | sed -n ‘s/.*\(https:\/\/\[^ \]*\)\]*.*/\1/p’ >> gospider.txt
- now you can put all urls you\`ve collected in one file and remove duplicates using anew also.

- now we need to make

1- Directory Enumeration:

- directory Enumeration use → [dirb](https://github.com/v0re/dirb), you can download from github
- use → dirb [https://example.com](https://example.com)

2- File Enumeration:

- for file Enumeration use → [ffuf](https://github.com/ffuf/ffuf),[dirsearch](https://github.com/maurosoria/dirsearch), you can download both of them from github
- dirsearch -u [https://example.com](https://example.com)
- ffuf -u [https://example.com/FUZZ](https://example.com/FUZZ) -w wordlistPatt ,,, the tool will fuzz in the place of the word /FUZZ
- you can use a wordlist like Seclist, it is a powerful one.
