# CTF Day(46)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-46-10776d84ae32?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905115120/https://medium.com/@ahmednarmer1/ctf-day-46-10776d84ae32
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10432 (id 10432)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(46)

Aug 5, 2025

## picoCTF Web Exploitation: picobrowser

## Introduction

Just a part of CTF DAY(41)

## Challenge Walkthrough

**After reading the lab description** — “This website can be rendered only by picobrowser” — it became clear that the goal is to change the `User-Agent` header (which tells the server what browser we're using) to `picobrowser` in order to bypass the restriction.

## The Point of This Lab

This lab introduces the importance of manipulating request headers, especially the `User-Agent` header. In web security, understanding and modifying headers is crucial for tasks like bypassing filters, testing server responses, or simulating different clients.
