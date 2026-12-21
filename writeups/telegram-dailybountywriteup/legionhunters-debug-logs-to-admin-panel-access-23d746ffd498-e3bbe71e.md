# Debug Logs to Admin Panel Access

- **Source URL:** https://medium.com/legionhunters/debug-logs-to-admin-panel-access-23d746ffd498?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905094621/https://medium.com/legionhunters/debug-logs-to-admin-panel-access-23d746ffd498
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9882 (id 9882)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Debug Logs to Admin Panel Access

It’s been a while, guys! Today, I’m gonna share how I got access to the admin panel in a private program.

After submitting a few valid bugs on Intigriti, I got some private invites. I picked a hotel booking program which had the fastest response time and good rewards.

After making a normal user account, I tried price tampering tests like adding negative room quantities, changing prices directly, and messing with payment gateway responses. But I didn’t find anything.

Then I started going through the JavaScript files and found an endpoint called “**d\_amt**” that was commented out on the client side. I added it to the final hotel booking submission request.

To my surprise, I got a discount equal to the value I added in that parameter. I reported the issue, but it turned out to be a “**duplicate**”.

While testing, I looked at the Burp Bounty Pro extension results and found a few API endpoints showing up on the debug logs page. I found one interesting endpoint that didn’t show up during fuzzing.

I added it to the API URL, and it asked me to log in with credentials.

I tried default credentials and fuzzed with a custom wordlist based on the target and also checked on the WhiteIntel website, but no luck. Finally, I captured the request, changed the method to GET and added the authorization header with a normal user JWT token. To my surprise, it gave me the complete users list.

After that I tried the OPTIONS method to see if the current request have allowed POST method. After sending the request, I found out that both POST and PUT were allowed. I could use POST, but I didn’t know the exact request body to add a user. So, I took the response body from the previous users-fetching request, changed the data to my own and sent it. The user was added successfully.

Then I logged in with the new credentials I created, and it redirected me to the dashboard.

I reported this one too, but it was marked as a duplicate.

*Support and Follow*


If you found this article insightful, please leave a clap and share your feedback in the comments. Follow me for more exciting findings and cybersecurity tips!

*Find me on Linkedin: @suryaarigela*


Thank you for your continued support. Keep clapping, commenting, and sharing your thoughts!
