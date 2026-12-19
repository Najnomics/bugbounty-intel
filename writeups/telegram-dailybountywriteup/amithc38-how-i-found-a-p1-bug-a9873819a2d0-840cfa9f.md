# How I Found A P1 Bug

- **Source URL:** https://medium.com/@amithc38/how-i-found-a-p1-bug-a9873819a2d0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230301061731/https://medium.com/@amithc38/how-i-found-a-p1-bug-a9873819a2d0
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/409 (id 409)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found A P1 Bug

Hi,

Myself Amith,

So let’s get started “How I Found A P1 Bug”

As usual after my office hour, I thought to hunt on a domain and started browsing through Bugcrowd and found a program. As per the policy, I can’t reveal the target domain name, so let’s say domain as “[x.com](http://x.com/)”.

Information Gathering:

As usual I started gathering subdomains, used some google dorks to find subdomains. After gathering subdomains, I started looking for login portals of x.com.

site:\*.x.com inurl:”\*admin | login” | inurl:.php | .asp

The above dork found a login page for one of the sub-domains of x.com, After a lot of manual checks and filtering each outputs, finally I found a sub-domain “y.x.com” which points to WHM Console. When I click on that link it directly gave me access to WHM Console Dashboard.

I was surprised and when I checked the URL, the username and password itself is passed with the URL and it automatically logged me in to the console.

So immediately reported the misconfiguration to them via their Bugcrowd bug bounty program.

After three days I got the response from Bugcrowd, unfortunately they said that it was a duplicate.

But, I’m happy that I could find this bug with less efforts.

“Google Dorking” will never let you down.

Thank you
