# Shodan Dorking for Hackers

- **Source URL:** https://medium.com/@a0xtrojan/how-i-used-shodan-dork-to-discover-2-easy-bugs-cves-ecf6c56e7075?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260302130910/https://medium.com/@a0xtrojan/how-i-used-shodan-dork-to-discover-2-easy-bugs-cves-ecf6c56e7075
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9909 (id 9909)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Shodan Dorking for Hackers: Easy CVEs and How I Found Them**

بسم الله والصلاة والسلام على نبينا المجاهد الشهيد

Hello Hunters! I’m Abdelrahman (A0xtrojan), and I’m excited to share my write-up with you, found in a public program on **HackerOne**. So, without wasting time, let’s dive right in.

In the last days of my bug bounty journey i decided to learn new techniques for my recon process, so here what i I never learned it before? , yeah that’s shodan , for my luck i have good friend Suggested to me a great video for learning shdoan by the master of recon [Orwa Atyat](https://medium.com/u/7ab3832ef76d) , i will put the link at the end , so let’s continue

**The Setup**

In the first I prepared Shodan for search on the target domain IPs so used that dork :

`org:"target"`
And I got many and many numbers of Ips

Now to make it easier , i clicked **The blue word ‘More’**

and you must see that :

In **country** option change it to ‘http.title’ ==> that to see the http response above every IP ==> that make easy to detect important Ips :)

I was just curious about one of the results which is Apache Tomcat was recently released one day ago on this page you can check the date of each IP from here :

So it’s very juicy to put your hands on, so our target now is Apache Tomcat

came across an IP using the Apache Tomcat default page, and remembered that I read some writeups talks about Tomcat, but nothing works for me in this case

**Recon & Enumeration:**

While performing reconnaissance on the target, I identified that it was running Apache Tomcat. I proceeded to enumerate further and discovered the specific version in use. Based on the version, I found that it was potentially vulnerable to several known CVEs, including:

- **CVE-2017–12615** — A vulnerability that allows remote code execution via a specially crafted HTTP PUT request when the Tomcat server is running on Windows with the default configuration.
- **CVE-2017–5647** — A vulnerability related to the handling of serialized data, which may lead to security issues depending on the server’s configuration.

I began testing for possible exploitation vectors related to these CVEs

impact CVES

Observe: Apache Tomcat configuration reference documentation is accessible without authentication.

Information Disclosure: The exposed /docs/config/ path reveals how Tomcat is structured, aiding attackers in preparing exploits.

I submitted a reports on the vulnerability and triaged

🕵️♂️ Stay curious, stay ethical.

— @ GET /BountyOrDie
