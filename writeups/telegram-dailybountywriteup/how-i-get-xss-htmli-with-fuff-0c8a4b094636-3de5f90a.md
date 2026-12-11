# How i get XSS & HTMLi with FUFF

- **Source URL:** https://kiraadx.medium.com/how-i-get-xss-htmli-with-fuff-0c8a4b094636?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240804020655/https://kiraadx.medium.com/how-i-get-xss-htmli-with-fuff-0c8a4b094636
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6278 (id 6278)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hey Guys, I hope you are doing well.

**Description**

This is a small story about one of my findings :)!!

**So let’s Start**, First the target is external (Google Dorking) let’s call it: `target.com`

1\. i do a FUZZING on one of main domain and i get two files (1.txt) (123.txt)

2\. go to check this files and i get just white screen with 1 & 123 on screen 

3. i try to write anything before /1.txt

the url will be like this: https://target\[.\]com/test/1.txt and i get test will print on screen.

4\. so i try to put XSS & HTMLi payload simple and i got HTMLi & XSS:

the url will be like this: https://target\[.\]com/PAYLOAD/1.txt

and i Got HTMLi

AND i Got XSS
