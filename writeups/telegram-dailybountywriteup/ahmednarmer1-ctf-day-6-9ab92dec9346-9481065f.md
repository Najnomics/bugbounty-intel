# CTF Day(6)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-6-9ab92dec9346?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906000755/https://medium.com/@ahmednarmer1/ctf-day-6-9ab92dec9346
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9781 (id 9781)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(6)

## picoCTF Web Exploitation: Cookies

## Introduction

The main focus of this lab is **Cookies**

Cookies are small pieces of data stored by a website on a user’s browser. They are often used to maintain session information (like login states), track user preferences, and identify users across different pages or visits.

Each cookie typically contains a **name**, **value**, and attributes such as **domain**, **path**, **expiry date**, and **security flags** (like `HttpOnly` and `Secure`). When a user makes a request to the same domain, cookies are automatically included in the request headers.

## Challenge Walkthrough

Accessing the provided URL will take you to the lab, which consists of a search form and a cookie storing the value `name=-1`.

If you attempt to search for anything, the response message will be: “That doesn’t appear to be a valid cookie.”

By checking the HTTP request history, you’ll find the `/search` endpoint, which responds with a redirect.

After following the redirect twice, you’ll reach the `/check` endpoint, which includes the cookie `name=-1`.

Try modifying the cookie’s value to different numbers like `0`, `1`, `-1`, `10`, `null`, etc.

You can send these requests using Burp Repeater or manually adjust the cookie value in your browser.

Eventually, when you set the cookie to `name=18`, the response will contain the flag!

## The Point of This Lab

Always review the HTTP request history for potential endpoints and experiment with manipulating cookie values at each endpoint.
