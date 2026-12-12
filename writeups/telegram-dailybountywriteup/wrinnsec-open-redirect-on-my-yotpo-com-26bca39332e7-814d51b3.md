# Open Redirect on my.yotpo.com

- **Source URL:** https://medium.com/@wrinnsec/open-redirect-on-my-yotpo-com-26bca39332e7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230311210012/https://medium.com/@wrinnsec/open-redirect-on-my-yotpo-com-26bca39332e7
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1857 (id 1857)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open Redirect on my.yotpo.com

This bug was found and this article’s original draft was written in February of 2022. Actually 1 year ago today. The bug was not reported until the 1st of January 2023.


While one of the less malicious website vulnerabilities, open redirect can still cause major disruptions, a hacker could use a open redirect vulnerability to help phish users of the affected brand or even site support and webmasters.

I have a habit of trying common web penetration techniques while using everyday sites, if I see something that sparks my interest, I give it a go. Most of the time nothing happens, but every once and a while I find something.

I found this link while just browsing yotpo’s website, I don’t remember exactly where.

As a penetration tester, the first thing that stuck out to me in this was the *?redirect=http .*I would not have been as alarmed if a local page was the redirect, like if the redirect was ***?redirect=/home*** but instead it redirected to an entire link.

So as an test, all we had to do was input our own link:

“[http://my.yotpo.com/landing\_page?redirect=https://medium.com](http://my.yotpo.com/landing_page?redirect=https://medium.com)”

and boom! We have our fully working open redirect.

At the time I wrote this article, Yotpo did not list any contact emails for security related inquiries, I decided it would be inefficient to try and email a company of this size about a bug of this size. On the 1st of january 2023 I reported the bug in an email to [privacy@yotpo.com](mailto:privacy@yotpo.com).

For the month of january, the bug wasn’t patched. After this, I honestly didn’t expect it to ever be fixed, I checked to see if it was fixed on 2–28–2023 and I found that the bug was fixed, but I never got an email back :(

Thanks for reading! I hope to publish some more recent work soon.
