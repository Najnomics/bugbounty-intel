# My First Critical Bug

- **Source URL:** https://infosecwriteups.com/my-first-critical-bug-exposing-3-5-lakh-pii-%EF%B8%8F-fbad616ddbea?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250515050701/https://infosecwriteups.com/my-first-critical-bug-exposing-3-5-lakh-pii-%EF%B8%8F-fbad616ddbea
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8175 (id 8175)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 💥 My First Critical Bug: Exposing 350K+ PII! 🛡️

**Hello Hackers, Today in this write-up I am going to tell you how accidently I discovered my very first critical bug which is disclosing 350k+ peoples PII details, database credentials, api\_keys, secret keys, router information etc. Let’s go**

**During my penetration testing journey, I have assigned a task to submit at least 10 bugs through openbugbounty platform. So I quickly message my best friend and mentor AbhirupKonwar bhaiya because he already reported 1000+ bugs to this platform and he suggest me to use automation and I got sparked nuclei tool. If you don’t know research about this tool it is amazing.**

**I quickly run this tool using very basic command:**

`nuclei -target https://example.com`  **Nuclei give me backup-files which is basically zip file which contains full source code of the website including database files and lots of things.**

**After looking each and every file I found following juicy information:**

**After seeing this all information I am going to report this bug but there are so many more information so I think let’s look at some more database files and when I found file filename.sql which contains all sql queries which are used in the website and also contains all the user data which are inserted into the database and when I look this data around I found 350k+ users data including their user\_id, full name, phone no, city, zip code, address, street\_name, last\_updated logs, and so many things.**

**Here in below photo I only show user\_id:**

**Then I quickly make a full report and submitted the company through openbugbounty platform. Now let’s see how company will handle the report 🤞.**

**Thank you for taking the time to read my journey into discovering this critical bug! I truly appreciate your support and enthusiasm for cybersecurity.**

**If you found this write-up insightful, don’t forget to give it some claps and follow me for more exciting content on bug hunting, vulnerabilities, and cybersecurity insights. Let’s stay connected and continue exploring the world of security together!**

**Stay curious, stay safe! 😊**

**My other write-ups you might find helpful:**
