# Email Flooding Without Knowing Victim Email Via CSRF

- **Source URL:** https://0xshuvo.medium.com/email-flooding-without-knowing-victim-email-via-csrf-8de8bf5de3a3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250304083150/https://0xshuvo.medium.com/email-flooding-without-knowing-victim-email-via-csrf-8de8bf5de3a3
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8144 (id 8144)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Email Flooding Without Knowing Victim Email Via CSRF

🔱‼️#ॐ\_Har Har Mahadev\_ #ॐ ‼️🔱

I’m Shuvo Kumar Saha , a security researcher and a bug bounty hunter from Bangladesh.

In this blog, I will share an interesting bug I discovered last month on a website. The bug revolves around how I can email flooding without knowing victim email via crsf.

**Let’s Start**

This bug raises when user login account and go injection CSRF payload web this bug trigged. There is no need-to-know which victim account email address, this bug trigged when user login and account open on victim browser. There is main problem, targeted website mechanisms that if user login and one url forget get request run on vicktim browser it fatch email from victim logined account send to server.

url like : [https://con.target.tech/realms/prod-realm/login-actions/reset-credentials?client\_id=target-console&tab\_id=](https://console.neon.tech/realms/prod-realm/login-actions/reset-credentials?client_id=neon-console&tab_id=jgnRsc-wPWM)ramdom-id

In this url have 2 params none of them validate on server side. so my hacker mind hit me. let’s Do somethings, Then I use customize csrf code that send 100 times request just when victim go csrf injected side.

Here is code :

```
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSRF PoC</title>
    <script>
        function sendCSRFRequests() {
            const targetURL =…
```
