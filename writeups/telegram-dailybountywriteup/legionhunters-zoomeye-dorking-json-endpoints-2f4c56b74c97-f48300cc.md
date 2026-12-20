# ZoomEye Dorking | JSON Endpoints

- **Source URL:** https://medium.com/legionhunters/zoomeye-dorking-json-endpoints-2f4c56b74c97?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251230005056/https://medium.com/legionhunters/zoomeye-dorking-json-endpoints-2f4c56b74c97
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10227 (id 10227)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# ZoomEye Dorking | JSON Endpoints

## Dorks for Juicy JSON Endpoints + Deep Recon

3 min readJul 15, 2025

*⚠️ Disclaimer: All techniques included in this blog is only for educational and ethical vulnerability testing purposes. Author not responsible for any misuse!*

Check complete series from beginning

👉 Site: zoomeye.ai

```
http.body="keyword" && http.header=".json"
http.body="keyword" && http.header="Content-Type: application/json"
```
`http.header="Content-Type: application/json" && http.body="api."````
http.header="Content-Type: application/json" && http.body="message"
http.header="Content-Type: application/json" && http.body="status"
```
`http.header="Content-Type: application/json" &&…`
