# Bug Bounty Journey — Valid Report Part 8

- **Source URL:** https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-8-0edfa67082b2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260217104536/https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-8-0edfa67082b2
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10247 (id 10247)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Journey — Valid Report Part 8

In this journey, I will share my experience with a valid report I submitted. This will be a series until I discover new vulnerabilities. 😊

Let’s begin!

While I was reading some write-ups on Medium, I saw that some people were able to find sensitive files using nothing but basic Google dorks. That caught my attention. I also learned that if you submit a valid vulnerability report to the NASA VDP, you can receive an official Letter of Appreciation. I saw it — and I wanted it.

So I decided to test my luck on NASA’s VDP.

I ended up finding two PDF files.

One of them was labeled “internal only document”, and the other was marked “SBU (Sensitive But Unclassified)”.

To be honest, I expected my submission to come back as a duplicate.

But surprisingly, it was marked as valid. After the issue was resolved by NASA, I received my Letter of Appreciation around 90 days later.

It was accepted as a P3/Medium severity.

Dorks I Used for My Work on NASA:

```
site:*.example.com intext:"internal use only" filetype:pdf
site:*.example.com intext:"not for public release" filetype:pdf
site:*.example.com intext:"classified" filetype:pdf
intext:"confidential"
intext:"internal use only"
intext:"not for public release"
intext:"proprietary"
intext:"restricted"
intext:"do not distribute"
intext:"sensitive"
intext:"for official use only"
intext:"classified"
intext:"private and confidential"
intext:"company confidential"
intext:"unauthorized access prohibited"
intext:"draft - not for circulation"
intext:"employee handbook"
intext:"financial report"
intext:"strategy document"
intext:"internal memo"
intext:"sensitive but classified"
```
“This report has been resolved and the sensitive files have been removed by the relevant organization before this blog post was published.”

📚 Lessons Learned

If you want it — at least try for it.
