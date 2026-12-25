# Getting all ips from Shodan easy

- **Source URL:** https://medium.com/@sangamahesh650/getting-all-ips-from-shodan-easy-400706799e53?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817124621/https://medium.com/@sangamahesh650/getting-all-ips-from-shodan-easy-400706799e53
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6956 (id 6956)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
4 days ago

Getting all ips from Shodan

first search which domain you want

ssl:example.com

hostname:example.com

after click on more button like shown in below image

there you can see like this

select there for ip’s

after right on and open viewpagesource and copy it

to copy ctrl+a and ctrl+c

paste that code in a .txt file like shown in below image

after use this commad to grep only ips

**grep ‘\<strong>’ freshworksip.txt | cut -d ‘>’ -f 4 | cut -d ‘\<’ -f 1**

thankyou

JAISHREERAM
