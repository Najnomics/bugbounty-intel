# LINUX CREDENTIAL HUNTING

- **Source URL:** https://medium.com/@P4RAD0X/linux-credential-hunting-65f8ee1d22d8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822134959/https://medium.com/@P4RAD0X/linux-credential-hunting-65f8ee1d22d8
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10587 (id 10587)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **LINUX CREDENTIAL HUNTING**

Hey there! 👋

In this post will see methods to hunt credentials in Linux system while doing pentesting or in a CTF challenge. I am currently making these notes as I follow the HTB-CPTS path to prepare for the exam. So sharing my notes here so whether you’re grinding for CPTS or just here to pick up something new, this post is for you! :)

**Overview:** After getting initial access to a Linux system, hunt for credentials to escalate privileges. Look in 4 main categories: Files, History, Memory, Key-rings.

[Free Link](/@P4RAD0X/linux-credential-hunting-65f8ee1d22d8?sk=4b54744b180c91bb5a74f7382aca8e38) :)

# Linux Authentication Basics

## Key Files

**/etc/passwd :** It contains user information and is readable by all the users and services. Each entry consists of 7 fields which store user-related data in a structured format and it is separated by colons (:).

Username : root

Password : x

UserID : 0

GroupID : 0

GECOS : root

Home Directory of the user : /root

Default shell : /usr/bin/zsh

So here the important part is the **password field**. On old systems, this sometimes stored the actual password hash, but on modern systems hashes are kept in `/etc/shadow.` Since `/etc/passwd` can be read by anyone, if hashes are ever stored here, we can crack it using tools like hashcat.
