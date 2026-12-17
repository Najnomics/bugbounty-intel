# First Bug Bounty

- **Source URL:** https://medium.com/@tom.sh/first-bug-bounty-ba6088fc2615?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240302060203/https://medium.com/@tom.sh/first-bug-bounty-ba6088fc2615
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5433 (id 5433)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Recon / Enumeration tips

After about 6 months of cybersecurity studying, I have finally found my first bug, multiple actually. Here’s the list

- Reflected XSS
- 2 Detailed SQL error pages
- User Enumeration
- Some other very minor ones

I am mainly going to talk about the XSS as it is the most valuable out of them all.

\# Recon

This program had all company assets in scope, so this mean it can be any wildcard subdomain I can find.

For recon, the difference between CTF’s and real world engagements are like night and day.

Most of the time, OSINT is your best friend with real world engagements, so because of this tools such as assetfinder or subfinder are perfect for your recon phase.

Syntax :

`subfinder -d example.com > domains.txt``assetfinder -subs-only example.com >> domains.txt`
These 2 can come up with dupes so we can filter out unique domains with the following

`cat domains.txt | sort | uniq > all.txt`
all.txt should now contain all possible subdomains for your scope, and you can begin your hacking right now if you wanted.

A tip I recommend is searching for common words in the subdomains like “admin”, “info”, “api”, “payment” etc.

Here is the subdomain I found my XSS on

- partnerdiscovery.redacted.com

\# Recon 2

After a bit of basic manual recon I found a search term that I can use, and of course my input was reflected.

I noticed that it was being reflected more than once though. And only one of them was being filtered. I could simply break out of the HTML with “>.

After that it was pretty simple, wappalyzer told me it was running nginx but a lot of the other servers in the scope were running akamai. I found a small list of payload for akamai XSS bypass and after a couple minutes I had my alert(1) firing for me.

Unfortunately at the time of writing DOM XSS has been removed from the scope and is currently invalid, my guess is because a lot of XSS dupes were being found.

\# Tips

My number one biggest tip is that automated tools are your complete enemy, do NOT under any circumstance user gobuster or SQLMAP. These tools will get you 403'd faster than a script kiddie can fire up msfconsole.

A really good helper can be using the Burp Suite target tab for a tree view of all sources on the website, where you can filter out for requests with params, different status codes and lengths.

\# Advice

Do not give up, its really easy to feel very little and under skilled when loading up a target for the first time, and everything looks very proffesional and alien to what you are used to with CTFs. Trust me I’ve been there. But something I told myself was is that there are vulnerabilities in everything!.

If I gave up after seeing how many domains were in scope (trust me it was a lot) I wouldnt be sitting on this sweet XSS exploit would I?
