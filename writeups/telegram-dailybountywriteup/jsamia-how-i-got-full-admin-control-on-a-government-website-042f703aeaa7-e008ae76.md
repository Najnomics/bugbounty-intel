# How I got full admin control on a government website

- **Source URL:** https://medium.com/@jsamia/how-i-got-full-admin-control-on-a-government-website-042f703aeaa7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251024011858/https://medium.com/@jsamia/how-i-got-full-admin-control-on-a-government-website-042f703aeaa7
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11261 (id 11261)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How I got full admin control on a Gov site

Been a very long time since I’ve done a writeup here so I’ll try to go into more detail about the process I had and the vulnerability.

To start off this was on a government website. I can’t say which government website we will just call Target.com

## **Recon**

As always when I pick a target I start with subdomain enumeration

```
subfinder -dL targets.txt -o subs.txt
cat targets.txt | assetfinder -subs-only >> subs.txt
python3 remdup.py -f subs.txt
```
Pretty simple, we are using both subfinder and assetfinder, outputting to a single list, then using a python program to remove any duplicate entries. Often times I’ll mix in a few more but for this story we will keep it simple.

```
httpx -l subs.txt -title -wc -status-code -fr 
httpx -l subs.txt -o httpx.txt
```
I recommend also outputting this with no added syntaxes so we can later pass it to other tools, but for this specific story, this was all that was needed. To explain, *-wc* shows the page wordcount while *-fr* is follow redirects.

XMind is a great tool to use for organizing notes and subdomains, I often pair that with a .txt file for notetaking and staying organized.
