# open redirect using homographs

- **Source URL:** https://medium.com/@eyaalgabay/open-redirect-using-homographs-ab2c21513b45?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240225112021/https://medium.com/@eyaalgabay/open-redirect-using-homographs-ab2c21513b45
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5287 (id 5287)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# open redirect using homographs

hi everyone :)

This is my first writeup so be easy on me 😉

There are a lot of people talking about the vulnerabilities that they found, but i feel like no one publish 100% of the hacking content that i like. so i decided to share a bit about vulnerabilities and ideas that i found.

This story is about open redirect and homograph attacks.

bug bounty was hard for me so i was looking about automate my bug bounty using tools that i create. one way was to take below locations, add the payload and check if url was redirected.

/{payload}

?next=

?url=

?target=

?rurl=

?dest=

?destination=

?redir=

redirect\_uri=

?redirect\_url=

?redirect=

/redirect/

The payload wordlist i used:

WELL!!! VULNERABILITY FOUND!!!

I cant show the real website so i will call it “website.com”

payload:

https://www.website.com///%5cⓁ𝐨𝗰𝐀𝕝ⅆ𝓸ⓜₐℹⓃ｡Ｐⓦ

the website got redirect to “localdomain.pw”

BUT WHY???

After some fuzzing i could see that the website is redirecting to anything after the “///”. but when i enter a character such as dot i get 403 error back.

well it looks like we just have a blacklist of charecters and we bypassed it using homograph charecters.

But that doesnt explain yet why that work.

The reson that it worked is because in some backeds, the backed see a charecter such as Å and say i dont know this charecter but it looks like A so i gonna replace it with A insade. so we can write any charecters in homograph to bypass the waf or blacklists.

but wait! this is not the end. what if the website use waf to protect against other attacks such as xss or sqli. we may be able to bypass them too.

owasp write article about bypassing sqli using “Unicode Smuggling”

[https://owasp.org/www-pdf-archive/OWASP\_IL\_2007\_SQL\_Smuggling.pdf](https://owasp.org/www-pdf-archive/OWASP_IL_2007_SQL_Smuggling.pdf)

you may go to page 20 and see howthey did sql injection using homograph translation.

conclusion:

using homograph we may be able to bypass blacklist or waf.

as a result of waf/blacklist bypass we can create injection attacks or buisness attack or anything else you can achive if you are creative.
