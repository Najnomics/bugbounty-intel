# CTF Day(8)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-8-2498149057a6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905084748/https://medium.com/@ahmednarmer1/ctf-day-8-2498149057a6
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9847 (id 9847)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(8)

## picoCTF Web Exploitation: WebDecode

## Introduction

### What is Encode/Decode in Web?

Encoding is the process of converting data (text, characters, etc.) into a specific format that is safe to transmit or store — especially over the web.

It does **not** secure the data (like encryption); it just makes it compatible with web systems.

Decoding is the **reverse** process: converting the encoded data back to its original, human-readable form.

Type Example Encoded Form 

**URL Encoding** `Hello World!` =>`Hello%20World%21` **HTML Entity Encoding** `<script>` => `<script>` 

**Base64 Encoding** `admin:1234` => `YWRtaW46MTIzNA==` 

**Unicode Encoding** `✓` => `\u2713`

### Why Encoding/Decoding Matters in Cybersecurity?

This can serve several purposes — for example, bypassing input filters to uncover XSS bugs.

## Challenge Walkthrough

Accessing the provided URL will take you to the lab, which consists of three pages: **Home**, **About**, and **Contact**.

After navigating to the Home page and inspecting it, nothing noteworthy was found.

The Contact page also revealed nothing noteworthy upon inspection.

The Contact page also revealed something really noteworthy upon inspection.

`notify_true`parameter looks interesting

After decoding the value of the `notify_true` parameter using Base64, you’ll find the flag inside!

## The Point of This Lab

Always inspect every page of the target and decode any values you come across — this can reveal important information about the application and greatly aid your understanding during the reconnaissance phase.
