# How I Got an Appreciation Letter from NASA for Finding a Simple Bug

- **Source URL:** https://infosecwriteups.com/how-i-got-an-appreciation-letter-from-nasa-for-finding-a-simple-bug-8812852d0337?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250128073109/https://infosecwriteups.com/how-i-got-an-appreciation-letter-from-nasa-for-finding-a-simple-bug-8812852d0337
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7059 (id 7059)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Got an Appreciation Letter from NASA for Finding a Simple Bug

So this is a story from when I started Bug Bounties about a year ago, when I posted my first blog “How I found 3 bugs in an hours” which went viral.

One day, while scrolling through LinkedIn, I stumbled upon a post from someone in the cybersecurity community who proudly shared an appreciation letter they had received from NASA. Without a second thought, I looked up NASA’s bug bounty program to understand the scope of their testing environment.

I followed the recon process detailed in one of my earlier blogs which included finding the subdomains, using aquatone, filtering the interesting subdomains, etc, and made a mindmap.

## Google Dorking: The First Breakthrough

Then I decided to start with Google Dorking, and started with looking for index of pages

`site:site.com intitle:index.of`
and after some time I found two websites with index pages exposed, This is the part of the report —

I was very happy to find this even though it is a very small bug because I was just starting out in bug bounties…
