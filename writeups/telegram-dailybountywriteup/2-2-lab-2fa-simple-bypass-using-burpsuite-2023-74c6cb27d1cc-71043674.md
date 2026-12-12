# 2.2 Lab

- **Source URL:** https://cyberw1ng.medium.com/2-2-lab-2fa-simple-bypass-using-burpsuite-2023-74c6cb27d1cc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731001846/https://cyberw1ng.medium.com/2-2-lab-2fa-simple-bypass-using-burpsuite-2023-74c6cb27d1cc
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3698 (id 3698)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 2.2 Lab: 2FA simple bypass using Burpsuite— 2023

## This lab’s two-factor authentication can be bypassed. To solve the lab, access Carlos’s account page | Karthikeyan Nagaraj

# Bypassing two-factor authentication

## Description:

This lab’s two-factor authentication can be bypassed. You have already obtained a valid username and password, but do not have access to the user’s 2FA verification code. To solve the lab, access Carlos’s account page.

- Your credentials: `wiener:peter`
- Victim’s credentials `carlos:montoya`

## Solution

1. Navigate to the login page and try to log in with your creds `carlos:montoya`. Now you are able to see the page is asking you to enter 4 digit Security code

2\. Just Click the My-Account Page to solve the Lab

3\. In the above video you can see that After Logging in to Carlos's account, it asks me for the security code. I checked the Client server and no code was received.

4\. Actually 2Factor Authentication has to allow any user activity or Privileged activities only after validating the Security code but, without Entering the code or validating the code the application lets me to access the Account Page.

If you would like to support me so that I could create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
