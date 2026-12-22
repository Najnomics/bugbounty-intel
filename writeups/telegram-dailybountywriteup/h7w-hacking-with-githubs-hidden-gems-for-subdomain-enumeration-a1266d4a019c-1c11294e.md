# Hacking with GitHub’s hidden gems for subdomain enumeration.

- **Source URL:** https://medium.com/h7w/hacking-with-githubs-hidden-gems-for-subdomain-enumeration-a1266d4a019c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250916171315/https://medium.com/h7w/hacking-with-githubs-hidden-gems-for-subdomain-enumeration-a1266d4a019c
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9149 (id 9149)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Hacking with GitHub’s hidden gems for subdomain enumeration.

Use these tools to automate reconnaissance, save time, and enhance the likelihood of discovering bounties.

I know there are many tools for finding subdomains, such as Subfinder, Sublist3r, Amass, Findomain, and Aquatone. 

However, **trying more tools can surely increase the chances of finding a bounty**. Out of curiosity, I researched and tried other tools as well.

## Introduction

The subdomain is actually a prefix to a domain. For example, if we take the domain ‘evil.com’ the word ‘evil’ is the domain. If we add a word like ‘flower’ it becomes ‘flower.evil.com.’ and ‘flower’ is the subdomain. Identifying subdomains is essential because they may be vulnerable and can expand the scope of our findings.

### [Sudomy](https://github.com/screetsec/Sudomy)

*Sudomy* is a subdomain enumeration tool to collect subdomains and analyzing domains performing advanced automated reconnaissance (framework). This tool can also be used for OSINT (Open-source intelligence) activities.

`the implementation sucks but a great tool`
