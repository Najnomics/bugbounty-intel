# Response Manipulation

- **Source URL:** https://medium.com/@Y0S3TREX/response-manipulation-the-hidden-path-to-account-takeover-1f009bb5a676?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905091716/https://medium.com/@Y0S3TREX/response-manipulation-the-hidden-path-to-account-takeover-1f009bb5a676
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10001 (id 10001)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Response Manipulation: The Hidden Path to Account Takeover

*السلام عليكم ورحمه الله وبركاته*


*Welcome Back Hacker’s, I’m Yousef (***A0X-Y0S3TRX***)*

**Today, we will talk about a scenario I encountered on a website, and through the vulnerability, I was able to achieve full account takeover. I will explain in detail and how I conduct my own testing.**


*— — — — — — — — — — — — — — — — — -Let’s go — — — — — — — — — — — — — — — —*

*The first thing I did was understanding how the website works.*

### **I tested many vulnerabilities on the login and signup pages,
 such as XSS, Open Redirect, SQL Injection, SSTI,
 and several other attempts, but without success.**

### I also tested creating [**multiple accounts**](/@Y0S3TREX/multiple-account-creation-with-same-email-81acb37aca96) **with one email**.

- While testing this vulnerability, I noticed that the email uses the old code without it being expired.

- But I did not settle for this. I chose to reach the maximum scenario and the highest possible risk in this idea

So I started thinking, does the server verify the response status if I perform response manipulation?


*Then I started thinking about achieving ATO through response manipulation.*

*I made normal requests and saved the correct response to start testing with it*

**Response Manipulation** is a security vulnerability that occurs when an attacker is able to intercept, modify, or forge server responses during the communication between the client and the server.

In a secure system, the server is responsible for validating requests and generating responses that the client cannot control or alter.

## Step’s To Hack :

**1- I performed a “Send Login Code to Email” request to my email**

**2- Then I removed the verification code and changed it to null or 000000 and do intercept for request**

**3- then modified the status of the response from 400 to 200 OK**

note : And now, from the previous responses that I was testing on the website, I saved a response related to a successful login process.


**4- After that, I changed the email in the response to the target user’s email and sent the modified response**

### As a result, I was able to log in to the user’s account

### ***And now, I achieved ATO and full control over the victim’s account.***

## Vulnerability Impact and Risk: **critical**

- **Full Account Takeover** without any user interaction.
- **Violation of user privacy** and access to sensitive personal data.
- Potential abuse of victim accounts for further malicious activities.
- Possible privilege escalation if the compromised account has higher permissions.

**About Me : https://linktr.ee/Y0S3TREX**


إن أحسنت فمن الله، وإن أسأت فمن نفسي والشيطان

السلام عليكم ورحمه الله وبركاته
