# Practical Bug Bounty — TCM Academy | Module 5

- **Source URL:** https://medium.com/@awabhassan/practical-bug-bounty-tcm-academy-module-5-508b7fad93f1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240716195305/https://medium.com/@awabhassan/practical-bug-bounty-tcm-academy-module-5-508b7fad93f1
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6664 (id 6664)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Practical Bug Bounty — TCM Academy | Module 5

# Module 5 — Reconnaissance and Information Gathering

Very important sections because reconnaissance is the key. Specially in public programs where everybody can access them which means there are a lot of people keeping theirs eyes on them. We have to dive-deeper to find assets that are not like available on surface. Because everybody’s is testing that already. *“If your reconnaissance and information gathering game is better, you can excel in pentesting and bug bounty”*. Remember it’s the methodology, not the tool.

**1- Fingerprinting Web Technologies**


Just to get how-know of what technologies, stacks, libraries they are using.

Steps:

- Findout what websites are built with → [builtwith.com](http://builtwith.com)
- Use wapplyzer extension → [wappalyzer.com](http://wappalyzer.com)
- Use curl
- Use [securityheaders.com](http://securityheaders.com)

Cmds:

- curl -I [target.com](http://target.com)
- curl -I -L [target.com](http://target.com)
- nmap -p443 -A [target.com](http://target.com)
- nmap -p443 — script=http-server-header [target.com](http://target.com)
- nmap -p80,443 — script=http-server-header [target.com](http://target.com)

**2- Directory Enumeration and Brute Forcing**


Focus on methodology, not on tools.

Steps:

- Directory fuzzing using ffuf, setup switches, recursives, recursives-depths, filters etc.
- Directory fuzzing using Dirb. It goes in recursively by-default.
- Directory fuzzing using dirbuster. It’s old but you can use it.

Cmds:

- ffuf -w /usr/share/wordlists/dirbuster/select\_medium:FUZZ -u [http://target.com/FUZZ](http://target.com/FUZZ)
- dirb [http://target.com](http://target.com)
- dirbuster&

*3- Subdomain Enumeration*

Enumerate subdomains.

Steps:

- Try google dorking
- Try [crt.sh](http://crt.sh)
- Try subfinder
- Try assetfinder
- Try amass
- Try httprobe
- Try gowitness

Cmds:

- site:target.com
- site:target.com -www
- site:target.com -www -store
- site:target.com filetype:pdf
- site:target.com filetype:pdf password
- %.target.com → [crt.sh](http://crt.sh)
- subfinder -d [target.com](http://target.com)
- subfinder -d [target.com](http://target.com) -o targets
- assetfinder [target.com](http://target.com) | grep [target.com](http://target.com) | sort -u > targets.txt
- amass enum -d [target.com](http://target.com) > targets.txt
- cat targets.txt | grep [target.com](http://target.com) | sort -u | httprobe -prefer-https | grep https > targets\_alive.txt
- gowitness file -f [targets.com](http://targets.com) -P newfolder — no-http

**4- The Burpsuite**


Its a web proxy tool, basically we can manage our traffic. Go to a web applicaiton and check what’s going on and how’s going on. This is called business logic.

- Repeater: to send and modify requests.
- Intruder: for bruteforcing.
- and much more.
