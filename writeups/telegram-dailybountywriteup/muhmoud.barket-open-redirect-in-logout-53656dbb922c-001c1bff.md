# Open redirect in logout

- **Source URL:** https://medium.com/@muhmoud.barket/open-redirect-in-logout-53656dbb922c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250221034329/https://medium.com/@muhmoud.barket/open-redirect-in-logout-53656dbb922c
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8847 (id 8847)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open redirect within logout

*In the name of Allah, Most Gracious, Most Merciful.*

Hi my name is Mahmoud (AKA [brbr0s](https://x.com/brbr0s))

I’ll explain how I got a simple open redirect with a bug-bounty program (BPP), but unfortunately as a duplicate, my time will come soon.

I’ll hide the site behind **example**

While testing `logout` function, I noticed `referer` parameter within logout url with [https://my.example.com](http://my.example.com)

After a few more attempts with different values, i got nothing.

Then I tested if the site only checked for the existence of its domain name, I set the value to be [https://myexample.com](http://my.example.com)`.`

it works as a new domain!!!

then I tried to merge “attacker” with the main-domain, to be [https://attackerexample.com](http://attackerwyze.com)

it also works

stopping at here may be satisfied for me as it’s a totally different domain, which can anyone register it

then I tested adding the attacker domain after **example.com** to be [https://my.example.com.evil.com](http://my.wyze.com.evil.com)

it works!! and redirect me to [https://my.example.com.evil.com/](http://my.wyze.com.evil.com/)

It’s the only use of this parameter in the logout endpoint, and I don’t get anything from XSS test, so I reported it as is.

# Tips:

1. Test if the site only checks for its domain existence.
2. append the attacker site after the whole site url.
