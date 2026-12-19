# Recon Like a Hunter

- **Source URL:** https://medium.com/@GERRR4Y/recon-like-a-hunter-practical-tips-from-real-findings-part-1-d425d74c7c62?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260228141934/https://medium.com/@GERRR4Y/recon-like-a-hunter-practical-tips-from-real-findings-part-1-d425d74c7c62
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11515 (id 11515)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Recon Like a Hunter: Practical Tips from Real Findings Part 1

بسم الله و الصلاة و السلام على رسول الله الحمد لله الذي علم بالقلم علم الإنسان ما لم يعلم و الصلاة و السلام على خير معلم الناس الخير محمد

🔻دعواتنا دائمًا لأهلنا في غزة، اللهم كن لهم عونًا ونصيرًا، وافرغ عليهم صبرًا وعزيمة.

## Introduction:

*Recon is honestly my favorite part of the whole hunting process. it’s always the start of every new finding for me. That’s why I always kick off my hunts with recon.*

### This is how I do recon step by step, ***let’s get started!***

*1- Code review for exposed secrets:*

common keywords I search for in source code:

- **Generic secrets / keys:** `apikey, api_key, api-key, token:", key", secret, private, api-token, auth-token, client_secret, jwt`
- **Credentials & identity:** `username, password, email, admin`
- **Cloud / platform markers:** `aws_access_key, databaseURL, firebase`
- **Provider/prefix hints:** `AIZa` (Tron/other token prefixes), `sk_live_` (Stripe live keys), `ghp_` (GitHub PAT prefix)

*2-JavaScript file analysis:*

I use **Katana** and **GAU** to collect JavaScript files, then I analyze them manually. During analysis I search for the same keywords I use in the source-code checklist (like `apiKey`, `token`, `secret`, `firebase`, etc.) to find any exposed credentials or config.

I’ll add a **GitHub repository** that covers this part in detail:

*3-virus total(subdomain & IP discovery):*

i use this method to get the subdomains and IP addresses of the target but this tip has a lot of other benefits you could see this video >> godfather orwa explain virus total in details.

*4-Alive subdomains → dirsearch for open directories:*

First i use httpx to know alive subdomains after collect all subdomains of the target :

`cat all-subdomains.txt | httpx -silent -status-code -title -server -threads 50 -o alive.txt`
After that i use ***dirsearch for*** directory brute-force:

 `python dirsearch.py -u https://target.com/ -o file.txt`
This step lets me find open directories without authentication ex:`/admin`, `/.git`, `/config`.

*5-Shodan: find exposed services and misconfigured infrastructure:*

I use **Shodan** to discover internet-facing services tied to the target (open ports, exposed databases, misconfigured services, and device banners). It helps me shift from app-layer recon to infra-layer findings that often lead to high-impact reports.

*These are some dorks that i use to search on Shodan:*

```
1-hostname:"example.com" http.title:"index of /"
2-hostname:"example.com" http.html:"password"
3-hostname:"example.com" http.html:"admin"
4-hostname:"example.com" http.html:"login"
5-hostname:"example.com" http.html:"user"
6-hostname:"example.com" http.html:"email"
7-hostname:"example.com" http.html:"ssn"
8-hostname:"example.com" http.html:"address"
9-hostname:"example.com" http.html:"phone"
10-hostname:"example.com" http.html:"invoice"
11-org<name> http.title:"cAdvisor"
```
*6- Bots and websites for leaked credentials:*

This method is usually only accepted in VDP programs because companies consider it an end-user problem, so BBP not accept it unless the leaked data includes employee information.

https://members.leakradar.io/

Please share your feedback with me!

Twitter: [X \ آية أيمن 🇵🇸 (@GERR4Y)](https://x.com/GERR4Y)
