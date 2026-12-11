# I found Open Redirect on US Government website

- **Source URL:** https://medium.com/@0xpedrop/i-found-open-redirect-on-us-government-website-60a2d1d1e049?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905082300/https://medium.com/@0xpedrop/i-found-open-redirect-on-us-government-website-60a2d1d1e049
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9551 (id 9551)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I found Open Redirect on US Government website

My name 0xPedrop, student and Security Researcher in my spare time

If you are new here, take a look at my other posts as they may help you in some way.

In this article I will report on a low/medium severity vulnerability on a US government website. But before anything else, we need to know what Open Redirect is.

## What is Open Redirect?

It is a vulnerability that, as the name suggests, allows an open redirection from the original website to a malicious website.

The correct approach would be to limit redirects to URLs controlled by the site. However, if this validation is not implemented properly, an attacker could insert dangerous external links that take the user to fake pages.

## Now let’s get to the bug

During the evening’s boredom, I decided to do something to cheer myself up and went looking for a vdp program to play with since it’s easier to find a bug. What would give me more fun than hacking on .gov?

I found a very dubious program, I recognized the target subdomain and then started fuzzing.

It didn’t take long, I was fuzzing an API route and straight away I found an open redirect.

`https://subd.redacted.com/api/redirect?account_id=1234&url=https://malicioussite.com`
The account\_id parameter has no validation, so any value entered will pass.

`account_id=1234`
Right after that comes the most interesting part: I tested parameters such as “next” and “target” and none of them allowed redirection. But when I entered the “url” parameter and any site as the value, the redirection was successful!

`url=https://malicioussite.com`
In fact, it is a bug in easy.

Now you might be wondering, “Okay, but what’s the danger in that?”

When clicking on the link that presents a trusted domain, the user is automatically redirected to a malicious website, in my poc I added Cross-site-scripting execution right after the redirection, which allowed me to execute javascript in the victim’s browser as soon as he arrived at my website.

I prepared the report, proof of concept and reported the vulnerability, and…

To no one’s surprise, triage considered it as N/A because they said the impact is minimal.

Ok, phishing using the .gov name is apparently allowed hahaha
