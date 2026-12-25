# Finding a easy bug to get a easy $$$

- **Source URL:** https://medium.com/@loyalonlytoday/finding-a-easy-bug-to-get-a-easy-f008b2b25f73?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240923143206/https://medium.com/@loyalonlytoday/finding-a-easy-bug-to-get-a-easy-f008b2b25f73
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7318 (id 7318)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Finding a easy bug to get a easy $$$

2 min read3 days ago

bugname: intercom chatbot leakage

So lets see how to find this..

when you see this type of icon in any your target website

you can see in the wappalyzer

open that chatbot and chat some thing

example :below image

after close the chat and open new tab in incognito mode

open that page in incognito mode

after load that page

open dev tools console

allow pasting (if your console not enabled pasting)

Intercom(‘boot’, { email: ‘[email123@gmail.com](mailto:xyz@victim.com)’ });
