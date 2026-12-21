# Three Bugs, One Search

- **Source URL:** https://medium.com/@drhatab/three-bugs-one-search-discovering-security-flaws-with-burp-00aeba9fedcf?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260602104259/https://medium.com/@drhatab/three-bugs-one-search-discovering-security-flaws-with-burp-00aeba9fedcf
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10070 (id 10070)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Three Bugs, One Search: Discovering Security Flaws with Burp

Hello folks,

In this write-up, I’m sharing how Burp Suite’s search feature helped me uncover three exciting vulnerabilities, Let’s get started!

### Bug 1: Unauthorized Data Leak via Cache Deception

While exploring a target, I tested its functionality by filling out forms and adding data to the fields. Then, I used burp’s search feature to look for my email \[hatab@domain.tld\] in the responses. To my surprise, I found my email exposed in a GraphQL response.

Here’s the request I was working with:

`GET /graphql?query=query+accountChipQuery%7Bcustomer%7Bid+firstname+lastname+email+__typename%7D%7D&operationName=accountChipQuery&variables=%7B%7D`
I noticed the response was marked as a cache miss, which caught my attention.

I appended /.js to the URL, sent the request, and copied the modified URL. When I opened it in a private browser tab, the sensitive customer data — names and email addresses — was still accessible without authentication. This was a clear case of unauthorized access to sensitive information due to cache deception vulnerability

I reported the bug, but unfortunately, it was marked as a duplicate. Still a hit, Right?

### Bug 2: PII Leak

Using the same technique, I looked for my email again and found an endpoint leaking the data of my email, Is it actually a data leak? I tested another account and yes the same data was exposed in the response, I reported it to an external program as a medium severity as the data not that sensitive, and I’m waiting for their response.

After further investigation, I found that the reset password link was something like :

what???? the UserName in the link matched the one in the response !!

a dopamine rush!

this could be a 0 click ATO, time to test the theory.

I replaced the username of the account a with the account b, and ……

the link is invalid!! so Nonce parameter is a thing, I requested a new reset password to test if there is a pattern of this parameter, but no luck, of course brute forcing here is not practical, so I moved on.

### Bug 3: Converting Private Channels to Public

On a target similar to slack, you can convert public channel to private but not vice versa.

As part of my usual approach I click every button, fill every field.

I created a new public channel and found a parameter in the request body:

*{“privacy”:”O”}*

so I searched in burp about this “***privacy***”, found ***{“privacy”:”P”}*** which corresponded to a private channel.

changing the ***P to O*** in the request I was able to convert private to public, a clear BAC, I guess.

reported this immediately and still waiting for the response.

### No Burp pro? No problem

the thing is burp’s search feature is premium, BUT if you don’t have burp pro, you can install the *Logger++*

it makes you able to search through your request history for free, give it a try

That’s it for today, I hope you enjoy the reading

till next time, happy hunting!
