# My First Bug Bounty

- **Source URL:** https://medium.com/@ch1ta/my-first-bug-bounty-html-injection-got-me-250-419878fc528e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250825164336/https://medium.com/@ch1ta/my-first-bug-bounty-html-injection-got-me-250-419878fc528e
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10663 (id 10663)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My First Bug Bounty: HTML Injection Got me 250$

As a budding security researcher, I’m thrilled to share the story of my first-ever bug bounty! This experience taught me the importance of thorough testing, reporting responsibly, and being part of a safer internet community.

**🐛 The Vulnerability**During my exploration of Speakeasy, I discovered an HTML Injection issue in their email invitation system. Here’s how I found it:

**Steps to Reproduce:** Created a new Speakeasy account.

Entered \<u>bing.com\</u> as the First Name.

Created a workspace and sent an invite to a test email address.

The received email rendered \<u>bing.com\</u> as underlined HTML text.

**Impact:** The email content was not properly sanitized before sending.

This could lead to phishing attacks or misleading email templates.

**📩 Responsible Disclosure**I promptly reported this issue to the Speakeasy Security Team in line with their Vulnerability Disclosure Policy. Here’s the timeline:

July 31: Reported the bug with a screenshot.

August 1: Received confirmation and classification as a Low-Severity vulnerability.

August 7: Speakeasy confirmed the issue, offered a $250 bounty, and sent payout instructions.

Their professionalism and quick response made this a great first experience in bug bounty hunting.

**🏆 Takeaways from My First Bounty**Start Small — Even low-severity bugs matter. Security is about details.

Documentation Is Key — Screenshots, clear reproduction steps, and impact analysis help teams fix issues quickly.

Be Professional — Polite communication builds relationships with security teams.

Learn Constantly — This bug reminded me how crucial input sanitization is in every layer of a system.

**🚀 What’s Next?**This first $250 bounty is just the beginning of my journey in ethical hacking. I plan to:

Explore web application security in more depth.

Participate in more bug bounty programs.

Keep sharing my journey to inspire other beginners.

If you’re starting out in bug bounty hunting, remember: even small findings can make a difference!
