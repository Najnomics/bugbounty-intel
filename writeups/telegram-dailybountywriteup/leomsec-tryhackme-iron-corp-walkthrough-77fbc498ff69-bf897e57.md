# TryHackMe Iron Corp Walkthrough

- **Source URL:** https://medium.com/@leomsec/tryhackme-iron-corp-walkthrough-77fbc498ff69?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142244/https://medium.com/@leomsec/tryhackme-iron-corp-walkthrough-77fbc498ff69
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4245 (id 4245)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# TryHackMe Iron Corp Walkthrough

*Here I’m going to share a walkthrough/explain my thoughs while doing the TryHackMe Iron Corp room.*

## Starting \~#

As I like to always start the CTFs, I just ran Nmap looking for all TCP ports and it returned quite a few ports (53, 135, 3389, 8080, 11025, 49667 and 49670), the description of this room tells us to use “*ironcorp.me*” to access it so I assumed there would be some subdomains available, I used the *FFUF tool* to fuzz the *HOST header.*

## Web Exploitation \~#

When going to ironcorp.me on port 8080 we see like a admin dashboard page, but I didn’t find anything that could be done there, on port 11025 we see a different page saying “*coming soon*”, after a while of trying different things on both of these pages and finding nothing, I looked for the result of *FFUF*, where it found the “*admin*” and “*internal*” subdomains, added it to the “*/etc/hosts*” file and then tried to access it, the “*internal*” subdomain returns a 403 error, and the “*admin*” returns a login popup (*the port 8080 returns the same page for all of them*), as I didn’t find that much info so far I decided to run FFUF again to look for *paths* and didn’t find anything really usefull like info about users, so I thought about using *hydra* to brutefoce that admin page, after a while it’s able to find login and password, when logged in we can see a search input, testing for different names or letters we can see that nothing changes on the page (I tried for SQLi, Code injection).

## Chains \~#

There’s another kind of test we can do on search input, I pass the link for “*internal*” subdmonain here and it shows the message “*you can find your name here*” (the *here* is a *ancor tag)*, if we click on it it’s going to return a 401 page, but we can copy the url and pass to the search input, now the page shows “*My name is equinox\<whatever you type as argument>*”, as it was showing this equinox and reflecting what I sent as argument I decided to start burp because I preferer to test it there.

We can use this to execute codes on the machine using “&&” to concatenate the code with the one it’s already executing, I first tried a *DIR* as it’s a windows machine and it returned the directory listing of this machine, now I just searched for a *reverse shell* using *powershell* and sent it as argument, when I got connected to the machine I noticed that the user already had the admin privilege (no privilege escalation needed), I tried going to the root directory but it didn’t work, so I tried to change the permissions of the directory and it didn’t work either, now I decided to try the *TYPE* command with the path to the flag as it is predictable “\<UserDesktop>/root.txt” to show the content of it and it worked, after it I just got the user flag to finish the room.
