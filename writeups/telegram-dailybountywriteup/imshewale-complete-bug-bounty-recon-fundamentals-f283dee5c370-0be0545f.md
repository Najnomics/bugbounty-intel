# Complete Bug Bounty Recon Fundamentals.

- **Source URL:** https://medium.com/@imshewale/complete-bug-bounty-recon-fundamentals-f283dee5c370?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230517181107/https://medium.com/@imshewale/complete-bug-bounty-recon-fundamentals-f283dee5c370
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2479 (id 2479)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hello beautiful hackers, welcome back to my new blog, I hope so you all are good !!

So today, in this blog, we are going to discuss about complete bug bounty recon fundamentals, tips, tricks and all types of techniques.

Recon is the first and most important part of hacking, either it could be pentesting or bug bounty. 

If you are perfect in recon process, then you are vulnerability analysis process and exploitation process will be lot more easy.

Before start writing the blog, I have such a small request to all of you, I always right articles on cyber security, ethical hacking, penetration testing. So if you didn’t follow, then follow me first and clap on this article, because that’s give me a motivation to write something new !!

If you didn’t follow me on twitter, this is my twitter handle.

Thank you !!!

Let’s Start !!!

**1) Google Dorks :**Google dorks it’s nothing but, it’s google search filters, where you can search particular link, keyword, title or file types of exact particular website.

**☟ Let’s check some Google dorks as follows ☟**

**✦ site:google.com** (It will gives you, only “example.com” site result)

**✦ intext:“hello man”** (It will only showing you TEXT that, you put into intext)

**✦ inurl:“admin”** (It will only showing you keyword that is inside the URL)

**✦ intitle:“password”** (It will show you at the title as a main header)

**✦ filetype:pdf** (It will show you only, particular file type result of particular site)

**✦ link:www.google.com** (When you use the link keyword followed by the URL, it will show you all the site that link back to the URL specified.)

**✦ allintext:“Hello Man”** (If you use the allintext keyword, Google will restrict your search to those pages that have ALL of the search terms you specify in the text of the page.) 

**✦ allinurl:“admin”** (If you use the allinurl keyword, Google will restrict your search to those pages that have ALL of the search terms you specify in the URL of the page.)

**✦ allintitle:“password”** (If you use the allintitle keyword, Google will restrict your search to those pages that have ALL of the search terms you specify in the title of the page.)

**✦ info:www.google.com** (It will gives you information of given web page)

**✦ related:www.google.com** (It will gives list web pages that are “similar” to a specified web)

**✦ cache:www.google.com** (If you include other words in the query, Google will highlight those words within the cached document.)

**✦ define:“Hacker”** (The query will provide a definition of the words you enter after it, gathered from various online sources.)

**✦ before: 2010** (It will show you result of site before 2010) **✦ after: 2010** (It will show you result of site after 2010)

**✦ ext:php**(Used to find out particular extention of given site)

Here is some google dorks which helps you in bug bounty recon

**☟ I’m going to gives you, some additional dorks which will help you for OSINT. ☟**

**✦ phonebook: “India”** (Search phonebook releted query) **✦ maps: “America”** (Search particular location)

**✦ book: “bug bounty bootcamp”** (Search particular books)

**✦ movie:Avengers** (Search particular movies)

**✦ weather:London**(Search weather of any particular city)

**☟ Some symbols to use in google dorks.☟**

**⇾ \*** (Means wildcard character, that means DISPLAY EVERYTHING)

**⇾ “ ”** (Means quotation mark, that means DISPLAY EXACT KEYWORD, it only use for intext, inurl, intitle,defile dorks OR use for search any strings type of keyword)

**⇾ |** (Means PIPE Symbol, which is use for “either this or that” type of statement, let me explain with following dork example) 

**inurl: “admin” | inurl: “login”**As you can see above 2 inurl dorks, in this case, google will try to find out 1st keyword of left side of PIPE, if it got admin keyword the OK!! OTHERWISE it will try 2nd dork, means right side of PIPE and try to find login keyword

You can also use **“ — ”**symbol to **exclude** any result in google dorks, you can say this minus sign OR dash OR hyphen 

For Exmaple, **site:google.com intext: “programming” -inurl:HTML**In this example, you can see intext programming but you can’t see inurl

HTML as a result

These are all Google search filter keyword where you can find database what you want !!

**☟ Some google dorks resourses for bug bounty hunting. ☟**

**✦ Google Hacking Database (GHDB) - Exploit-DB**

✦ **Google Hacking - Free Google Dorks for Recon**

✦ **Google Dorks Bug Bounty By Mike Takahashi  ✦** 

[**Useful Google Dorks For WebSecurity And Bug Bounty 1**](https://github.com/lutfumertceylan/top25-parameter)

**✦** 

[**Useful Google Dorks For WebSecurity And Bug Bounty 2**](https://github.com/Proviesec/google-dorks)

**✦** 

[**Bug Bounty Helper**](https://dorks.faisalahmed.me/)

**✦** 

[**Bug Bounty Dorks**](https://github.com/shifa123/bugbountyDorks/blob/master/bbdorks)

**(**Hunt for programs varying from Private VDP Programs.

**)**

**☟ This is complete google dorks cheat sheet. ☟**

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**2) SSL Enumeration :**SSL enumeration, is the enumeration where you are gatharing the information about SSL certificate of that perticular web application.

There are lots of tricks and technique to gather information about it.

Let’s check one by one as follow !!

**✯ SSL Enumeration Using Nmap ✯**☛

[Script](https://nmap.org/nsedoc/scripts/ssl-cert.html)

```
ssl-cert
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-cert-intaddr.html)

```
ssl-cert-intaddr
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-date.html)

```
ssl-date
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-dh-params.html)

```
ssl-dh-params
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-enum-ciphers.html)

```
ssl-enum-ciphers
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-heartbleed.html)

```
ssl-heartbleed
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-known-key.html)

```
ssl-known-key
```
☛ [Script](https://nmap.org/nsedoc/scripts/ssl-poodle.html)

`ssl-poodle`
**✯ SSL Scanning Tools ✯**☛

[Sslscan](https://www.kali.org/tools/sslscan/)

☛

[S3scanner](https://www.kali.org/tools/s3scanner/)

☛

[Sslyze](https://www.kali.org/tools/sslyze/)

☛

[TLSSLed](https://www.kali.org/tools/tlssled/)

☛

[Sslh](https://www.kali.org/tools/sslh/)

**✯ Online SSl Scanner ✯**☛

[ssllabs](https://www.ssllabs.com/ssltest/)

☛

[SSL Tools](https://ssltools.com/)

☛

[SSL/TLS Scanner](https://pentest-tools.com/network-vulnerability-scanning/ssl-tls-scanner)

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**3) CMS Enumeration :**A

**C**ontent

**M**anagement

**S**ystem (CMS) is an application that is used to manage content, allowing multiple contributors to create, edit and publish.

Using following tools you can gather information about CMS

☛

[cmseek](https://www.kali.org/tools/cmseek/)

☛

[joomscan](https://www.kali.org/tools/joomscan/)

☛

[wpscan](https://www.kali.org/tools/wpscan/)

**✯ Online CMS Scanning Tools ✯**☛

[What CMS](https://whatcms.org/)

☛

[CMS Detector](https://cmsdetect.com/)

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**4) DNS Enumeration :**DNS enumeration is the process of locating all the DNS servers and their corresponding records for an organization. A company may have both internal and external DNS servers that can yield information such as usernames, computer names, and IP addresses of potential target systems

**✯ DNS Enumeration Using Nmap ✯**☛

[Script](https://nmap.org/nsedoc/scripts/dns-blacklist.html)

```
dns-blacklist
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-brute.html)

```
dns-brute
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-nsec-enum.html)

```
dns-nsec-enum
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-srv-enum.html)

```
dns-srv-enum
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-zone-transfer.html)

```
dns-zone-transfer
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-nsid.html)

```
dns-nsid
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-fuzz.html)

```
dns-fuzz
```
☛ [Script](https://nmap.org/nsedoc/scripts/dns-check-zone.html)

`dns-check-zone`
**✯ DNS Scanning Tools ✯**☛

[dig](https://www.kali.org/tools/bind9/#dig)

☛

[nslookup](https://www.kali.org/tools/bind9/#nslookup)

☛

[BIND9](https://www.kali.org/tools/bind9/)

☛

[Dnsrecon](https://www.kali.org/tools/dnsrecon/)

☛

[Dnsenum](https://www.kali.org/tools/dnsenum/)

☛

[Dnstwist](https://www.kali.org/tools/dnstwist/)

☛

[Dnsx](https://www.kali.org/tools/dnsx/)

☛ host

☛ whois

**✯ Online DNS Scanner ✯**☛

[dnsdumpster](https://dnsdumpster.com/)

☛

[Netcraft](https://searchdns.netcraft.com/)

☛

[ICANN Lookup](https://lookup.icann.org/en)

☛

[Domain Tools](https://whois.domaintools.com/)

☛

[Robtex](https://www.robtex.com/dns-lookup/)

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**5) Technology Enumeration :**Technology enumeration is the process where you can find about technology, webserver, operating system, web hosting, CMS, CDN, Programming language, behind the websites

**✯ There are some tools to find out the web technology enumeration ✯**☛

[Wappalyzer](https://www.wappalyzer.com/)

☛

[BuiltWith](https://builtwith.com/)

☛

[WhatWeb](https://www.kali.org/tools/whatweb/)

☛

[Netcraft](https://searchdns.netcraft.com/)

☛

[Retire.js](https://retirejs.github.io/retire.js/)

☛

[httpx-toolkit](https://www.kali.org/tools/httpx-toolkit/)

☛

[Nuclei](https://www.kali.org/tools/nuclei/)(One of the most powerfull and ultimate tool for multipurpose web activity)

Wappalyzer, BuiltWith are the useful extention for hackers.

I already written the blog on hackers extention, if you don’t read that blog then this is the link. **☟**

**➾** *Top 15 Browser Extensions For Hackers, Which Every Pentester Should Know !!*

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**6) WAF Enumeration :**WAF stands for

**W**eb

**A**pplication

**F**irewall

I’ts the process of enumeration, where you can detect the firewall which is running behind the website.

**✯ There are some tools and some nmap scripts to enumerate web application firewall. ✯**☛

[Wafw00f](https://www.kali.org/tools/wafw00f/)

☛

[Script](https://nmap.org/nsedoc/scripts/http-waf-detect.html)

```
http-waf-detect
```
☛ [Script](https://nmap.org/nsedoc/scripts/http-waf-fingerprint.html)

```
http-waf-fingerprint
```
☛ [Script](https://nmap.org/nsedoc/scripts/firewall-bypass.html)

`firewall-bypass`
**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**7) Port Discovery :** A port discovery or port scanning is a common technique, where hackers use to discover open doors or weak points in a network. A port scan attack helps cyber criminals find open ports and figure out whether they are receiving or sending data. It can also reveal whether active security devices like firewalls are being used by an organization.

When hackers send a message to a port, the response they receive determines whether the port is being used and if there are any potential weaknesses that could be exploited.

**✯ There are some tools to use for port discovery. ✯**☛

[Nmap](https://www.kali.org/tools/nmap/)

☛

[Masscan](https://www.kali.org/tools/masscan/)

☛

[RustScan](https://github.com/RustScan/RustScan)

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**8) Online Hacker Search Engine :**Online hacker search engine is a platform, where you can search all various types of servers connected to the internet using a variety of filters. Some have also described it as a search engine of service banners, which are metadata that the server sends back to the client.

**✯ There are some search engines, to get information passively for bug bounty ✯**☛

[Shodan](https://www.shodan.io/)(

[Python library for terminal](https://pypi.org/project/shodan/))

☛

[Censys](https://search.censys.io/)(

[Python library for terminal](https://pypi.org/project/censys/))

☛

[Hunter](https://hunter.io/)

☛

[Zoomeye](https://www.zoomeye.org/)

☛

[GrayNoice](https://www.greynoise.io/)

**☟ Category wise hacker search engine list ☟**

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**9) Web Crawling :**What is web crawling? Web crawling is the process of indexing data on web pages by using a program or automated script.

These automated scripts or programs are known by multiple names, including web crawler, spider, spider bot, and often shortened to crawler.

Basically web crawler find out the hidden endpoints of website.

**✯ There are some tools for web crawling and parameter endpoint searching ✯**☛

[Arjun](https://www.kali.org/tools/arjun/)

☛

[LinkFinder](https://github.com/GerbenJavado/LinkFinder)

☛

[SecretFinder](https://github.com/m4ll0k/SecretFinder)

☛

[Gospider](https://www.kali.org/tools/gospider/)

☛

[Paramspider](https://github.com/devanshbatham/ParamSpider)

☛

[Hakrawler](https://www.kali.org/tools/hakrawler/)

☛

[Meg](https://github.com/tomnomnom/meg)

☛

[Crawley](https://github.com/s0rg/crawley)

☛

[X8](https://github.com/Sh1Yo/x8)

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**10) GitHub Reconnaissance :**Github recon is the process, where you can gather the information from github which is intentionally or unintentionally exposed by web developer.

In github recon, you can find sensetive data such as API key, private PGP key, usernames, passwords, email address, logs etc.

**✯ There are some following tools useful for git recon ✯**☛

[Trufflehog](https://www.kali.org/tools/trufflehog/)

☛

[GitHub-Dorks](https://github.com/techgaun/github-dorks)

☛

[GitGot](https://github.com/BishopFox/GitGot)

☛

[Git-Monitor](https://github.com/Kriechi/git-monitor)

☛

[Gitrob](https://github.com/michenriksen/gitrob)

☛

[Git-hound](https://github.com/tillson/git-hound)

☛

[Gittyleaks](https://pypi.org/project/gittyleaks/)

☛

[Git-secrets](https://github.com/awslabs/git-secrets)

☛

[Watchtower](https://github.com/containrrr/watchtower)

**☟ GitHub recon dork list ☟**

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**11) Fuzzing & Content Discovery :** According to OWASP definition,

**Fuzzing**is the art of automatic bug finding, and it’s role is to find software implementation faults, and identify them if possible.

In content discovery, content can be different types such as images, files, videos, and so on. There are 3 main ways to discover content on web pages which are: Manually, Automated, OSINT (Open-Source Intelligence) methods.

**✯ There are following tools useful for fuzzing and content discovery ✯**☛

[Dirb](https://www.kali.org/tools/dirb/)

☛

[Dirbuster](https://www.kali.org/tools/dirbuster/)

☛

[Gobuster](https://www.kali.org/tools/gobuster/)

☛

[Dirsearch](https://www.kali.org/tools/dirsearch/)

☛

[Wfuzz](https://www.kali.org/tools/wfuzz/)

☛

[FFUF](https://www.kali.org/tools/ffuf/)

☛

[Feroxbuster](https://www.kali.org/tools/feroxbuster/)

**✯ Some payload resourses ✯**☛

[SecLists](https://github.com/danielmiessler/SecLists)

☛

[Wordlists](https://www.kali.org/tools/wordlists/)

☛

[PayloadsAllTheThings](https://www.kali.org/tools/payloadsallthethings/)

☛

[Fuzzdb](https://github.com/fuzzdb-project/fuzzdb)

☛

[PayloadBox](https://github.com/payloadbox)

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**12) Subdomain Enumeration :**Subdomain enumeration is the process of finding sub-domains for one or more domains. It helps to broader the attack surface, find hidden applications, and forgotten subdomains.

**✯ There are two types of subdomain enumeration techniques ✯ ✪ Active subdomain enumeration**

**✪ Passive subdomain enumeration**

Let’s check one by one

**✪ Active subdomain enumeration :**There are some types of active subdomain enumeration as follows

**➾**Brute Force Enumeration (ffuf, wfuzz, dirbuster)

**➾**Zone Transfer (nslookup, dig, dnsrecon tool)

**➾**DNS Records (A, AAAA, MX, TXT, CNAME, NS Records using dnsrecon tool)

**✪ Passive subdomain enumeration :**There are some types of passive subdomain enumeration as follows

**➾**Tools

**➾** Certificate Transparency \[

[crt.sh](https://crt.sh/)\]

**OR**\[

[Github-Repo](https://github.com/az7rb/crt.sh)\]

**OR**\[

[NSE Script](https://nmap.org/nsedoc/scripts/hostmap-crtsh.html)\]

**➾**Google Dorking (we discussed about it !!)

**✯ There are some tools to get subdomain passively ✯**☛

[Knockpy](https://github.com/guelfoweb/knock)

☛

[Sublist3r](https://www.kali.org/tools/sublist3r/)

☛

[Turbolist3r](https://github.com/fleetcaptain/Turbolist3r)

☛

[Subfinder](https://www.kali.org/tools/subfinder/)

☛

[Assetfinder](https://www.kali.org/tools/assetfinder/)

☛

[Amass](https://www.kali.org/tools/amass/)

☛

[Findomain](https://github.com/Findomain/Findomain)

☛

[Subbrute](https://github.com/TheRook/subbrute)

☛

[Chaos](https://github.com/projectdiscovery/chaos-client)

These are some tools to get sobdomain

Here we are finishing the **Bug Bounty Recon Fundamentals !!** Let’s Discuss About Some Bonus Tips

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

**✯ BONUS TIPS ✯**☛ Bug hunting getting lot more easy, it depends upon your recon, if you do deep recon, then there are lots of chances increases to got bug.

☛ Most of the times we need, a tools with multiple functionality such as Checker tools, Text tools, Converter tools, Generator tools, Developer tools and so many things but don’t worry, I got solution *ViewDNS* is online web site including over 350+ quick & easy to use web tools. 

You must check it out, I promise you will never disappoint.

☛ Store every historical data, that you find from different sources including your recon data, all subdomains, your exploits, payloads and everything that you gather.

☛ Make cheat sheet of payload OR make it always ready to your PC

above I just give payload resources. Check it out !!

☛ Make checklist of url and vulnerabilities. If you want to perform it better then use note keeping sofware as follows

**➾** [Evernote](https://evernote.com/)

**➾** [Notion](https://www.notion.so/) 

**➾** [Cherrytree](https://www.kali.org/tools/cherrytree/)

**➾ This** checklist you should never miss !!!

☛ Write a proper bug bounty report after finding a bug.

If you don’t know, how to write a bug bounty report, then this is the link 

go and check it out **☟**

*➾ How To Write Bug Bounty Report*

☛ The “[Chaos](https://chaos.projectdiscovery.io/#/)” is most beautiful project discovery platform.

If you boared with hackerone and bugcrowd then try it.

[GitHub-Repo-Of-Chaos](https://github.com/projectdiscovery/chaos-client) (as I already mention above this tool is also useful for finding subdomain.)

☛ Use all “[tomnomnom-github-tools](https://github.com/tomnomnom?tab=repositories)” for bug bounty, i’ts such a useful tools

☛ “[reNgine](https://github.com/yogeshojha/rengine)” is an automated reconnaissance framework for web applications with a focus on highly configurable streamlined recon process via engines.

Use reNgine tool, if you are master in manual recon

☛ “[Nuclei](https://www.kali.org/tools/nuclei/)” is a most populer YAML templete based, web vulnerability scanner which you must use, while recon or exploiting.

This is the guide to use nuclei tool

*➾ The Ultimate Guide to Finding Bugs With Nuclei*

☛ “[Ciphey](https://pypi.org/project/ciphey/)” tool, which is fully automated decryption/decoding/cracking tool using natural language processing & artificial intelligence, along with some common sense.

**⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚⮘⮚**

I hope you guys enjoy the blog.

If you like it, then don’t forget to follow, subscribe and claps.

I’ll see you with next article.
