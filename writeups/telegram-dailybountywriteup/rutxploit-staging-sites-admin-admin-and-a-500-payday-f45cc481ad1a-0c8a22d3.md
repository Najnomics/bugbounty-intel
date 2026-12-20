# Staging Sites, Admin

- **Source URL:** https://medium.com/@rutxploit/staging-sites-admin-admin-and-a-500-payday-f45cc481ad1a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905084007/https://medium.com/@rutxploit/staging-sites-admin-admin-and-a-500-payday-f45cc481ad1a
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10274 (id 10274)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Staging Sites, Admin:Admin, and a $500 Payday

**Let me tell you something real** — most people in bug bounty rush for the login pages, main apps, and dashboards. But what made me my biggest bounties? It wasn’t anything flashy. It was **old, dusty subdomains** that most people ignore.

## 🧭 Where I Started

One day I was going through a private program, bored, already scanned the main app, found nothing cool. So I thought — *what if I just dig through their old assets?*

I ran this:

`curl -sL https://crt.sh/?q=%.target.com&output=json`
Boom. Tons of subdomains. Most dead, but a few were **still alive**.

## 🔎 What I Found

One of them was something like:

`staging-login.target.com`
I opened it, and guess what? A full login panel. Looked like it hadn’t been updated in years. I tried basic creds (`admin:admin`), and it worked.

I was inside a **staging dashboard** with hardcoded API keys, some internal endpoints, and a Laravel app in debug mode.

I couldn’t believe my luck.

## ⚡ The Result

I quickly wrote a PoC report, explained everything clearly, and submitted it.

- Reported: Within 2 hours
- Triaged: Same day
- Bounty: **$ 500**

All because I checked an old subdomain.

## 🧠 What This Taught Me

## *“Old things break silently. And no one’s watching.*

Since then, I always do **deep subdomain recon**. My fav tools:

- `subfinder`
- `amass`
- `httpx`
- `nuclei`

I run these, filter live ones, and just… explore. No rush. That’s where the real stuff hides.

## 🕳 Bonus Tip: Subdomain Takeover

I also scan for broken CNAMEs with tools like `subzy` or `tko-subs`.

Example:

Found `blog.target.com` → 404 error → pointed to GitHub Pages → takeover possible.

Instant bounty.

### 👣 **Final Thought**

Don’t follow the crowd. The best bugs I’ve found were sitting quietly in the corners of the internet — abandoned but alive.

If you’re a bug hunter, just remember: **forgotten ≠ unimportant**.

**Happy hunting.**

💬 **Let’s Connect**

If you liked this write-up or want to share your own bug bounty story, feel free to reach out or follow me:

🔗 [LinkedIn](https://www.linkedin.com/in/rutxploit/) — Rutvik Kalkumbe
