# Find Open Redirect in Just 2 min - $1000

- **Source URL:** https://medium.com/@mdnafeed3/find-open-redirect-in-just-2-min-1000-c527bb3e65fb?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501122007/https://medium.com/@mdnafeed3/find-open-redirect-in-just-2-min-1000-c527bb3e65fb
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7701 (id 7701)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

*Hello everyone! I’m Mohammed Nafeed, also known as “h4cker nafeed.” Today, I’m excited to share a recent bug hunting adventure where I uncovered an open redirect vulnerability. This story dives into my process, the challenges, and how persistence paid off. So, let’s jump in!*

*The Start of the Hunt:*

*It was a Monday morning, and I kicked off the week by diving into Bugcrowd, where I initially found a sensitive data exposure bug. I submitted a report, but they marked it as “not reproducible.” Determined, I provided a more detailed report, hoping for a re-evaluation. After wrapping that up, I decided to switch gears to a new program: a cryptocurrency bug bounty where successful submissions could earn Bitcoin rewards. Intrigued, I decided to give it a shot, keeping the company name as Example.com.*

*Scoping Out the Program:*

*I spent some time reading through Example.com’s scope and out-of-scope details. They had some interesting areas marked for testing, and once I got a clear picture of what was allowed, I started my hunt. For me, the first step is always enumerating subdomains and testing the main domain— even though main domains tend to be highly secure. I aim to uncover what might seem impossible!*

*Discovering the Sign-In URL:*

*Eventually, I came to the sign-in page and created a test account. While logging in, I noticed the URL had a parameter that looked like this:*

*\`\`*

[*https://www.example.com/sign-in?redirect=%2Fc%2Faccount-settings%2Fsecurity*](https://www.example.com/sign-in?redirect=%2Fc%2Faccount-settings%2Fsecurity)

*\`\`\`*
