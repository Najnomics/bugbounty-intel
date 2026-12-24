# My 2nd bounty

- **Source URL:** https://medium.com/@adebayosec/my-2nd-bounty-referer-based-access-control-response-manipulation-2ab7f54d083f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241008121224/https://medium.com/@adebayosec/my-2nd-bounty-referer-based-access-control-response-manipulation-2ab7f54d083f
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7489 (id 7489)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **My 2nd bounty : Referer-based access control + Response manipulation**

Hey there fellow hunters! Happy to share with you how I got my 2nd bounty worth $200, and with that being said, let’s get right to it.

The company is a tech company and the (previously) vulnerable asset is a subdomain of a domain owned by the company for its merchants basically; we will name this *sub.redacted.com.* The vulnerability, which is a BAC (Broken Access Control), existed in the email verification procedure. The process goes like this:

- User inputs his email and password for signup
- When successful, an e-mail is sent to his mail and he gets redirected to his portal. However, the merchant business registration restricted until email is verified
- When user clicks on the link sent to his mail, he gets verified and receives access to proceed with the merchant business registration.

**Referer-based access control** is when access-control decisions for a resource is solely based on the “**Referer**” HTTP header. That means the server only checks if the request’s Referer header contains the valid and expected link. This is mostly applied in email verification processes where a locked/restricted resource is directly served to the user as a result of redirection from the page that says (for example); “**Your account has been successfully verified**”.


I created two accounts to test this email verification; *attacker* and *victim-1* accounts. I completed the normal signup process for the *victim-1,* observing the flow of the process, then got a nudge to test for the referer header. I then created the *victim-2 account,* as the verification link for *victim-1* gets expired after the first use.

Now to exploit, I got the verification link for the mail of *victim-2* and in the *attacker* account session, I attempted to access the merchant business registration portal which we have already gotten while observing the process using *victim-1* account earlier.

This leads us to the 2nd half of the exploit; **response manipulation**. When we send the request with the interceptor switched on, we get a **HTTP/2 302 Found**, but as you can already guess, the response size was too large for a casual 302 redirection page.

I then changed the **302 Found** to **200 OK** and removed the Location header in the response, forwarded the response and got access to the merchant registration page.

I hope anyone reading this has been able to learn something new or refresh his memory. Remember to put God first, and to test everything. In hacking, no idea is stupid until it clearly fails. I wish you good-luck, and if you find a bug with this technique, I’d love to hear about it.
