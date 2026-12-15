# How I made 200$ in 5 minutes by email injection. First Bug Bounty

- **Source URL:** https://medium.com/@shellyshubh/how-i-made-200-in-5-minutes-by-email-injection-first-bug-bounty-b194ea6568b2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221211035441/https://medium.com/@shellyshubh/how-i-made-200-in-5-minutes-by-email-injection-first-bug-bounty-b194ea6568b2?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/373 (id 373)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I made 200$ in 5 minutes by email injection. First Bug Bounty

Recently I was hunting on a private program. It had very less functionality and just had its marketing site with admin and an API as its scope.

After trying login functionality I found a that it returned an error in an alert message with a URL ending like this ?toast=some\_text\_as\_toast.

So I immediately thought of an XSS but turns out that the input is sanitized.

Because of the limited functionality of the site, I was left with just one functionality which was “join private beta” button, Upon clicking it , you would have to input your name and email and after that receive an email from the company about the registration.

But then I remembered a writeup about email injection vulnerability and in the name entered this html payload

\<a href=”https://evil.com”>YOCLICKTHIS\</href>

After checking the inbox

the payload got executed and I immediately reported it, 4 days later it was triaged and after nearly a month got the bounty, They also gave me $50 bonus for the patience :) So I got $200 as the bounty

Thank you for reading.
