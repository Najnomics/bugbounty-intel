# CTF Day(2)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-2-f405f7d0449d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905104125/https://medium.com/@ahmednarmer1/ctf-day-2-f405f7d0449d
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9635 (id 9635)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(2)

## picoCTF Web Exploitation: Includes

## Introduction

The main topic of this lab is reconnaissance just like CTF Day(1)

### Includes

**In many programming languages, there’s a feature that allows you to bring content from one file into another using commands like include, import, or copy. You can think of it as automatically copy-pasting code or data from another file.**

**In cybersecurity, understanding this concept is crucial. If an attacker can control which file gets included, they may be able to read sensitive files or even execute malicious code — this is where vulnerabilities like Local File Inclusion (LFI) come into play.**

**Inspecting these files is also an important part of understanding how a web application works. For example, reviewing JavaScript files and searching for keywords like API endpoints, tokens, or debug functions can reveal valuable insights during reconnaissance.**

## Challenge Walkthrough

This challenge is simple — the HTML page itself doesn’t reveal much, but by inspecting the source code, you can find references to external CSS and JavaScript files. Exploring these linked resources can help uncover hidden information or clues.

## The Point of This Lab

Nothing difficult here — just a simple step toward practicing reconnaissance and HTML , CSS and JavaScript inspection.
