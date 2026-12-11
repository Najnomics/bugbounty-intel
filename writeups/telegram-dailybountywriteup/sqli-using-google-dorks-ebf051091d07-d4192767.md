# SQLi Using Google Dorks

- **Source URL:** https://jeyabalaji700.medium.com/sqli-using-google-dorks-ebf051091d07?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250506161108/https://jeyabalaji700.medium.com/sqli-using-google-dorks-ebf051091d07
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2671 (id 2671)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# SQLi Using Google Dorks

May 13, 2023

Using Google dorks we can find SQL injection.

Use this keyword: site:test.com intext:”sql syntax near” | intext:”syntax error has occurred” | intext:”incorrect syntax near” | intext:”unexpected end of SQL command” | intext:”Warning: mysql\_connect()” | intext:”Warning: mysql\_query()” | intext:”Warning: pg\_connect()”

In site just give your site.

If the domain contain any SQL errors we can find here.

Here we got that vulnerable endpoint. So we can start exploiting. Using manual methods or else use sqlmap.
