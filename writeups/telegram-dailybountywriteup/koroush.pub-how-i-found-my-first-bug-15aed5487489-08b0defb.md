# how I found my first bug.

- **Source URL:** https://medium.com/@koroush.pub/how-i-found-my-first-bug-15aed5487489?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221226190620/https://medium.com/@koroush.pub/how-i-found-my-first-bug-15aed5487489
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1181 (id 1181)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# how I found my first bug.

Greetings everyone, I’m Koroush (aka whiteOwl).

this is a quick write-up about how was able to find my first bug with google dorking methods and nuclei vulnerability scanner. after checking many tweets about nuclei recently,I decided to install it and play around with it.

if you don’t know about nuclei it is a customizable vulnerability scanner based on YAML.this utility is used to send requests across targets based on a template or workflows (bundle of templates). you can check my summary notes on GitHub or my description in the previous article about it too:

[https://github.com/WhiteOwl-Pub/nuclei-notes](https://github.com/WhiteOwl-Pub/nuclei-notes)

after checking several YouTube videos and articles about nuclei I decided to test it on real sites.

I use google dorks to test WordPress sites with parameters like:

```
inurl:"wordpress.bak" site:.eu
inurl:"/wp-json/wp/v2/users/"
intitle:"index of" intext:"Includes wordpress"
inurl:"/wp-json/" -wordpress
```
checking the responses and decided to scan them with nuclei or not. after 5 or 6 tries I found a government news site that interest me.I checked it with nuclei and this site blocked my IP. I waited about 10 minutes and I checked the site again and notice that my IP had access again ,so this site has some sort of firewall (WAF),and I must find a way to bypass it. I played around with limit rate options to see if I can bypass this firewall ,after some time I set the right options and the website did not detect scanner requests. it takes some time for the nuclei scan complete but the results this wonderful tool achieved were worth it!

`nuclei -u https://example.com -w workflows/wordpress-workflow.yaml -t file -t exposures -retries 2 -c 2 -rl 2`
this site has several critical vulnerabilities like XSS, user exposure, information disclosure, misconfiguration found just by running this command!

I checked other parts of the site manually with burp-suit and used other tools like wpscan,sqlmap,dirsearch,katana and … too .and found some log files and other file with sensitive information in it.so I decided it was enough and it was time to report my bugs.

I emailed them but I didn’t get any response ,I sent a message through their social media to inform them and sadly I didn’t get any answer yet. after two weeks of waiting, I checked the site again and contacted them again with no response. they add news every day on their site but they didn’t care about site security. so I let it go,(if they answer I will update my article)and yes! this is the story of the first bug I found!
