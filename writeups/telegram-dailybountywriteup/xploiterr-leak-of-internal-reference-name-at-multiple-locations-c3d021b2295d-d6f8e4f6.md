# Leak of Internal Reference Name at Multiple Locations.

- **Source URL:** https://medium.com/@xploiterr/leak-of-internal-reference-name-at-multiple-locations-c3d021b2295d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821170732/https://medium.com/@xploiterr/leak-of-internal-reference-name-at-multiple-locations-c3d021b2295d
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10366 (id 10366)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Leak of Internal Reference Name at Multiple Locations.

Hi Everyone,

So today I will be talking about the access control issue, lets say there is a website called xyz.com where they have MASTER account and we can create sub-account under that master account and assign a internal reference name to that sub-account.

This internal reference name should not be accessible or visible to the sub-account it can only be visible and accessible to the master account user’s.

During testing the application, I found that the sub-account user can sign the agreement, whatever the user signs the agreement it’s name is shown there, in this case instead of the name of the sub-account the internal reference is being used to show who signed the agreement.

So, I sent the first report for this and the team issued a fixed removing the internal reference name.

After that looking similarly at different locations, I found the leak of the internal reference name at different locations like in JSON response for the summary, Support Desk, invitation email, Plan change page, notification emails sent by organization for various advertisement, Downloading CSV file, etc.

The thing is I did was I go on reporting one after another and doing like this I have sent 11 reports to the team for the internal reference leak at different locations.

I will say when you find a issue and that get’s fixed try to see other parts of the application, different components like emails, support and all.

**As my mom used to give me example of how different roads can be taken to reach our house**.

Similar in this case different parts has been used like emails, support system to reach the leak of internal reference name.

Hope so you have enjoyed this :)

Many Thanks,
