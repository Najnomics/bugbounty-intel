# Cookie Parameter to XSS [Bounty Writeups -2]

- **Source URL:** https://thilakesh0079.medium.com/cookie-parameter-to-xss-bounty-writeups-2-7bff96e798c9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250506072828/https://thilakesh0079.medium.com/cookie-parameter-to-xss-bounty-writeups-2-7bff96e798c9
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/250 (id 250)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Cookie Parameter to XSS👾 \[Bounty Writeups -2\]

# **XSS is Dead!!! NaN…You don't get it.**

Hello everyone! This is my second XSS writeup followed by this [**one**](/hidden-parameter-to-xss-b0280433ce47). This blog will see how we can get the XSS using one of the cookie parameters. So let us start :)

I was testing a private program on HackerOne. This website had some pretty Good Features and One of them was posting your land details for lending and resale.

It is more likely that these kinds of features will contain bugs. My attention was immediately drawn to this feature, so I started testing it right away.

There are several bugs there, including IDOR, and CSRF, and I have not been able to exploit any of them as the code properly validates every single endpoint with an authentication token and a CSRF token. No bypass worked either.

while checking, I was giving invalid inputs in the URL to check any error handling issues, it will redirect the 404 page. In that also no input parameters so I left that one behind and moved on.

After two days of testing the application by many approaches, got nothing.

Checking the 404 page again, I noticed that there are many cookie parameters going on the request. I have found out that the “anonymous\_id” cookie parameter value was reflected on the application page.

I just tried injecting payload by closing the script tag and giving the basic XSS payload then Boom😎

Woolaaaa….got a pop-up finally..!!

## Remediation:

1. Input should be validated as strictly as possible on arrival, given the kind of content that it is expected to contain.
2. User input should be HTML-encoded at any point where it is copied into application responses. All HTML metacharacters, including \< > “ ‘ and =, should be replaced with the corresponding HTML entities (\< > etc).

## Tips:

Never forget to test all input fields, cookies, headers etc., on any website, no matter how small it was.

That’s it. See you in the next write-up.

Connect me on [**LinkedIn**](https://www.linkedin.com/in/thilakesh-m-54a162171/) or **Twitter**

*Timeline*

*22:08*, 12 Sep 2022: *Reported the bug*

04:00, 13 Sep 2022: Trigged
