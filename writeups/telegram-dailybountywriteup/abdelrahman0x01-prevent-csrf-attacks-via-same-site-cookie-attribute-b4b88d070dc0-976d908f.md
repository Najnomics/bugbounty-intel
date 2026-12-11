# Prevent CSRF Attacks Via Same-Site cookie attribute

- **Source URL:** https://medium.com/@abdelrahman0x01/prevent-csrf-attacks-via-same-site-cookie-attribute-b4b88d070dc0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142701/https://medium.com/@abdelrahman0x01/prevent-csrf-attacks-via-same-site-cookie-attribute-b4b88d070dc0
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3601 (id 3601)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Prevent CSRF Attacks Via Same-Site cookie attribute

What is CSRF: Cross-Site Request Forgery (CSRF) is a type of attack that occurs when a malicious web site or program causes a user’s web browser to perform an unwanted action on a trusted site when the user is authenticated

## Prevention:

1- CSRF Token

2- Header validation

3- Same-site cookies

In this article we talk about **same-site** cookie attribute

What is same-site: SameSite is a browser security mechanism that determines when a website’s cookies are included in requests originating from other websites. As requests to perform sensitive actions typically require an authenticated session cookie, the appropriate SameSite restrictions may prevent an attacker from triggering these actions cross-site

You have a two option when establishing a same site cookie value Lax AND strict

`Set-Cookie: CookieName=CookieValue; SameSite=Lax;`

`Set-Cookie: CookieName=CookieValue; SameSite=Strict;`

## Lax vs Strict SameSite Cookies Attributes:

**The Strict**: value is a more aggressive form of cross-site request forgery prevention. With the SameSite=Strict value, the web browser prevents cookie data from being transferred during cross-domain requests in all instances

**The Lax**: value in SameSite is a more relaxed form of cross-site request protection. With this setting, your web browser will allow most cross-domain cookie-sharing so long as these originate from a top-level GET request

## Solution: Lab SameSite Lax bypass via method override in portswigger

## Analysis:

1- Go to the my account and enter the credentials wiener:peter provided by this site

2- Enter any email for testing and open burb proxy and intercept this request then click update email

3- transfer this request to the Repeater and analyze it

4- I noticed that there is no csrf-token in body or header so may be vulnerable to csrf if set samesite:none

5- But the website doesn’t explicitly specify any SameSite restrictions so the browser will use mostly by default Lax restriction

6- So go to bypass this restriction via change request method from POST method to GET method via Right-click on the request and choose change request method, then send the request

7- Observe that the request only allows POST request

8- Try overriding the method by adding \< \_method> parameter to the query string

9- Send the request and observe that it has been accepted by the server

10- Go to the exploit server and generate html/javascript POC

\<script> document.location = “https://YOUR-LAB-ID.web-security-academy.net/my-account/change-email?email=hacker@web-security-academy.net&\_method=POST"; \</script>

11- And click Store and deliver to the victim to solve the lab

Congratulations, you solved the lab!
