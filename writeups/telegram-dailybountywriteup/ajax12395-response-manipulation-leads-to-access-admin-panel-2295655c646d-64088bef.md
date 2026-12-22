# response manipulation leads to access admin panel

- **Source URL:** https://medium.com/@ajax12395/response-manipulation-leads-to-access-admin-panel-2295655c646d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250120210303/https://medium.com/@ajax12395/response-manipulation-leads-to-access-admin-panel-2295655c646d
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8538 (id 8538)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
While doing recon, I found a subdomain with a login page but no sign up option or anything just a login page.

# First Step: Fuzzing

I started with fuzzing to see if there were any hidden directories or parameters that could be useful (using ffuf and some wordlists), Unfortunately, I didn’t find anything useful during this step.

# Focus on the Login Page:

Since fuzzing didn’t lead anywhere, I shifted my focus to the login page itself. First thing I checked was whether there was rate-limiting on login attempts and there wasn’t.

# What Caught My Attention:

When I submitted some random credentials, I noticed the server response included -1. when i saw that the first thing came to my mind to change it to 1. and guess what it worked loll.

That’s it! hope u learnt smth new
