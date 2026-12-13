# Agent T walkthrough — TryHackMe

- **Source URL:** https://medium.com/@ahmedessmat/agent-t-walkthrough-tryhackme-e6831a57af33?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250316094911/https://medium.com/@ahmedessmat/agent-t-walkthrough-tryhackme-e6831a57af33
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9057 (id 9057)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Agent T walkthrough — TryHackMe

Agent T is an easy box from [tryhackme](https://tryhackme.com) targeting the use of a backdoor exploit to get root.


**We are Tasked to find *the* flag.**


## ***Nmap Scan:***

As usual we run a nmap scan to check on open ports, I prefer ‘-A -sS -sV -vv’ nmap arguments to be very precise ,But since we know that this is a web room I rounded it up to “show service ‘-sS’ and show version ‘-sV’ “ arguments only to save time.

Now we know that the machine is hosting a website on Port 80 HTTP, And what makes this even better that we got the **PHP version leaked.**

## BurpSuit:

Although it is NOT necessary but to be more ensure about the version we can use [BurpSuit](https://portswigger.net/burp) to Check the HTTP headers:

Now that we are certain of the PHP version we can search online for any possible vulnerabilities.

**Interesting exploit that leads to RCE.**

I ran the exploit code and it asked for the host url:

**And just like that we’re in as root.**

## Capture The Flag

Now all we need to do is find the flag.

Since I'm not in the root directory and i cant use ‘cd’ command

I gave it a shot to try finding the flag manually without using ‘find’ command.

# Congrats

Just as easy as it might seem , The flag was captured.
