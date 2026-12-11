# Subdomain Takeover

- **Source URL:** https://sukhveersingh97997.medium.com/subdomain-takeover-beyond-basics-from-a-bug-bounty-hunters-perspective-8a7ec892ff14?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250901221645/https://sukhveersingh97997.medium.com/subdomain-takeover-beyond-basics-from-a-bug-bounty-hunters-perspective-8a7ec892ff14
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10593 (id 10593)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Subdomain Takeover: Beyond Basics (From a Bug Bounty Hunter’s Perspective)

When I first started hunting bugs, I thought subdomain takeover was just about finding an abandoned domain on services like GitHub Pages, AWS S3, or Heroku. But once you go beyond the basics, you realize that **subdomain takeover isn’t just “find → claim → report.”** It’s about **understanding how web infrastructure works, spotting misconfigurations, and chaining small things into real-world impact.**

As a bug bounty hunter, I want to share how I approach this attack, the tools I use, and some real examples — in simple English so even beginners can follow.

And by the way, if you’d like to connect or ask me questions directly, feel free to DM me on [LinkedIn](https://www.linkedin.com/in/sukhveer-singh-byte128/) — I love connecting with other hunters.

## 🔎 What is Subdomain Takeover?

A **subdomain takeover** happens when:

1. A company points a subdomain (like `blog.example.com`) to a third-party service (GitHub, AWS, Azure, etc.).
2. That service is **no longer claimed or active**.
3. An attacker (or you, as a security researcher) claims it before the company does.

Result: You control the subdomain → you can host content, run phishing pages, or prove impact by showing a harmless POC.

## 🛠️ Tools & Commands I Use

Here are some simple, practical tools that I use for subdomain takeover hunting:

1. **Subdomain Enumeration**

- `subfinder -d example.com`
- `assetfinder --subs-only example.com`
- `amass enum -passive -d example.com`

These give me a big list of possible subdomains.

**2. Checking for CNAME Records**

- `dig blog.example.com CNAME dig shop.example.com CNAME`

1. If the CNAME points to something like `something.azurewebsites.net` or `notfound.github.io` → That’s a potential target.
2. **Automation with Nuclei**

`nuclei -l subs.txt -t takeover-templates/`

1. Nuclei has ready-made templates to check vulnerable services.

## 📖 Example: GitHub Pages

- Suppose `dev.example.com` → `username.github.io`.
- But the GitHub user `username` doesn’t exist anymore.
- If you create a GitHub account with that username, you own the subdomain.

Simple, right? But companies often forget this.

## ⚡Beyond Basics: What I Learned

Most people stop after finding “dead” GitHub Pages or AWS buckets. But beyond basics means:

- **Orphan DNS records**: Subdomains pointing to services that don’t exist.
- **Chained Attacks**: Combine takeover with phishing or cookie-stealing.
- **Impact Reporting**: Don’t just say “takeover possible” → show proof like uploading a harmless HTML page.

For example, once I found a subdomain takeover on a marketing site. Instead of just reporting “takeover,” I uploaded a **CORS exploit demo** to show how attackers could steal user tokens. The company fixed it in 2 hours and rewarded me well.

## 💡 My Workflow

1. Collect subdomains
2. Resolve DNS records
3. Look for NXDOMAIN or unclaimed services
4. Attempt to claim service
5. Prove impact (harmless POC)
6. Report responsibly

I even keep **checklists & workflows** so I don’t miss steps. And yes, I’ve shared them in my eBook too (more below).

## 📚 Want to Learn Bug Hunting Step by Step?

When I was starting, I always wished for a **beginner-friendly book** that explained things in plain language, with real commands and checklists. That’s why I created my eBook 👉 [Find Your First Bug](https://sonubiz.gumroad.com/l/Find-Your-First-Bug).

Here’s what you’ll get inside:

- 🐞 **Easy Step-by-Step Guide** — Learn how to find & report your first bug.
- 💻 **Hands-On Examples** — XSS, SQLi, IDOR explained simply.
- ⚡ **Quick Lab Setup** — Hack safely in minutes.
- ✅ **Checklists & Workflows** — Recon → Exploit → Report like a pro.
- 📝 **Bug Report Template** — Submit bugs the right way.
- 🎁 **Free Bonuses** — Cheat sheets, journal, 100+ tools & resources, 100+ commands.
- 💵 **Learn How to Get Paid** — Rewards, payouts & motivation.

I’ve also included **real recon & exploitation checklists** that I personally use when hunting subdomain takeovers and other bugs.

If you’re just starting, this book will **save you months of confusion.**

👉 Check it out here: [Book](https://sonubiz.gumroad.com/l/Find-Your-First-Bug)

## 🔗 Connect with Me

I often share bug bounty insights, hunting workflows, and security writeups on my [LinkedIn](https://www.linkedin.com/in/sukhveer-singh-byte128/).

If you have any doubts or want to share your first bug story, my DMs are always open.

## 🚀 Final Thoughts

Subdomain takeover may sound like an “easy” bug, but when you go beyond basics, it becomes a **powerful, high-impact attack.**

As bug bounty hunters, our job is not just to find issues but also to **understand the bigger picture, show impact, and help companies secure their systems.**

And if you want a complete beginner-friendly roadmap to finding your **first bug**, don’t forget to grab my eBook 👉 [Find Your First Bug](https://sonubiz.gumroad.com/l/Find-Your-First-Bug).

Let’s keep learning, keep hacking, and keep sharing.

See you on [LinkedIn](https://www.linkedin.com/in/sukhveer-singh-byte128/) 👋
