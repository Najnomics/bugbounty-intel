# Injected #2

- **Source URL:** https://medium.com/@red.whisperer/injected-2-lessons-from-hacking-a-financial-company-a95c974a3604?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251101211328/https://medium.com/@red.whisperer/injected-2-lessons-from-hacking-a-financial-company-a95c974a3604
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11461 (id 11461)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Injected #2: Lessons from Hacking a Financial Company

Last week we heard about a massive breach of RedHat, leading provider of enterprise open source solutions which provides many IT and support services to the biggest companies and government orgs in the world.

Not many details were published yet about this breach, but we can understand that it’s not a usual network vulnerability in RedHat’s infrastructure. Not an unpatched Microsoft Exchange server or a vulnerable Ivanti VPN service that left behind. This hack was aimed to the company’s GitLab account, hosted and managed outside of RedHat’s infra.

These kinds of hacks are a great example to the modern attack surface of most companies — third party services that are not managed by the organization. The organization itself only has set of credentials (passwords, SSH keys, tokens and more) that must not be leaked. But leaks happens. All the times.

And here I’ll share a recent red team engagement I had that has some in common with the RedHat’s hack.

## Hacked This Week

A financial company that I’ve never worked with before reached out requesting a comprehensive external penetration test to ensure the security of its public-facing assets. As expected from a financial company, it demonstrated a mature approach to cybersecurity — performing regular code reviews, conducting both internal and external penetration tests twice a year, and maintaining a small but highly motivated security team. The goal was clear: to confirm that no hidden vulnerabilities threatened their expanding digital presence.

I accepted the engagement and began by running automated reconnaissance to map the company’s external attack surface — enumerating domains and subdomains, discovering exposed services, and cataloging publicly reachable assets for deeper testing. The main assets I found were:

- Main website — gives the company’s customers account management functionalities
- Mail — the MX record points to a mail service based on Office365 in Microsoft
- Mobile API — API server for the mobile app used by the customers

As shown here, it’s a pretty small attack surface, and actually nothing serious was found on these hosts in terms of vulnerabilities. I enumerated every host thoroughly but it was very clear that this company takes security seriously.

But I also tried some reverse DNS using [ViewDNS](https://viewdns.info/) and found another host with a new domain that does not sounds even close to the company’s name. By using VirusTotal, I also found some vHosts under this IP address and at this point I started with some dirbusting for every vhost I had.

An interesting result came from dirbusting on *dev.target.com*: /.git/config!

I quickly used GitTools to dump the exposed code, but for my surprise the code was boring, no secrets or any logic in it. Only some frontend CSS and scripts that were unrelated to the company’s main assets.

But there is also a token. A *ghp* token, which is a **GitHub Personal Access Token** that can be used as an alternative to password for authentication.

Taking this token directly to my terminal and firing off a curl command to [https://api.github.com/](https://api.github.com/) I validated this token successfully and started to enumerate the user’s permissions, repositories and everything this user had access to.

Luckily, this token had access to every repository of the company! So I started immediately downloading every repo to my local machine, hope to find some code vulnerabilities so I’ll have good findings in this project.

The code was very interesting — a lot of functionalities and APIs for the website and the mobile app, but still no sign to a clear vulnerable piece of code that would help me as an external attacker.

I found a repository that was a testing environment to the main mobile API server, with almost identical code base. The important part that was different from the production version was that credentials weren’t in env variables! The credentials were hard-coded in the project!

That was the jackpot. I used these credentials to authenticate to the Office365 mail, and since it’s a service and not a real user, there was no 2FA that could stop me from accessing this account.

By owning this account I was able to get Account Takeover on any user by reseting user’s password and catching it from the sending email!

With this in hand, I was happy to send my report to the client and showing critical impact on the company :-)

**Lessons for hunters:**

- The weak spot of companies you’re hacking could be not directly in the target’s managed infrastructure, but on a third party service the target uses. Don’t forget to look there!
- Squeeze the recon lemon — enumerate every host for vhosts, reverse DNS, dirbusting, tokens of services. Always think how you can use every lead you found to get a better picture of your target.

### Chuxploit:

We are about to create some new and modern hacking challenges, involving abuse of third party services and misconfiguration vulnerabilities. We believe that these issues are very common and many of the modern breaches caused by a misconfigured S3 bucket or a Firebase DB without any protection.

Stay tuned!
