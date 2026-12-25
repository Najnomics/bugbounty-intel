# How I got my first valid bug on nasa

- **Source URL:** https://medium.com/@mrkimia097/how-i-got-my-first-valid-bug-on-nasa-bf5e95531f00?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817114858/https://medium.com/@mrkimia097/how-i-got-my-first-valid-bug-on-nasa-bf5e95531f00
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6846 (id 6846)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hello everyone its me kimia , a 18 year old average 12th student and a security researcher or you can say me a noob hacker from India .So lets get started buddies

I learned about hacking when i was in class 8th and mostly used to do wifi deauth using kali , installing rat ,spyware on my relatives phones but I started bug bounty from 2023 . At that time i got total 50+ na ,duplicates and some small rewards like companies services for free as appreciation till 2024 ,but the real game stared when i saw some friends of mine posted their nasa appreciation letter on their instagram story ,post and i felt why i should try on nasa also if i got the letter i can flex in front of my jee and neet aspirants friends that see i hacked nasa and i will be happy for that also .

First i cheked that they have \*nasa.gov in scope . So first enumerates all of their subdomains using subfinder

`subfinder -d nasa.gov -o subdomains.txt`
after that you can use httpx to find all alive domains but instead at 2 am i just randomly picked the [https://lance.modaps.eosdis.nasa.gov/](https://lance.modaps.eosdis.nasa.gov/) subdomain and using wappalyzer i saw that its using nginx as reverse proxies and before in a writeup i read about that :

“Reverse Proxy Setup: If Nginx is configured as a reverse proxy in front of an Apache server, it is possible to access the Apache server-status page through Nginx. In this case, you would need to ensure that the reverse proxy configuration in Nginx allows access to the Apache server’s status endpoint”

so without thinking about anything i just acccessed [https://lance.modaps.eosdis.nasa.gov/server-status](https://lance.modaps.eosdis.nasa.gov/server-status) and boom i saw its exposing /server-status.

Then i write a report and submitted it through bugcrowd at 3 am and i got my bug trigered at 1 pm after seeing the maill i was like i did it and it was also my first p4 which got accepted o bugcrowd. I got my appreciation letter after 10–11 days

so its all for today see you soon on my next writeup.

till you can contact me on

[https://www.instagram.com/kimia\_exe\_/](https://www.instagram.com/kimia_exe_/)

[https://www.linkedin.com/in/kimia-sadat-252b6a26a/](https://www.linkedin.com/in/kimia-sadat-252b6a26a/)

IF YOU WANT YOU CAN SUPPORT ME BY BUYING ME A COFFEE :)
