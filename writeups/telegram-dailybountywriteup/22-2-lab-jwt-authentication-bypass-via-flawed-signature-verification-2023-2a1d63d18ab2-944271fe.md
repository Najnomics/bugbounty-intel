# 22.2 Lab

- **Source URL:** https://cyberw1ng.medium.com/22-2-lab-jwt-authentication-bypass-via-flawed-signature-verification-2023-2a1d63d18ab2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240814094636/https://cyberw1ng.medium.com/22-2-lab-jwt-authentication-bypass-via-flawed-signature-verification-2023-2a1d63d18ab2
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4410 (id 4410)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 22.2 Lab: JWT authentication bypass via flawed signature verification | 2023

## This lab uses a JWT-based mechanism for handling sessions. The server is insecurely configured to accept unsigned JWTs. To solve the lab, modify your session token to gain access to the admin panel at /admin, then delete the user carlos | Karthikeyan Nagaraj

# Description

This lab uses a JWT-based mechanism for handling sessions. The server is insecurely configured to accept unsigned JWTs.

To solve the lab, modify your session token to gain access to the admin panel at `/admin`, then delete the user `carlos`.

You can log in to your own account using the following credentials: `wiener:peter`

# Solution

1. Log in to your Account using `wiener:peter`
2. Copy the Session Cookie using Cookie Editor
3. Navigate to [token.dev](https://token.dev/) and paste the JWT cookie that you Copied
4. Change the Header Values like as below

```
{
  "type": "JWT",
  "alg": "none"
}
```
5\. Change the Value of `sub` from `wiener` to **administrator** and Copy the JWT String (Modified Cookie)

6\. Go to Lab’s page →Click on Cookie Editor → Click on the Session cookie →Paste the string that we copied → Click Save

7\. Refresh the Page, Now you will be able to see the admin Panel

8\. Click on the Admin panel and click `delete Carlos` to Solve the Lab

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
