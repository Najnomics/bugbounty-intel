# Client-Side Lies

- **Source URL:** https://medium.com/@surveishtiyak/client-side-lies-hacking-the-logic-behind-portswiggers-business-flaw-lab-30da3638d0b3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822021705/https://medium.com/@surveishtiyak/client-side-lies-hacking-the-logic-behind-portswiggers-business-flaw-lab-30da3638d0b3
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10405 (id 10405)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Client-Side Lies: Hacking the Logic Behind PortSwigger’s Business Flaw Lab 🤯

Author: Ishtiyak Surve | stackingsup

Youtube:-[https://youtu.be/mdr0yM1MoBU?si=8Pe\_fSimDpeHSW-X](https://youtu.be/mdr0yM1MoBU?si=8Pe_fSimDpeHSW-X)

A **business logic flaw** is a weakness in how an app handles its rules or processes, letting attackers misuse the system in unexpected ways.

In this lab, the goal is to **buy a jacket for less than its actual price**. Specifically, I’m trying to exploit a bug in an online store to purchase the **“1337 (leet) jacket”**, which normally costs **$1337.00**, but get it for much cheaper.

# Steps of Exploitation:

First, I added the jacket to my cart and captured the request using Burp Suite /cart post request send to repeater.

Then, I modified the price from $1337.00 to $0.01.

After forwarding the request i got the response and referesh the page. As a result, I successfully purchased 1 jackets,priced at $1337.00, for $0.01.
