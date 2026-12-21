# CTF Day(14)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-14-92ac971b0139?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905084220/https://medium.com/@ahmednarmer1/ctf-day-14-92ac971b0139
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9930 (id 9930)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(14)

## picoCTF Web Exploitation: where are the robots

## Introduction

### What is `robots.txt` ?

`robots.txt` is a **publicly accessible file** placed at the root of a website (`/robots.txt`) to tell **search engine crawlers** which pages or directories they **should not index**.

But here’s the issue:

**Attackers read it too — not just search engines**

### Why is it important

1. **It Can Leak Sensitive Directories**
Developers sometimes list admin panels, configuration folders, or testing environments in`robots.txt` to keep them out of search results. Unfortunately, this acts like a map for attackers, showing them exactly where to look. => Disallow: /admin/
Disallow: /config/
Disallow: /test/
2. **It Can Reveal Unprotected Systems**
Old backups, development versions, or staging environments may be hidden from search engines using`robots.txt`
3. **It Aids Reconnaissance**
During the early stages of an attack or penetration test , reading`robots.txt` is a common technique. It can expose endpoints or hidden pages that would otherwise be hard to find.

## Challenge Walkthrough

After reading the title of the lab, it becomes obvious that the goal is to access the `/robots.txt` file which helps save time by pointing you directly toward the target.

So, all we need to do is a quick search to understand what `robots.txt` is — and we’ll learn that it’s usually located at [www.target.com/robots.txt](http://www.target.com/robots.txt.)[.](http://www.target.com/robots.txt.)

After accessing the `/robots.txt` page, we can see a `Disallow` directive pointing to the endpoint `/1bb4c.html`.

And just like that the flag was found at the `/1bb4c.html` endpoint!

## The Point of This Lab

Nothing difficult here — just an introduction to what `robots.txt` is and why it's important to check it during the reconnaissance phase.
