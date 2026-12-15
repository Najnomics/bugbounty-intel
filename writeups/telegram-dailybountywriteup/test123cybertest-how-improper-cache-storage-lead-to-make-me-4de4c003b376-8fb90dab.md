# How Improper cache storage lead to Make me $$$

- **Source URL:** https://medium.com/@test123cybertest/how-improper-cache-storage-lead-to-make-me-4de4c003b376?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502233531/https://medium.com/@test123cybertest/how-improper-cache-storage-lead-to-make-me-4de4c003b376?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8463 (id 8463)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How Improper cache storage lead to Make me $$$

Hello guys this is Praveenarsh again , apologize for the delay blog .Am stuck with some corporate issues. Today am came with a unique and interesting bug which took as P4 and got 100$

I hope this title you may know “intercom messages leaked” even logged out . Yes you may be ,this is known .But the scenario is how it was leaked and where.

Lets take as redacted.com , as usual after analyzed the domain , i saw in wappalyzer that the target is using Intercom. The name “Intercom” remember this vulnerability, “[https://www.freedium.cfd/https://medium.com/@loyalonlytoday/finding-a-easy-bug-to-get-a-easy-f008b2b25f73](https://web.archive.org/web/20250502233531/https://www.freedium.cfd/https://medium.com/@loyalonlytoday/finding-a-easy-bug-to-get-a-easy-f008b2b25f73)” read the blog here to find , Thanks to “Sasikumar” [https://www.linkedin.com/in/sasi-kumar-357b68238/](https://web.archive.org/web/20250502233531/https://www.linkedin.com/in/sasi-kumar-357b68238/) for informing this .

Ok let me start the actual bug , There are two types of intercom chat services

1. You can see & chat messages without login or authentication
2. You only chat or see chats after logged in

In my scenario is 2, i only can chat or see chats after login , I went directly to the chat box and started chatting some like a sensitive. logout from the account , i could not see the chat box in the webpage. OK , I tried back button , it will went to user/account(logged in) but if i touch anything , it will ask for login(logged out) . My mind got twinkle here \*.

OK after logout , i went to the inspect the source page and doing analyze the local storage if there any cookie storing. Yes ……………………………………… I got one Parameter called “**Intercom.Intercom-state**” → “conversations”.

Under this parameter , I able to see some jwt tokens like eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwi+bmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV\_adQssw5c , after decode in ”jwt.io” I can see the entire chats which i chatted when logged in.

**Impact**:

Here the impact is , anyone can see the chat messages once they accessed the victim system or a cookie . After logout it was never “encapsulation the Intercom messages”. You can say that this is intercom services bug(Third party) No……………” Based on this report Intercom loads the chats after logged in , here the flaw is my target domain store the cache in the local storage.

After report this bug they responded and triaged with the pretty good bounty $$$.

Hope this blog make you inspiring for P4’s and connect with me in linked in “[https://www.linkedin.com/in/praveenkumar-praveenarsh-945636248/](https://web.archive.org/web/20250502233531/https://www.linkedin.com/in/praveenkumar-praveenarsh-945636248/)”

Thank You
