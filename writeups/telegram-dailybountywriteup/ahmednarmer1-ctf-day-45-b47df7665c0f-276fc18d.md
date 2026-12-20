# CTF Day(45)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-45-b47df7665c0f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905083842/https://medium.com/@ahmednarmer1/ctf-day-45-b47df7665c0f
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10431 (id 10431)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(45)

## picoCTF Web Exploitation: It is my Birthday

## Introduction

### **MD5 Collision**

MD5 (Message Digest Algorithm 5) is a **cryptographic hash function** that:

- Takes any input (e.g., a file, string, or data)
- Produces a **fixed 128-bit (16-byte)** hash
- Typically represented as a 32-character hexadecimal string

### What is a Collision?

In cryptography, a **collision** means: Two different inputs produce the same hash output.

This breaks the assumption that each input should have a unique hash, which is critical for data integrity and security.

## Challenge Walkthrough

After reading the lab description, it’s clear that our objective is to generate an MD5 collision — two different inputs that produce the same hash.

After searching we found here [https://www.mscs.dal.ca/\~selinger/md5collision/](https://www.mscs.dal.ca/~selinger/md5collision/)

We have two files, `hello.exe` and `erase.exe`, that produce the same MD5 hash. By renaming their extensions to `.pdf`and uploading them, we can exploit the hash collision.

## The Point of This Lab

This lab serves as a basic introduction to MD5 collisions demonstrating how two different files can produce the same hash, highlighting the weaknesses of MD5 in security-critical applications.
