# CTF Day(29)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-29-7f76f92d5fb5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905100557/https://medium.com/@ahmednarmer1/ctf-day-29-7f76f92d5fb5
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10196 (id 10196)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(29)

## picoCTF Web Exploitation: Roboto Sans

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

After reading the lab title, it was clear that our main objective was to **inspect the robots.txt file** — a common place where developers hide or disallow access to specific paths.

In the `robots.txt` file, we found the following disallowed paths:

Disallow: /cgi-bin/

Disallow: /wp-admin/

Both returned a **404 Not Found**, so we moved on to the **suspicious encoded strings** also present in the file:

- `ZmxhZzEudHh0;anMvbXlmaW`
- `svssshjweuiwl;oiho.bsvdaslejg`
- `anMvbXlmaWxlLnR4dA==`

We decoded them one by one:

1. **ZmxhZzEudHh0;anMvbXlmaW**
`flag1.txtjs/myfi` — looked interesting, but not a valid path.
2. **svssshjweuiwl;oiho.bsvdaslejg**
`z谖/u%z` — clearly not useful.
3. **anMvbXlmaWxlLnR4dA==**
`js/myfile.txt` — looked like a valid path.

After visiting `/js/myfile.txt`, we successfully found the **flag**!

## The Point of This Lab

Nothing difficult here — just an introduction to what `robots.txt` is and why it's important to check it during the reconnaissance phase.
