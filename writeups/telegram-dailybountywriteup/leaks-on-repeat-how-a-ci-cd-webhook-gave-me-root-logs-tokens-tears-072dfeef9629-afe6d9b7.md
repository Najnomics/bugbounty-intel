# Leaks on Repeat

- **Source URL:** https://infosecwriteups.com/leaks-on-repeat-how-a-ci-cd-webhook-gave-me-root-logs-tokens-tears-072dfeef9629?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250716150819/https://infosecwriteups.com/leaks-on-repeat-how-a-ci-cd-webhook-gave-me-root-logs-tokens-tears-072dfeef9629
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10217 (id 10217)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 🔁 Leaks on Repeat: How a CI/CD Webhook Gave Me Root Logs, Tokens & Tears 🔧💀

Free [Link](https://medium.com/@iski/leaks-on-repeat-how-a-ci-cd-webhook-gave-me-root-logs-tokens-tears-072dfeef9629?sk=6d1d6d5a53ffe063ed012e35f9d0260a)🎈

**Hey there!😁**

# Life’s funny, isn’t it?

One minute I’m sipping my third cup of instant coffee thinking *“I’ve reconned every endpoint on the planet”*, and the next minute, I’m knee-deep in a production log file, holding an AWS key, a Slack token, and someone’s CI dream — all thanks to a forgotten webhook. 😭🔧

So buckle up — this is a wild story of how automation betrayed automation, and a leak repeated itself so many times, even the server cried.

# 🎣 The Recon Ritual: Bless Thy GitDorker

You know how every recon session starts:

```
git clone https://github.com/obheda12/GitDorker.git
python3 GitDorker.py -q "companyname" -d dorks.txt -t <GH_TOKEN> -e
```
Armed with GitDorker and some freshly brewed keyword dorks like:

- `filename:.gitlab-ci.yml`
- `path:.github/workflows`
