# HTML INJECTION LEADS TO OPEN REDIRECT

- **Source URL:** https://medium.com/@milanjain7906/html-injection-leads-to-open-redirect-1c68cd76b417?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221104172910/https://medium.com/@milanjain7906/html-injection-leads-to-open-redirect-1c68cd76b417
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/726 (id 726)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# HTML INJECTION LEADS TO OPEN REDIRECT

Hiii hacker scriptkiddie is back! So few days ago, I was hunting on the VPN programe. Let’s consider xyz.com, where I found HTML injection. Let’s go


# LET’S Start

When I went on xyz.com, I noticed that there was a sign-up page, so to test HTML injection, I put \<b>mm\</b> and filled out the sign-up page. Then I received mail from them. but my HTML payload does not execute.


But here’s one twist: After 10 minutes, I received one more email from their CEO (a welcome email). and I noticed that here my HTML injection payload was executed.


*But here, the impact is low. So I think you should make it more impactful. Then I see the website, there is an option to create a team and do discussion with other members of our team in one of Medium’s blogs (https://medium.com/@shellyshubh/how-I-Made-200-in-5-Minutes-by-Email-Injection-First-Bug-Bounty-b194ea6568b2) I read that how we can use HTML payload as an open redirect then I create a team and send some emails, then I go into the discussion part and put the payload.*

**\<a href=http://evil.com>sumit your report here \</a>**

and what’s going here, this executes “**sumit your report here,”** and when you click on “sumit your report here,” you will be redirected to evil.com.


after ssome time i got a response that they knew that website was vulnerable from html injection and marked it as duplicate,


Thanks for reading follow me for more :-)
