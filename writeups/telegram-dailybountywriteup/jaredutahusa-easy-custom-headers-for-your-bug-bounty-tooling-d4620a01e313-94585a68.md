# Easy Custom Headers For Your Bug Bounty Tooling

- **Source URL:** https://medium.com/@jaredutahusa/easy-custom-headers-for-your-bug-bounty-tooling-d4620a01e313?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260523074106/https://medium.com/@jaredutahusa/easy-custom-headers-for-your-bug-bounty-tooling-d4620a01e313
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9952 (id 9952)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Easy Custom Headers For Your Bug Bounty Tooling

Jun 17, 2025

If you’re tired of always adding your custom header to your request, or simply forgot, you should consider using aliases.

Here’s an example of my `.zshrc` file. This is only an example and not my real Hackerone username. Update your username.

```
# Custom headers for HackerOne
alias ffuf='ffuf -H "X-Hackerone: t3ngu42"'
alias httpx='httpx -H "X-Hackerone: t3ngu42"'
alias nuclei='nuclei -H "X-Hackerone: t3ngu42"'
alias sqlmap='sqlmap --headers="X-Hackerone: t3ngu42"'
alias curl='curl -H "X-Hackerone: t3ngu42"'
alias wpscan='wpscan --headers "X-hackerone: t3ngu42" --random-user-agent --api-token [redacted]'
```
Likewise, you’ll also want to add the custom header to Burp Suite. Navigate to `Settings -> Sessions` . Add a new session handling rule. Set a specific header value.

Update scope to `Include all URLs`.

Cheers,

-T3ngu42
