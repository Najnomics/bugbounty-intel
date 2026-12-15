# Mobile Number Verification Bypass CWE-840 Business Logic Error

- **Source URL:** https://medium.com/@VulnRAM/mobile-number-verification-bypass-cwe-840-business-logic-error-1cd80b0bced5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250322123632/https://medium.com/@VulnRAM/mobile-number-verification-bypass-cwe-840-business-logic-error-1cd80b0bced5?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9112 (id 9112)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mobile Number Verification Bypass CWE-840 Business Logic Error

**Hello everyone,**

Today, I will talk about a vulnerability I discovered in a private program . In summary, it is an Mobile Number Verification Bypass**.**

## **About Me:**

My name is Ramzey Elsayed Mohamed , and I am a cybersecurity professional specializing in penetration testing, bug hunting, and vulnerability research. I have extensive experience in identifying and reporting security flaws to enhance the safety of digital platforms.

# **## Summary Vulnerability ##**

## An attacker can bypass the mobile number verification process by manipulating the request payload sent to the example wep API. This allows an unverified user to appear as verified without completing the actual OTP or phone verification process.

# ##How I Found the Vulnerability##

During my exploration of the website, I found that I first create an account using an email. Then, when I enter the profile, I find a field to add and verify a phone number. I also found a word next to it that says:

**Account Verification**

**Mandatory Icon**

Account verification adds an extra layer of trust, allowing seamless integration with advanced developer tools.


Which made me interested in attempting to manipulate the verification process.

First, I tried to bypass email verification, but I found that it was working properly and could not be bypassed.

#Second, I attempted to bypass phone verification.

After thinking and observing the requests and what happens in the background

I noticed that there is a request Json being sent to the server when initiating the phone number verification. This request informs the server that the number “unverified”

After analyzing the request, reviewing all inputs, and attempting to verify them

Finallyyyyyyyyyy I figured it out!

The request was as follows:

```
"status":{"email":"unverified","phone":"unverified","account":"enabled"}}
```
Since we are verifying statusthe phone number So, I attempted to manipulate Change the status.phone value from “unverified” to “verified”:

"

To my surprise, I found that the request is processed on the client side rather than the server side.!!!!!

Do you think it gave me the expected response, indicating that the request was successfully processed?

**Of course, noooooooooooّ !!!!**

So, it came to my mind that the server response might be incorrect, but this could be a form of obfuscation.

So, I went back to the account details and found exactly what I expected — it had successfully processed the request.!!

**And the phone number was verified without OTP or a verification URL.**

# Now you think the loophole is acceptable and you took the bonus

# No, It duplicate ……………!!!!!!!!

# My Facebook account :

[https://www.facebook.com/profile.php?id=100035076459679](https://web.archive.org/web/20250322123632/https://www.facebook.com/profile.php?id=100035076459679)

# My linkedin :

[https://www.linkedin.com/in/ramzey-elsayed-mohamed-1a2126246/](https://web.archive.org/web/20250322123632/https://www.linkedin.com/in/ramzey-elsayed-mohamed-1a2126246/)
