# Web Reconnaissance For Bug Bounty

- **Source URL:** https://medium.com/@noli.mtz/web-reconnaissance-for-bug-bounty-1548fcec648c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221016112156/https://medium.com/@noli.mtz/web-reconnaissance-for-bug-bounty-1548fcec648c
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/263 (id 263)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Web Reconnaissance For Bug Bounty

I know you’ll love this blog guys and this time to talk about information gathering for our targets in bug bounty, I have tools, tips so you can get as much information as you can.

All the examples that I’m going to show you are from the IBM Vulnerability Disclosure Program.

## RECONNAISSANCE

This is a basic step to hack ANY target, company, hack the box machine if you wanna hack someone you need to get information! A lot of information because… how are you going to hack a company with any information about it?

I have a little list with things that I usually do for this phase:

1. Understand how the company works and how the web app works
2. Go to the web app and use it as a normal user (if you find something weird take a note)
3. Look for information on domains names with tools like **whois** and [https://viewdns.info/reversewhois/](https://viewdns.info/reversewhois/)
4. Try to get IP addresses with nslookup
5. Look for more information on SSL certificates with crt.sh web
6. Subdomain enumeration with looks like gobuster, sublist3r and you should also look for subdomains of subdomains
7. Service enumeration: this can be done with NMAP or with SHODAN.io
8. Directory brute-forcing
9. Web spidering
10. GitHub recon

Now that you know the things that I do with a target, I’ll explain everything with more details.

## Understand how the company works and how the web app works

With this you can start guessing things, like the technologies that the company is using right now, because think about it… why would you try SQLi in a domain that is not connected to a database?

## Go to the web app and use it as a normal user

You need to understand what you can do as a regular user and map the application, input’s, URL, endpoints? Imagine if you find a input on Netflix to search for a movie, maybe that’s connected to a database right?

## Look for information on domains names with tools like **whois**

This tool it’s great because you can get a lot of information about your targets, emails, phone numbers, etc.

Sometimes the information isn’t correct so that why you can use this site look for more domains: [https://viewdns.info/reversewhois/](https://viewdns.info/reversewhois/) this site allow you to find domains names owned by an individual or a company

## Try to get IP addresses with nslookup

This step it’s great because will help us to understand more about the network target, you can scan an IP with nmap and get more and more info!

We can try to find an IP range with the whois command and the IP!

And we get more info, look they are working with Akamai!

## Look for more information on SSL certificates with crt.sh web

Thanks to the SSL certificates we can get more domains that works with the same certificate and with that our surface attack is bigger and bigger:

## Subdomain enumeration with looks like gobuster, sublist3r and you should also look for subdomains of subdomains

With this we can find more info about the web app, imagine if you find a very well hide admin panel, to use this tools you need a list, you can get this and it’s great: [https://github.com/danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)

This is very basic so I won’t show you how to use this tools xD

## Service enumeration: this can be done with NMAP or with SHODAN.io

I love this, we have two types of service enumeration:

- **active**: We try to connect to the servers to get information
- **passive**: We get information for search engines like shodan

With nmap you can try to get the services on a server, this is very basic so if you’re reading this is because you know how to use it right?

But with SHODAN you can get information about a target:

SHODAN it’s a great tool to get information!

## Directory brute-forcing and web spidering

This step will help you to find specific parts on a wep application like an admin panel, log files, scripts, etc.

To do this you can use gobuster and the ZAP proxy with the spider tool, ALWAYS DO THIS!

## GitHub recon

This is one of my favorites because imagine… y**ou’re reviewing the code of a web app and then a developer push new code there and that might have credentials, API key or the code of a specific function showing you how the app makes a query to the database and with that you can bypass the filters and BOOM! You have a SQL injection** thanks to the code, you can get information about the developers, about the technologies, etc.

The GitHub recon its a huge topic and I’ll write a blog with more details about it!

GUYS! I hope this is valuable for you and you can learn something, again don’t forget to follow me and give a lot of claps! Thanks for your time guys.
