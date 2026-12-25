# Sub-finder tool methodology

- **Source URL:** https://medium.com/@tharunteja725_8686/sub-finder-tool-methodology-1dcb2622b0d5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240818173011/https://medium.com/@tharunteja725_8686/sub-finder-tool-methodology-1dcb2622b0d5
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7005 (id 7005)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Sub-finder methodology

15 hours ago

Basically it is used to find the subdomains associated with the domain

After installing the subfinder do follow below methodology

Subfinder -d domain.com > domain.txt

Now all the files got saved in domain .txt

Then we can find the number of domains in the domain.com by inserting wc -l

Then after saving the stuff in domain.txt

We need to find the urls as http or https by httpx or httprobe usually https represents secure stuff we run httprobe or httpx for req urls and save them as live domains for hunting
