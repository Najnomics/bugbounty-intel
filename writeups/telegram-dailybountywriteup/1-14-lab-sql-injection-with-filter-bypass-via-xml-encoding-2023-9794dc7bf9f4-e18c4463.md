# 1.14 Lab

- **Source URL:** https://cyberw1ng.medium.com/1-14-lab-sql-injection-with-filter-bypass-via-xml-encoding-2023-9794dc7bf9f4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240107140659/https://cyberw1ng.medium.com/1-14-lab-sql-injection-with-filter-bypass-via-xml-encoding-2023-9794dc7bf9f4
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4837 (id 4837)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 1.14 Lab: SQL injection with filter bypass via XML encoding | 2023

## This lab contains a SQL injection vulnerability in its stock check feature. The results from the query are returned in the application’s response, so you can use a UNION attack to retrieve data from other tables. The database contains a user table, which contains the usernames and passwords of registered users. To solve the lab, perform a SQL injection attack to retrieve the admin user’s credentials, then log in to their account | Karthikeyan Nagaraj

2 min readDec 28, 2023

--

# Description

This lab contains a [SQL injection](https://portswigger.net/web-security/sql-injection) vulnerability in its stock check feature. The results from the query are returned in the application’s response, so you can use a UNION attack to retrieve data from other tables.

The database contains a `users` table, which contains the usernames and passwords of registered users. To solve the lab, perform a SQL injection attack to retrieve the admin user's credentials, then log in to their account.

## Solution

1. Capture the request of `Check Stock` Functionality and send it to the repeater
2. The data are sent in JSON Format. The `storeid`parameter is vulnerable to SQL injection.
3. Now, Inject the below payload in `storeid` and send the request
`1 UNION SELECT username || ‘~’ || password FROM users`
4. You will receive a warning “Attack detected”, so to bypass this, we have to encode the payload. So we gonna install a tool called `Hackvertor.`
5. In Burp, Navigate to Extensions → BApp Store → Select Hackvertor → Click install
6. After installation → Select the Payload → Right Click → Click Extension → Hackvertor → Encode → dec\_entities or hex\_entities
7. This will add the payload between the tags, that will encode the payload which bypass the firewall
8. Send the Request, you’ll receive usernames and passwords. Use the administrator credentials to log in to admin Account to solve the lab.

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for **Free** Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
