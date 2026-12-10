# My first bug bounty report was a duplicate. Here is what I changed.

- **Source URL:** https://chetanbiranje.medium.com/my-first-bug-bounty-report-was-a-duplicate-here-is-what-i-changed-0ca0e3d234ed?source=rss------bug_bounty-5
- **Fetched from:** https://chetanbiranje.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15030 (id 15030)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
I am a cybersecurity researcher. I started bug bounty research a few weeks ago on HackerOne.

My first real report was a missing server-side check on a numeric parameter in a trading feature. The front end limited the value. The API accepted values outside that limit when I sent the request directly. I wrote the report, attached a table of test values against response codes, and submitted it.

It was closed as a duplicate. Someone else had reported the same problem first.

That is normal for a beginner, but I wanted to know what I could still learn from it. Three things changed in how I work.

1. I check impact before I write the report.

In a later test I found an OAuth login page that did not reject an arbitrary redirect\_uri. I almost submitted it as high severity. Then I noticed I had only shown that the login form loaded. I had not shown that an authorization code ever reached a different domain. That is a configuration observation, not an exploit. Triagers close reports like that as informational. Now I do not submit until I can show what an attacker actually gets.

2\. I write down failed ideas.

A bug that does not work still tells you how the application behaves. I keep a short log so I do not repeat the same test.

3\. I go deep on one program.

Jumping between many targets gave me many duplicates. Knowing one application well gives me a better chance of finding something others skipped.

I am not claiming results I do not have. I have no accepted bounty yet. What I have is a process that is getting more careful, and public notes at github.com/Chetan-Biranje.
