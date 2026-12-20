# CTF Day(30)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-30-e47e2dd1b69a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821174325/https://medium.com/@ahmednarmer1/ctf-day-30-e47e2dd1b69a
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10198 (id 10198)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(30)

# picoCTF Web Exploitation: MatchTheRegex

# Introduction

## MatchTheRegex

Regular expressions (regex) are patterns used to validate input. In cybersecurity, understanding regex is essential because poorly written patterns can be **bypassed** or **exploited** to inject malicious input.

This lab focuses on analyzing and **matching a specific regex** to bypass input restrictions and uncover the flag

# Challenge Walkthrough

Well, after reading the lab title, it’s clear that our goal is to **bypass the regex filter** in order to retrieve the flag.

After inspecting the web page, we found a script containing the comment `// p……F`, which hinted that the flag format is `picoCTF`. After trying that, the flag was successfully revealed!

# The Point of This Lab

Nothing difficult here — just a simple step toward understanding how **regex validation works**, and why it’s important to **analyze and test input patterns** during security assessments.
