# How i breached the US federal goverment and found 10,000 plus classfied infomation

- **Source URL:** https://medium.com/@coffeeaddict_exe/how-i-breached-the-us-federal-goverment-and-found-10-000-plus-classfied-infomation-dfac687a8c44?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250307063946/https://medium.com/@coffeeaddict_exe/how-i-breached-the-us-federal-goverment-and-found-10-000-plus-classfied-infomation-dfac687a8c44
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8964 (id 8964)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How i breached the US federal goverment and found 10,000 plus classfied infomation

Greetings all

It’s been a while, and a lot has happened in the world — everything feels a little crazy, honestly! I’ve been meaning to write a post about this, but at the time, I didn’t fully grasp just how severe the issue I uncovered was. To clarify, this was 100% legal and part of a public bug bounty program launched by the Department of Justice. I can’t name the specific site or the department involved, as I don’t want to risk having the FBI knock on my door for violating terms of engagement.

If you’re a bug hunter and you’ve ever tested sites within the U.S. government or military, you know how often security can be lackluster. Some sites still accept simple credentials like “root:root” because they don’t expect anyone from the public to find them. These sites are buried under tens of thousands of subdomains, making them invisible in a simple Google or Firefox search.

But this wasn’t some obscure, hidden subdomain. This was a **major U.S. government website** focused on training federal employees to help victims of crime. I took a look at their mailing list and other internal pages, and they were listed alongside tech giants like Google. Plus, the site had been approved for **hundreds of millions in federal funding.**

# The Hack.

This incident occurred in 2023, but I never spoke out about it or published anything at the time due to concerns about the potential impact it might have on my future plans and career. I wasn’t sure how much backlash I would face for bringing attention to it.

The site had a login page for both users and admin/employees, and while it had some minor bugs in hidden areas, like XSS vulnerabilities, it seemed like a typical U.S. government site. A friend and I spent hours trying to identify flaws, testing for SSRF, RCE, CSRF, XXE, SQL injection, and other issues — but everything was well-secured. Even the ports were locked down. So, as a last-ditch effort, I used a simple brute force attack against the login page with Burp Suite — nothing fancy, just testing everything to see if I could rule out any possibilities and walk away knowing I’d given it my all.

To my shock, I successfully gained access. I was in disbelief at first, thinking there must have been a mistake, maybe Burp had manipulated the request code or something. But no, it was much simpler than that. The admin account had one of the most basic passwords you could imagine. When I logged in, there were no alarms, no two-factor authentication — nothing. I had full access to the site, which meant full access to every single user’s details — passwords, addresses, emails, phone numbers — and even the ability to delete accounts.

The user list, which included everything from regular users to high-privilege and admin accounts, went on for pages and pages. I could see highly sensitive information that, for legal reasons, I’m unable to share. I had access to the entire site and all the users’ data in the palm of my hand.

Immediately, I reported my findings, and the issue was fixed as quickly as possible, with my name added to the acknowledgment list for their efforts.

Later, in 2024, I revisited my findings and used ChatGPT to estimate the potential damages this department could have faced if the breach had been malicious.

**REDACTED** could result in **damages ranging from $1 million to $10 million USD or more**. Here’s a breakdown:

- **Legal, compliance, and regulatory fines**: $500,000 — $5 million
- **Crisis management and public relations**: $100,000 — $500,000
- **Forensic investigation and remediation**: $100,000 — $1 million
- **Lost business and reputation**: This is harder to quantify but could easily cost millions in lost funding or partnerships.
- **Cost of cybersecurity upgrades and long-term monitoring**: $100,000 — $500,000+

Given the critical role this site plays in supporting victims of crime in the U.S., its security failure is deeply concerning. The lack of adequate protection for user safety and admin accounts is a serious oversight, and in my view, it borders on being unlawful.

The U.S. government must take immediate action to ensure the security of its data. This issue doesn’t only affect government officials; everyday citizens are also at risk. The failure to properly protect this platform is not something that should be dismissed — it requires a thorough investigation and appropriate action.

Thank you for reading, and I apologize for the rant LOL.

- with ❤ from coffeeaddict :)
