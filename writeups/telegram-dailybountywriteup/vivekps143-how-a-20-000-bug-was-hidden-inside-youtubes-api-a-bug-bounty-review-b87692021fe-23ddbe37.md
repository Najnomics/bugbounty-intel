# How a $20,000 Bug Was Hidden Inside YouTube’s API — A Bug Bounty Review

- **Source URL:** https://medium.com/@vivekps143/how-a-20-000-bug-was-hidden-inside-youtubes-api-a-bug-bounty-review-b87692021fef?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260327081339/https://medium.com/@vivekps143/how-a-20-000-bug-was-hidden-inside-youtubes-api-a-bug-bounty-review-b87692021fef
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13220 (id 13220)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How a $20,000 Bug Was Hidden Inside YouTube’s API — A Bug Bounty Review

Note: This is a review and narrative of a bug bounty write-up originally published by BruteCat. Full credit goes to the original researcher. Original article: [https://brutecat.com/articles/youtube-creator-emails](https://brutecat.com/articles/youtube-creator-emails)

Some bug bounty findings make you go “wow, that’s clever.” This one made me stop and re-read the entire chain three times. BruteCat’s disclosure — “Disclosing YouTube Creator Emails for a $20k Bounty” — is one of those rare write-ups where every step of the exploit chain is genuinely creative, and the final impact is surprisingly real.

Let me walk you through it.

## Step 1: Teaching Yourself the Shape of a Private API

The whole thing starts with a fascinating observation about how Google’s APIs handle malformed requests. BruteCat noticed that if you send a request to a YouTube API endpoint with the wrong parameter type, the server helpfully returns an error message that reveals the internal parameter name.

For example, if you pass an integer instead of a string for the browseId field, YouTube’s API returns: “Invalid value at ‘browse\_id’ (TYPE\_STRING), 1”. That single error message tells you the internal proto field name and type.
