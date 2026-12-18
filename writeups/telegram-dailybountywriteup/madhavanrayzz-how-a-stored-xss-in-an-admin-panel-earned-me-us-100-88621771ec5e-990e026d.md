# How a Stored XSS in an Admin Panel Earned Me US$100

- **Source URL:** https://medium.com/@madhavanrayzz/how-a-stored-xss-in-an-admin-panel-earned-me-us-100-88621771ec5e
- **Fetched from:** https://medium.com/feed/@madhavanrayzz
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*The report started in an admin panel. The clearest evidence came from a JavaScript alert on the sign-in page.*

During a bug bounty assessment of target.com, I found that values entered in the administration panel could persist and later be interpreted as code. I documented the settings I tested, the requests recorded by my test server, and the browser behavior I observed. The security team validated the report and awarded **US$100**.

### Where the report started

I first looked at the company settings. The screenshot below shows the **Title** field where I entered a test value. This captures where the input went in. The browser evidence later in the article shows what happened when stored content was displayed.

I also tested the employee administration form. The highlighted fields show another area where the application accepted text that could later be displayed in the interface.

### What the logs told me

My test server recorded several incoming requests. One entry identified itself as a Slack link-preview bot, while others identified themselves as Chrome. That distinction mattered. A preview bot can fetch a URL without anyone opening the affected page, so a log entry alone tells me only that something made a request.

Follow-up testing produced additional entries. The expanded row shows the request method, response status, and user agent. I kept the logs as supporting evidence because they show the requests reached the test server. They don’t establish which user’s session was active.

### The browser showed what the logs couldn’t

In a follow-up test, a JavaScript alert appeared on the sign-in page. Seeing the dialog in the browser was the clearest evidence of script execution. The two settings screenshots show where I entered test values. The alert shows the visible effect I captured during testing.

### Why it mattered and what the team awarded

The security team pointed out that only a small group of administrators could access the affected panels. That limited who could introduce the input. The concern was that data entered by one admin could later be rendered for another user. The alert screenshot shows execution, but it doesn’t identify whose session was active.

The team accepted the report and awarded **US$100**. When they confirmed the reward, they said they believed the issue had already been fixed.
