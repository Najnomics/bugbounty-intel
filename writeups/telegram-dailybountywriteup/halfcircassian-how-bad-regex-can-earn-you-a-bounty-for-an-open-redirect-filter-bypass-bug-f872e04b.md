# How Loose Regex Can Earn You a Bounty for an Open Redirect Filter Bypass Bug

- **Source URL:** https://medium.com/@halfcircassian/how-bad-regex-can-earn-you-a-bounty-for-an-open-redirect-filter-bypass-bug-6845a2b83f7c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143633/https://medium.com/@halfcircassian/how-bad-regex-can-earn-you-a-bounty-for-an-open-redirect-filter-bypass-bug-6845a2b83f7c
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8675 (id 8675)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How Loose Regex Can Earn You a Bounty for an Open Redirect Filter Bypass Bug — Explained

3 min readFeb 3, 2025

In this blog, discover how a tiny oversight in a regex can lead to a serious open redirect vulnerability — and a sweet bug bounty.

Here is the friendly [link](/@halfcircassian/how-bad-regex-can-earn-you-a-bounty-for-an-open-redirect-filter-bypass-bug-6845a2b83f7c?sk=03c48e49b1810baba937fa099a292eb4) to remove the paywall.


## What Is Regex & Basic Terminology

Quick crash course so we’re on the same page.

- **Regex (Regular Expression)**: A pattern you define to match text strings.
- **Anchors** (`^` and `$`): Mark start and end of a string.
- **Wildcards** (`.` and `*`): `.` matches any character, `*` repeats the previous element zero or more times.
- **Escaping**: A backslash (`\.`) makes `.` literal instead of “match any character.”
- **Grouping**: `(jpg|jpeg|png)` matches one of those extensions.

Basically, regex is a super flexible tool but can bite you if you’re not precise.

## How Bad Regex Can Earn You a Bounty for an Open Redirect Filter Bypass Bug

Let’s assume that you’ve found a bounty-worthy bug on a site that tried to prevent open redirects using this regex:

`^.*examplesite\.com\/.*(jpg|jpeg|png)$`
