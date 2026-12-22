# $12,900 in Bounties in My First Month of Bug Hunting with Ax Framework

- **Source URL:** https://medium.com/@EthicalOffsec/12-900-in-bounties-in-my-first-month-of-bug-hunting-with-ax-framework-6d530d25c1c2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260211110507/https://medium.com/@EthicalOffsec/12-900-in-bounties-in-my-first-month-of-bug-hunting-with-ax-framework-6d530d25c1c2
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9108 (id 9108)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# $12,900 in Bounties in My First Month of Bug Hunting with Ax Framework

Hi everyone! My name is **Octavian** ([**0xtavian**](https://github.com/0xtavian/)). I am the Founder of the popular [**Ax Framework**](https://github.com/attacksurge/ax), an open-source distributed scanning tool (built from my previous work on [**Axiom Classic**](https://github.com/pry0cc/axiom), with [@pry0c](https://x.com/pry0cc)c), I‘m excited to share how automation generated $12,900 in bug bounty rewards during my first month of hunting!

Before I dive in, I want to note that [**Axiom Classic**](https://github.com/pry0cc/axiom) is now in maintenance mode and will likely not receive future updates. If you’re still using [**Axiom Classic**](https://github.com/pry0cc/axiom), I strongly recommend migrating to the **new** [**Ax Framework**](https://github.com/attacksurge/ax). If you need help transitioning, feel free to reach out to me on **Twitter or** [**Discord**](https://discord.gg/KYcD5E4qjU).

Last month, I decided to try bug bounty for the first time. One advantage I had was the ability to reach out to top bug hunters who already use Axiom to see if they’d like to collaborate. Excitingly, everyone I asked was on board! To avoid taking on too much too quickly, I decided to partner with [**zonduu**](https://hackerone.com/zonduu).

Collaborating with well-known hunters certainly has its benefits — such as leveraging their invites into private programs to expand your target scope, having someone with the necessary reputation to open triage mediation, and, of course, benefiting from their expertise.

Of course, you can still make money in bug bounty without collaborating, but teaming up with experienced hunters can greatly speed up your learning curve if you’re new — it certainly did for me. *(More tips at the end on how newcomers can provide value to well-known hunters and what you can offer!)*

## The Goal

To use Ax Framework to build an automated/semi-automated pipeline for finding vulnerabilities that pay. With a full-time job, I want a system that generates passive income with minimal effort — letting automation do the heavy lifting while I focus on high-value tasks. 🚀

## Automated Recon Workflow

First, we created an initial recon script that runs daily to scan for vulnerabilities on newly discovered subdomains only. Without spoiling too much, the basic workflow is as follows:

## 1. Collect Root Domains

- Gather a list of all root domains for programs that offer a bounty. This can be done using [**bbscopes**](https://github.com/sw33tLie/bbscope), another comparable tool, or manually.

## 2. Subdomain Enumeration

- Create a [**Subfinder**](https://github.com/projectdiscovery/subfinder) config with as many FREE and PAID API keys as possible**.** Some must-haves include SecurityTrails, WhoisXML, and Chaos, but **the more API keys you can get, the better.**
- Use **Ax Framework to distribute Subfinder** across multiple instances.
- Use [**anew**](https://github.com/tomnomnom/anew) to separate new unresolved subdomains from previously seen ones (on the first run, all unresolved subdomains will be “new”).

## 3. Resolving New Subdomains

- Use **Ax Framework to distribute** [**PureDNS**](https://github.com/d3mondev/puredns) to resolve only the newly discovered subdomains from Subfinder.
- The subdomains are resolved multiple times using different resolvers and rate limits.
- Use [**anew**](https://github.com/tomnomnom/anew) to separate new resolved subdomains from previously seen ones (on the first run, all resolved subdomains will be “new”).

## 4. Identifying Web Services

- Use **Ax Framework to distribute** [**httpx**](https://github.com/projectdiscovery/httpx) to scan only the newly resolved subdomains for web services.
- Use [**anew**](https://github.com/tomnomnom/anew) to separate new HTTP(S) services from previously seen ones (on the first run, all HTTP(S) will be “new”).

## 5. Running Nuclei on Newly Found Web Services

- Use **Ax Framework to distribute** [**Nuclei**](https://github.com/projectdiscovery/nuclei), scanning only the newly discovered HTTP(S) services.
- Scan all medium, high, and critical severity templates while removing those that generate too much noise.

## 6. Sending Notifications

- Use [**Notify**](https://github.com/projectdiscovery/notify) to send results to a **Discord or Slack webhook** for quick alerts on newly discovered assets and vulnerabilities.

## Results

💰 **$12,900 in bounties** came from **4 separate vulnerabilities**:

- **$10,000 (Critical)** — Remote Code Execution (RCE)
- **$1,000 (OOS Critical)** — Authentication Bypass + Arbitrary Read
- **$500 (High)** — Exposed Admin Panel leading to credential leaks
- **$1,400 (High)** — Exposed Admin Panel with sensitive information

This semi-automated approach using Ax Framework allowed me to quickly discover these issues with minimal manual effort, all while using publicly available [Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates).

## Newbies: How to Make Yourself Valuable in a Collaboration

If you’re new to bug bounty and looking to collaborate with experienced hunters, there are **a few things you can offer** to make your proposal more attractive:

## Willing to Cover Cloud Costs

- Many experienced hunters run their recon and scanning workflows in the cloud, which can get expensive.
- Offering to help with or completely cover cloud costs (DO, AWS, GCP, Azure, etc.) makes you a valuable teammate.
- Set a budget for cloud costs. For example, my monthly budget is $500. Use my [**referral link**](https://m.do.co/c/541daa5b4786) in the [**Ax Framework**](https://github.com/attacksurge/ax) repo for free credits!

## Access to Useful API Keys

- Passive subdomain enumeration is **heavily API-dependent**.
- If you have access to API keys that can help, such as **SecurityTrails, WhoisXML, Censys, or corporate credentials** for paid data sources, you can add value to a collaboration.
- Just make sure you have the proper permissions before sharing any access.

## Willing to Do Some of the Grunt Work

- Bug bounty can involve a good amount of data filtering, validation, and testing.
- If you’re willing to review raw results, validate vulnerabilities, or write automation scripts, you can contribute meaningfully, even if you’re still learning.

## Learning from the Pros

- In return, you get hands-on experience, access to private programs, and an inside look at how top-tier hunters operate — all of which will massively accelerate your progress.

Being **proactive, reliable, and resourceful** makes **you an asset**, even if you’re just starting out.

## Final Thoughts

By **focusing first on newly discovered subdomains**, you can lay the groundwork to re-scan older data under certain conditions *(save that for a separate workflow).* Ax Framework makes it easy to distribute tasks efficiently, allowing for a nearly fully automated vulnerability discovery process.

This approach has been incredibly effective, and I’ll continue refining it. I do think we got a little lucky in the beginning but time will tell!

If you’re looking to level up your recon workflow, I highly recommend exploring [**Ax Framework**](https://github.com/attacksurge/ax) and automating as much as possible!

If you enjoyed this blog post or want to see a Part 2 or more content about [**Ax Framework**](https://github.com/attacksurge/ax), feel free to **comment or DM me on Twitter.**

Thanks for reading, and happy hunting!
