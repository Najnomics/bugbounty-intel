# I Found a Critical Google Bug in a Hackathon (And Earned a P1 Bounty)

- **Source URL:** https://medium.com/@ibtissamhammadi1/i-found-a-critical-google-bug-in-a-hackathon-and-earned-a-p1-bounty-af1142173c5f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905192403/https://medium.com/@ibtissamhammadi1/i-found-a-critical-google-bug-in-a-hackathon-and-earned-a-p1-bounty-af1142173c5f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10156 (id 10156)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# I Found a Critical Google Bug in a Hackathon *(And Earned a P1 Bounty)*

A single leaked credential gave me full access to Google’s Cloud BI Hackathon — here’s how it happened.

I’ve hunted bugs for years, but this one? **It shocked even me.**

Ranked **#4 for P1 bugs on Bugcrowd**, I thought I’d seen it all — until a **Google Cloud BI Hackathon** led me to a **critical Google bug** that could’ve exposed **internal dashboards, logs, and employee data.**

And the craziest part? **It started with a simple GitHub search.**

### From GitHub to Google’s Backend: Tracing the Leak

**The Setup: Why Looker API Was the Perfect Target**

Google’s **Looker** (a BI tool) is a goldmine for bug hunters. Why?

- It handles **sensitive data** (dashboards, user logs, DB connections).
- Companies often **misconfigure permissions** during hackathons (rushed code = leaks).

I’d found **minor Looker API access** issues before, but this time? **It was different.**

**The Hunt: How I Stumbled on the Exploit**

While digging through **GitHub commits** related to the **Google Cloud BI Hackathon**, I typed:

`site:github.com "looker client_secret"`
