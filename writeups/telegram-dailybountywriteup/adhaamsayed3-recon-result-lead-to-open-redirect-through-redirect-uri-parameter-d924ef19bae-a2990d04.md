# Recon Result Lead To Open Redirect Through redirect_uri Parameter.

- **Source URL:** https://medium.com/@adhaamsayed3/recon-result-lead-to-open-redirect-through-redirect-uri-parameter-d924ef19baee?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142724/https://medium.com/@adhaamsayed3/recon-result-lead-to-open-redirect-through-redirect-uri-parameter-d924ef19baee
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2030 (id 2030)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Recon Result Lead To Open Redirect Through redirect\_uri Parameter.

Hi guys! In this article I will talk about How I was able to find Open redirect at public program at Hackerone, I’m a bug hunter at [**hackerone**](https://hackerone.com/doosec101) and I think it’s cool to share what I have found on a big company let’s call it REDACTED.com for now.

I will write this write-up in 2 stages

Recon Stage

Exploit Stage


### **Recon process…**

1. I have collected subdomains with my recon tool that concatenate a lot of tools in one but most used tools are sublister, amass, You can google them
2. After collect subdomains i used [https://github.com/tomnomnom/waybackurls](https://github.com/tomnomnom/waybackurls) tool to fetch known URLs from the Wayback Machine at the collected subdomains.
3. I used grep command at the result of step 2, To grep “=” at all urls that has equal sign, Then saved the result at equal.txt

### Exploit process….

1. Used [https://github.com/tomnomnom/qsreplace](https://github.com/tomnomnom/qsreplace) at equal.txt to replace all value with my Burp Collaborator, And saved the result at final.txt, You can also use [https://github.com/projectdiscovery/interactsh](https://github.com/projectdiscovery/interactsh) instead of Burp-Collaborator
2. Now it’s time to exploit you can just type cat final.txt | httpx -status-code -title , And watch out your Callback to your burp-collab

3\. I saw at burp some callbacks and after some filtering I came across this url [https://RE.RE.RE.REDACTED.REDACTED.com/RE/oauth2/authorize?agent\_provider=http%3A%2F%2Fexample.com&agent\_realm=http%3A%2F%2Fexample.com&client\_id=http%3A%2F%2Fexample.com&nonce=http%3A%2F%2Fexample.com&redirect\_uri=http%3A%2F%2Fexample.com&response\_mode=http%3A%2F%2Fexample.com&response\_type=http%3A%2F%2Fexample.com&scope=http%3A%2F%2Fexample.com&state=http%3A%2F%2Fexample.com](https://re.re.re.redacted.redacted.com/RE/oauth2/authorize?agent_provider=http%3A%2F%2Fexample.com&agent_realm=http%3A%2F%2Fexample.com&client_id=http%3A%2F%2Fexample.com&nonce=http%3A%2F%2Fexample.com&redirect_uri=http%3A%2F%2Fexample.com&response_mode=http%3A%2F%2Fexample.com&response_type=http%3A%2F%2Fexample.com&scope=http%3A%2F%2Fexample.com&state=http%3A%2F%2Fexample.com) which has redirect\_uri vulnerable to Open Redirect.

### **IMPACT:-**

a successful attack will result in leaking the user’s OAuth code to an attacker-controlled domain name giving them unauthorized access to properties and data of the user’s account.

*Mar 1th 2023 >>> Reported*

*Mar 2th 2023 >>> Triaged*


Hope you learned something new, And here’s my profile at hackerone:- [https://hackerone.com/doosec101](https://hackerone.com/doosec101)
