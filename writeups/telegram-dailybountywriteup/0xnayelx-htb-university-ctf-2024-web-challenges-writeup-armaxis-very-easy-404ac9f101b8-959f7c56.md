# HTB University CTF 2024 Web challenges writeup

- **Source URL:** https://medium.com/@0xNayelx/htb-university-ctf-2024-web-challenges-writeup-armaxis-very-easy-404ac9f101b8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241216043347/https://medium.com/@0xNayelx/htb-university-ctf-2024-web-challenges-writeup-armaxis-very-easy-404ac9f101b8
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8191 (id 8191)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
بسم الله ❤️, اللهم علِّمنا ما ينفعنا، وانفعنا بما علَّمتَنا، وزدنا علماً

**Alexandria University: 0xNayel**

- **Event**: HTB University CTF 2024
- **Date**: (13-15), 12, 2024

# 📝 My Walkthrough:

## Steps to reproduce (Box idea) :

- Create account with `test@email.htb` .
- Use **reset passward** function on our account.
- In same function Exploit `IDOR` to takeover admin account.
- Review source code to find insecure function “**Makdown”.**
- match conditions in this function to get `RCE` to retrieve the **Flag.txt.**

# Details:

- Starting with create `test@email.htb` account to receive emails on it **(cause of CTF env. it allows to access only this email) .**
- Trying to test **reset Password** function, I could find there something interesting.

- I received the email successfully.
- lets try to break this function

- notice that admin account was exposed in source code! `admin@armaxis.htb`

- After intercept the request of submitting the reset-password code to change Password, I can clearly see the IDOR !

- **Exploit** is working and I can takeover the account successfully

- While Tring to escalate our finding to gain access or something better with admin account
- I have come across **markdown** function that caught my attention
- The use of `execSync` with unsanitized user input (`${url}`) makes the code vulnerable to **command injection**

- Its time to exploit.
- just create simple markdown image to match the condition to make `execSync` function executed:

```
![oxNayel](http:localhost)    //normal md
![oxNayel](http:localhost;ls) //our paylod to execute (ls)
```
- Finally you can achieve RCE which allow you to get the first web **flag**
