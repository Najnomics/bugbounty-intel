# How To find Subdomain Takeover

- **Source URL:** https://security-sphinx.medium.com/how-to-find-subdomain-takeover-4b20bd20edfe?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230517165054/https://security-sphinx.medium.com/how-to-find-subdomain-takeover-4b20bd20edfe
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2509 (id 2509)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How To find Subdomain Takeover

--

What is subdomain Takeover


When attackers gain complete control of their target subdomain this happens when the CNAME of the subdomain is miss config.

How can you identify it?


There is a municipal way to take over a subdomain it depends on which kind of service they are using or whether it is Vulnerable or not. there is a very famous GitHub repository that helps me to find sub-domain takeover. It is [can-i-take-over-XYZ](https://github.com/EdOverflow/can-i-take-over-xyz) it provides a lot of information you need to confirm whether we can take over the subdomain or not.

How to find the subdomain Takeover


When we are done with our Recon we have a lot of subdomains to check wheatear we can take over those subdomains or not to check on it We are going to use tools such as [Subjack](https://github.com/haccer/subjack), [sub404](https://github.com/r3curs1v3-pr0xy/sub404), and [Tko-subs](https://github.com/anshumanbh/tko-subs). to check if we can find any Potential subdomain takeover but using this tool you can save time and check fast on all of the subdomains But I think you are going to find duplicates a lot of time. so I suggest you make your script I know it is hard but after making your script you are going to find fewer duplicates and more bounty.

My Experience


It is just a story of yesterday when I am doing bug bounty on Target after competing with my Recon on it. I checked all screens short of subdomain by [gowitness](https://github.com/sensepost/gowitness). I found some interesting subdomains screen short. In that, I found a very interesting error It was a Fastly error

By looking that that error it tells me to check if this domain is added to the service or not. after doing some research on this I come to know that error is occupied when the domain is not listed on the service of Fastly. then I go to [fastly](https://www.fastly.com/) make an account on it and go to create a delivery service and add that domain in the field of domain and click on add but unfortunately, it gives me the domain is already taken by another customer.

I was a little bit sad at that point but always check if a subdomain is in the control of the owner or not. Do not just report after finding a simple error.

Thank you for reading, and I look forward to sharing my knowledge with you all.
