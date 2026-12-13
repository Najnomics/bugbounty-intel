# Bug Bounty Journey — Valid Report Part 7

- **Source URL:** https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-7-02f45eefea7e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260717011750/https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-7-02f45eefea7e
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10036 (id 10036)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Journey — Valid Report Part 7

In this journey, I will share my experience with a valid report I submitted. This will be a series until I discover new vulnerabilities. 😊

Let’s begin!

I always check Wayback history to find sensitive paths or potentially important endpoints.

This time, I selected a target that had a public Bug Bounty Program on HackerOne — a popular one again.

After picking the target, I ran a basic Shodan query to see what we might discover.

My Shodan query:

`ssl.cert.subject.cn:mytarget.com http.status:200`
After running the query, I found some subdomains and IP addresses.

One subdomain caught my attention because it contained the word “api”:

`****api.mytarget.com`
I choosed basic fun with dirsearch on the other hand I run waybackurls tools to see histroy endpoint in the past.

`python3 dirsearch.py -e conf,config,bak,backup,swp,old,db,sql,asp,aspx,aspx~,asp~,py,py~,rb,rb~,php,php~,bak,bkp,cache,cgi,conf,csv,html,inc,jar,js,json,jsp,jsp~,lock,log,rar,old,sql,sql.gz,sql.zip,sql.tar.gz,sql~,swp,swp~,tar,tar.bz2,tar.gz,txt,wadl,zip,log,xml,js,json -u http://****api.mytarget.com/ - skip-on-status 429`
Dirsearch didn’t return anything interesting.

So I moved on and started analyzing the Wayback Machine archive output.

One specific endpoint caught my attention:

`***api.mytarget.com/profile/checkoutdata`
When I visited the endpoint live, it returned exactly what I expected:

{“code”:”401",”message”:”Authorization has been denied for this request”}}


However, when I checked this endpoint on Wayback Machine, I found 41 snapshots.

I went through them one by one…

To my surprise, one of the snapshots returned user PII data, including:

- App User ID
- Email Address
- Date of Birth

Some values were duplicates, but after analysis I found 35 unique users whose PII was exposed.

## 🗓 Timeline

- **2025–06–22** — Submitted the report
- **2025–06–24** — Triaged
- **2025–06–24** — Accepted (Medium severity) and rewarded $$$ !

📚 Lessons Learned

Nothing new this time — I just trusted my experience.

Because I always check API endpoints like this.
