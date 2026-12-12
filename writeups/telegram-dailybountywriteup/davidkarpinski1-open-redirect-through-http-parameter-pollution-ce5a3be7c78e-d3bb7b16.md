# open redirect through http parameter pollution ce5a3be7c78e

- **Source URL:** https://medium.com/@davidkarpinski1/open-redirect-through-http-parameter-pollution-ce5a3be7c78e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240524144653/https://medium.com/@davidkarpinski1/open-redirect-through-http-parameter-pollution-ce5a3be7c78e
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6196 (id 6196)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open-Redirect Through HTTP Parameter Pollution

Hello guys, what’s up?

At the request of my friend [Saigo](https://medium.com/u/902d8882f217?source=post_page-----ce5a3be7c78e--------------------------------), I am writing this writeup, of an Open-Redirect that I reported on a long time ago, although it was not considered to have any real-life impact.

*If you don’t have an Open-Redirect background and want more educational material, I recommend this one, demonstrated in the OWASP Juice-Shop.*


# Finding the Bug

As I explained in my previous [article about Open-Redirect](https://systemweakness.com/open-redirects-uncovered-real-world-bypass-techniques-revealed-7b7422f02049), let’s dive straight into the practice. I had a target, which we’ll refer to as `redacted.com`. I noticed that an absolute URL was being passed to the `next` parameter in the login URL:

`https://redacted.com/login.php?next=https://redacted.com/account.php`
Initially, I tried changing the `next` parameter to `http://evil.com`, but this didn't work. So, I decided to test for [HTTP Parameter Pollution](https://www.acunetix.com/blog/whitepaper-http-parameter-pollution/). Since the site was built in PHP, the last occurrence of a parameter usually takes precedence. The final URL I crafted was:

`https://redacted.com/login.php?next=https://redacted.com/account.php?next=http://evil.com`
After logging in, I was successfully redirected to [http://evil.com](http://evil.com./)

Thanks!
