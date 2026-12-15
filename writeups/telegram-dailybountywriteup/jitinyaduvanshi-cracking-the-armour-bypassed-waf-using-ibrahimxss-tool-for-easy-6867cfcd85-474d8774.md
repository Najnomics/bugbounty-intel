# Cracking the Armour

- **Source URL:** https://medium.com/@jitinyaduvanshi/cracking-the-armour-bypassed-waf-using-ibrahimxss-tool-for-easy-6867cfcd850b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240816235935/https://medium.com/@jitinyaduvanshi/cracking-the-armour-bypassed-waf-using-ibrahimxss-tool-for-easy-6867cfcd850b?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6988 (id 6988)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Cracking the Armour: Bypassed WAF using Ibrahimxss Tool for easy 💰

I was browsing the internet when I stumbled upon (redacted.com), a seemingly innocuous site with a reputation for being secure. But, I couldn’t resist the urge to test its defenses.

**\_The Thrill of the Hunt\_**

I began my reconnaissance mission, using top-notch tools like Wappalyzer and BuiltWith to gather intel on (redacted.com’s) tech stack.

I found that the website is using php. Immediately i passed the redacted.com to waybackurls. I found various parameters but i chose the searching for the perfect entry point. And then, I spotted it — a juicy input field just begging to be exploited.

`https://www.redacted.com/product-category-quick.php?id=123`
**\_The Payload Strikes\_**

I tried with a series of payloads just to met with silence as Cloudflare keeps blocking me.

**\_The Secret Potion\_**

Then i add the endpoint to the test.txt file to feed the Ibrahimxss Tool basic subscription (Thanks to [#IbrahimXSS](https://web.archive.org/web/20240816235935/https://medium.com/u/1ab1884eea22?source=post_page-----6867cfcd850b--------------------------------) for this amazing tool) and it deliver’s what i expected it to do. The following payload works.

`xyz';"/></textarea><Img Src=OnXSS OnError=prompt(document.cookie)>`
**\_The Disclosure\_**

With my findings in hand, I reached out to \[redacted.com\]’s security team, detailing the vulnerability and providing a clear path to reproduction.

**\_The Prize\_**

Their response was swift and decisive, patching the vulnerability and rewarding my efforts with a generous bug bounty.

**\_The Takeaway\_**

Small investment can make big returns. 💵
