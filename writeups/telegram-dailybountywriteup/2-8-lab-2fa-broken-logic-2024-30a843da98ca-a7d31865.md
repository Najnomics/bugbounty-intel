# 2.8 Lab

- **Source URL:** https://cyberw1ng.medium.com/2-8-lab-2fa-broken-logic-2024-30a843da98ca?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002212/https://cyberw1ng.medium.com/2-8-lab-2fa-broken-logic-2024-30a843da98ca
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4928 (id 4928)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 2.8 Lab: 2FA broken logic | 2024

## This lab’s two-factor authentication is vulnerable due to its flawed logic. To solve the lab, access Carlos’s account page. You also have access to the email server to receive your 2FA verification code | Karthikeyan Nagaraj

2 min readJan 6, 2024

# Description

This lab’s two-factor authentication is vulnerable due to its flawed logic. To solve the lab, access Carlos’s account page.

- Your credentials: `wiener:peter`
- Victim’s username: `carlos`

You also have access to the email server to receive your 2FA verification code.

# Solution

1. Capture the Login Request with the Credentials `wiener:peter` and send it to the repeater
2. Send the request and observe the response.
3. Now send the same request, but change the value of verify to `carlos`
4. Now go to the browser, type any 4-digit number for the MFA code, and capture the request
5. Send it to Intruder, set the Attack type as sniper attack, change the value of verify to `carlos`
6. Add the `mfa-code` as payload position
7. Navigate to the Payloads tab, set the payload list as Number
8. Set the From value as 0 and To value as 1000 (If not working use 9999), step value as 1
9. Set min integer digits to 4 and max integer digits to 4 and start the attack.
10. You’ll now able to see a 302 response, right click and click Open response in the Browser
11. Copy and Paste the link into the browser
12. Click My-Account to solve the Lab

YouTube Channel for Cybersecurity Lab’s Poc and Write-ups

Telegram Channel for Free Ethical Hacking Dumps

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
