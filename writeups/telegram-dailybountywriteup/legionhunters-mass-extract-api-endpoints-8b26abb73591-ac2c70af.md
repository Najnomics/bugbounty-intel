# Mass Extract API endpoints

- **Source URL:** https://medium.com/legionhunters/mass-extract-api-endpoints-8b26abb73591?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251028042200/https://medium.com/legionhunters/mass-extract-api-endpoints-8b26abb73591
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10797 (id 10797)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Mass Extract API endpoints

## Fetch via Javascript Oneliner

3 min readAug 27, 2025

*⚠️ Disclaimer: This is only for educational and ethical pentesting purposes with permission. Author not responsible for any actions!*

### **1️⃣ First do the recon to find the API documentation**

- After you fetched the subdomains , just grep for “api”

```
#case insensitive match (-i)
#this is a broader match
cat subdomains_list.txt | grep -i "api"
#more efficient
cat subdomains_list.txt | grep -i "api\."
cat subdomains_list.txt | grep -i "api-"
```
Don’t like doing above? Okay just install Gemini CLI Agent, and tell it to scan the file and scan which subdomains are most likely related to API

```
npm install -g @google/gemini-cli
gemini
```
Gemini CLI is free to use, but after few prompts, the model will be downgraded automatically. But for beginners it’s much better than Claude Code CLI which is quite expensive.
