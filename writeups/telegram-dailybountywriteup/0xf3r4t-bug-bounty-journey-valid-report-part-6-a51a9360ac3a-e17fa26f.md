# Bug Bounty Journey — Valid Report Part 6

- **Source URL:** https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-6-a51a9360ac3a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906002221/https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-6-a51a9360ac3a
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9736 (id 9736)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Journey — Valid Report Part 6

In this journey, I will share my experience with a valid report I submitted. This will be a series until I discover new vulnerabilities. 😊

Let’s begin!

I always try to check public Postman repositories, because sometimes companies forget to remove sensitive data — like API keys, authorization codes, or other juicy stuff.

You can also use Google Dorks to find sensitive information, but I personally prefer searching in Postman — the results are better in my experience:

**site:postman.com intext:”yourtarget.com”**

While I was browsing a bug bounty platform, I decided to test a high-profile target that had been active on the platform since more than 5 years. It was a popular program, so I was curious.

I searched the target’s name(**target.com**) on Postman and started analyzing the results.

To my surprise, I found a **Client ID** and **Client Secret**!

I immediately tested them — and they worked. 🎯

Using these credentials, I was able to obtain an access token for a company account that I normally wouldn’t have access to as a regular user.

Thanks to the Postman repo and the company’s API documentation, I began testing the endpoints.

Unfortunately, the data returned was **dummy/test** data, not real user information. The credentials were tied to a **test account**.

However, I confirmed that I had full **CRUD** (Create, Read, Update, Delete) permissions on the test data **(Thanks to the public Postman repository and the scope value in the access token request, I noticed it included the write permission)**. So technically, I could modify the data within the test environment — but I didn’t make any changes, to avoid any potential damage. I made sure to mention this in my report.

The company validated my report.

Since it involved a test account and no real data exposure, the severity was determined as **Low**, but it was still accepted and rewarded. 💰

🗓 **Timeline**

. 2025–05–12 — **Submitted the report**

. 2025–05–15 — **Triaged**

. 2025–05–23 — **Accepted** (Low severity) and **rewarded** $$$ !

**Lessons Learned:**

I’ve tried checking public Postman repos before, and often didn’t find anything useful. But this time — it worked. So the takeaway is:

**Never stop trying. Even if a method doesn’t work most of the time.**
