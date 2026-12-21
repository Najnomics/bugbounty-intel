# CTF Day(10)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-10-9203d4e6a9c6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905082358/https://medium.com/@ahmednarmer1/ctf-day-10-9203d4e6a9c6
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9850 (id 9850)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(10)

## picoCTF Web Exploitation: head-dump

## Introduction

This lab introduces some important new topics related to API security and reconnaissance.

### What Is Swagger?

**Swagger** is a set of tools and specifications for **designing, building, documenting, and testing RESTful APIs**.

It’s now officially known as **OpenAPI**, but people still commonly call it Swagger.

### Why Useful in Cybersecurity / Bug Bounties?

- **Public Swagger = API Map**: It reveals all API endpoints, expected parameters, and data structure.
- Helps in **enumeration**, **fuzzing**, and finding **undocumented or vulnerable APIs**.

## Challenge Walkthrough

By reading the target’s description, you can save time and understand that the goal is to look for API documentation.

Once the instance was launched, I started navigating through the site, examining each page for anything unusual or hidden. One link labeled **“API Documentation”** caught my attention. Clicking it led me to the `/api-docs` endpoint, where I was presented with **Swagger UI**—a web-based interface that allows users to explore and interact with the application's API endpoints.

The Swagger UI documentation contains multiple endpoints, but the most interesting one is `/heapdump`, which matches the lab’s title—making it worth closer inspection. When you execute a request to this endpoint, it returns a response with a very large `Content-Length`, indicating a sizable file.

Instead of downloading the entire file and manually searching through thousands of lines, you can streamline the process using a simple terminal command:

```
curl -s http://verbal-sleep.picoctf.net:53823/heapdump | grep picoCTF
curl -s => fetches the data silently (no progress meter).
|grep picoCTF => The output is piped directly into grep.
```
And here’s the terminal response — containing the flag!

## The Point of This Lab

Nothing difficult here — just a simple introduction to Swagger and using terminal commands for efficient flag extraction.
