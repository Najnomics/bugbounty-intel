# Portswigger Unprotected Admin Functionality

- **Source URL:** https://medium.com/@cybernerddd/portswigger-unprotected-admin-functionality-f3829e219db4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251002124802/https://medium.com/@cybernerddd/portswigger-unprotected-admin-functionality-f3829e219db4
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10618 (id 10618)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Portswigger Unprotected Admin Functionality

- **Author:** [@Cybernerddd](http://twitter.com/Cybernerddd)
- **Github:** [https://github.com/cybernerddd/](https://github.com/cybernerddd/)
- **Hasnode:** [https://from-zero-to-cyber.hashnode.dev](https://from-zero-to-cyber.hashnode.dev/series/payload-of-the-day) (Payload of the day Series).

This blog shows how I exploited the [Portswigger unprotected admin functionality.](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)

### ABOUT

This lab has an unprotected admin panel so we had to delete the user `carlos.`

### STEP BY STEP EXPLOITATION

I started by a simple moving around the site, and didnt find anything entertaining.

Used `Gobuster` for hidden directories recon. Command below:

`gobuster dir -u https://your-lab-url/ -w usr/share/wordlists/dirb/common.txt`
Explained:

Gobuster uses a wordlist of common directories *“commom.txt”* in this case, to check to directories on the URL you provide.

/robots.txt is the go-for here. so i visited:

### What is /robots.txt?

robots.txt is a configuration file for web crawlers (like Googlebot, Bingbot). Websites use it to tell search engines:

- Don’t index this page
- Don’t crawl these paths

So the crawler listens… but the attacker sees gold.


Go ahead and visit `/administrator-panel` and Delete user `Carlos` from there.

Thanks for reading…
