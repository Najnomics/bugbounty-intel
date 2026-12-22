# A must-use tool for subdomain enumeration.

- **Source URL:** https://medium.com/@loyalonlytoday/a-must-use-tool-for-subdomain-enumeration-12d49bf1a02f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250413075940/https://medium.com/@loyalonlytoday/a-must-use-tool-for-subdomain-enumeration-12d49bf1a02f
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9319 (id 9319)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# A must-use tool for subdomain enumeration.

## One of the most underrated tools for subdomain finding.

⚠️DISCLAIMER: INFORMATION IN THIS ARTICLE IS ONLY FOR EDUCATIONAL PURPOSES. ANY MISUSE OF THIS INFORMATION BY THE AUTHOR OF THIS ARTICLE IS NOT RESPONSIBLE.


**WELCOME BACK**


In this article, you will learn about a tool that will help to find some hidden subdomains of your bug bounty. This is the must-use tool for bug bounty hunters.


**THANKS FOR CREATING THIS TOOL → DUTY1G**


**click on the below link⬇️**

**To install this tool copy the below command and paste it into your Kali machine then click on enter**

`pip install subcat`
**Confirm whether it was successfully installed or not with the below message**⬇️

`subcat -h`
**Before you scan for subdomains configure your API keys for better results open the below command**⬇️

`nano ~/.subcat/config.yam`
**Paste your keys as shown in the below image. then save it by pressing ctrl+s , ctrl+x**

**To Scan subdomains for your single target and save them into a file with the below command ⬇️**

`subcat -d yourtarget.com -o yourtarget_Subs`
