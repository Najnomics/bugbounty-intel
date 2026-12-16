# Nahamsec’s Intro to Bug Bounty Labs

- **Source URL:** https://medium.com/@k4r7hx/nahamsecs-intro-to-bug-bounty-labs-your-setup-guide-145199ee948a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817003026/https://medium.com/@k4r7hx/nahamsecs-intro-to-bug-bounty-labs-your-setup-guide-145199ee948a
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6912 (id 6912)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Nahamsec’s Intro to Bug Bounty Labs: Your Setup Guide

Welcome! If you’re unsure how to install Nahamsec’s Intro to Bug Bounty Labs on Kali Linux locally, this setup guide will help you through the process.

Go to the link: [https://github.com/nahamsec/nahamsec.training](https://github.com/nahamsec/nahamsec.training)

1. Open your Kali Linux machine and then open your Kali Linux terminal
2. Type `apt-get update && apt-get upgrade -y`
3. Type git clone [https://github.com/nahamsec/nahamsec.training.git](https://github.com/nahamsec/nahamsec.training.git)
4. Install docker by typing this command: `apt install docker.io`
5. Type cd Downloads/nahamsec.training
6. Give permission to the specific folder by typing: `chmod +x *`
7. Type `docker build -t nahamsec .`
8. After that type `docker run -d -p 80:80 nahamsec`
9. Add the following entries to your /etc/hosts file:

127.0.0.1 naham.sec

127.0.0.1 [www.naham.sec](http://www.naham.sec/)

127.0.0.1 xss.naham.sec

127.0.0.1 xss1.naham.sec

127.0.0.1 xss2.naham.sec

127.0.0.1 xss3.naham.sec

127.0.0.1 xss4.naham.sec

127.0.0.1 or1.naham.sec

127.0.0.1 or2.naham.sec

127.0.0.1 csrf.naham.sec

127.0.0.1 idor.naham.sec

127.0.0.1 lfi.naham.sec

127.0.0.1 sqli.naham.sec

127.0.0.1 sqli2.naham.sec

127.0.0.1 ssrf.naham.sec

127.0.0.1 ssrf2.naham.sec

127.0.0.1 ssrf3.naham.sec

127.0.0.1 ssrf4.naham.sec

127.0.0.1 ssrf5.naham.sec

127.0.0.1 ssrf6.naham.sec

127.0.0.1 ssrf7.naham.sec

127.0.0.1 xxe.naham.sec

127.0.0.1 xxe2.naham.sec

127.0.0.1 upload.naham.sec

127.0.0.1 upload2.naham.sec

127.0.0.1 rce.naham.sec

127.0.0.1 rce2.naham.sec

127.0.0.1 rce3.naham.sec

10\. Now Go to [www.naham.sec](http://www.naham.sec/) and Now you successfully setup the Labs and Enjoy!

Thank you…

Follow me on X : [https://x.com/k4r7hx](https://x.com/k4r7hx)
