# Success in bug bounty hunting isn’t just about the tools you…

- **Source URL:** https://medium.com/@arghasarkar9551/how-i-earned-a-hall-of-fame-from-nasa-success-in-bug-bounty-hunting-isnt-just-about-the-tools-you-5716973ec9fe?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260509091442/https://medium.com/@arghasarkar9551/how-i-earned-a-hall-of-fame-from-nasa-success-in-bug-bounty-hunting-isnt-just-about-the-tools-you-5716973ec9fe
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13444 (id 13444)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
How I Earned a Hall of Fame from NASA

Success in bug bounty hunting isn’t just about the tools you use; it’s about the mindset of a lifelong learner. After years of attending classes and absorbing unique methodologies from researchers across the globe, I finally saw my hard work culminate in a career-defining moment: Securing NASA.

The Reconnaissance Phase

Every great hunt begins with understanding the scope. I started by analyzing the NASA program on Bugcrowd. While many hunters stick to the obvious web surfaces, I decided to pivot toward their API infrastructure.

Initially, the standard API endpoints I encountered felt like dead ends—nothing "juicy" or immediately impactful. However, I knew from my training that the best vulnerabilities are often hidden in plain sight, tucked away in the details that most people skip.

Deep Diving into Documentation

I moved away from automated scanners and opened Postman. I spent hours reading through the API documentation, looking for how data was structured and transferred. That’s when a specific endpoint caught my eye.

The structure looked something like this:

www.nasa.gov/api/v1/data?from=\[VALUE\]&to=\[VALUE\]

The Discovery: Broken Access Control

By manipulating the from and to parameters, I realized the endpoint was not just accessible, but it lacked the necessary authorization checks. I was able to fetch significantly more information than a standard user should ever see.

It wasn’t a "flashy" exploit, but it was a critical oversight in data exposure. I documented the impact, submitted the report, and it was triaged almost immediately.

The Reward: Patience and Recognition

Bug bounty hunting is as much about patience as it is about technical skill. After three months of waiting, I received the news: my report was accepted. I was officially inducted into the NASA Hall of Fame and received a formal Letter of Recognition.
