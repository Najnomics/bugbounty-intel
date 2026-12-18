# Bug Bounty and Burp Suite for beginners

- **Source URL:** https://medium.com/@nguhuynh.148/bug-bounty-and-burp-suite-for-beginners-be89f34df084?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230627150630/https://medium.com/@nguhuynh.148/bug-bounty-and-burp-suite-for-beginners-be89f34df084
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2941 (id 2941)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
If you don’t know anything about bug bounty, don’t worry we will teach you.

# *1. Bug Bounty*

Bug bounty programs are mechanisms where companies pay hackers for

revealing the details of vulnerabilities that they discover, providing the

companies an opportunity to correct the issues.

There have four ways to hunt: **Manual, Recon, 50/50,** and **Zero-day.**

**Manual**: we need to understand the application more than the one who creates this =), and find out what we can mess up here. This way is quite difficult but you will learn a lot, you can find bugs not in the normal way, like [XSS by creating your own plugin](https://discuss.elastic.co/t/kibana-7-17-3-and-8-1-3-security-update/302826).

**Recon**: You should create your tool, or upgrade the tool you downloaded in open source. Go this way, you will have many many hard times but when you succeed… 💵💵💵, just run the command and have fun:)

**50/50**: is just 50% recon and 50% manual

**Zero-day**: There have many new vulnerabilities daily, many guys look at that juicy meat, and often they have the team create a zero-day scanner.

In four ways have each successful person:

*Eric (full recon)*

*Ron Chan (full manual)*

*Frans Rosén (50/50)*

*Shubs (full zero-day)*

*(Hit the link and look for their success)*

# 2. Burp Suite (the powerful tool) →install the latest version

This tool was created by [Portswigger](https://portswigger.net/)([install](https://portswigger.net/burp/enterprise/trial)). All of you installed Kali, right? Open Burp Suite and find out the main feature of Burp. (Open Burp → Next → Start Burp)

→ Go to proxy → Open Browser

**a) Repeater**:

In that browser, search any website you like Yahoo, Facebook,… → Go to HTTP history

Click any request you like → Right click → Send to Repeater

Go to Repeater, you can change any information you like. Click “Send” and you will get a response from the server

=> Some vulnerabilities you can find with repeater: [***HTTP Request Smuggling***](https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn), [injection by HTTP header](/@cuncis/silent-killers-how-sql-injection-attacks-through-http-headers-can-bring-down-your-website-and-how-2b7995cd6d8d), [IDOR](/@Steiner254/insecure-direct-object-references-idor-16bf0b981b90), [Parameter Pollution](https://shahjerry33.medium.com/parameter-pollution-zero-day-3feb86ee8a02),…

b) Intruder:

→ Go to HTTP history → Right click → Send to Intruder → Go to intruder

This extension is a tiny hydra:). I always use this to brute force XSS, LFI, SQLi payload, and API,... (of course, you can brute force passwords and usernames if you like (～￣▽￣)～ ).

highlight the value that you want to inject.

Press Add button → Go to Payloads

Paste your payload here → Start attack →wait for the result

That is the main feature (of the community edition). If you want to use Burp Professional don’t worry, most of the extensions are in Github.

Substitute of **Collaborator (super extension to find blind SSRF, blind Command Injection,…)** [https://replit.com/](https://replit.com/) → You can do more things with this(create your tiny website, bypass SSRF black list,…).
