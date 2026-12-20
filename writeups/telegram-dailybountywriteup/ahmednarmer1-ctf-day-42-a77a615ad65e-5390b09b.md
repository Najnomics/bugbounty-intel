# CTF Day(42)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-42-a77a615ad65e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905114039/https://medium.com/@ahmednarmer1/ctf-day-42-a77a615ad65e
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10303 (id 10303)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(42)

## picoCTF Web Exploitation: caas

## Introduction

### **What is cowsay 🐮**

cowsay is a fun and quirky command-line tool that displays a message inside a speech bubble—spoken by an ASCII-art cow (or other characters). Originally created for entertainment, it has become a classic in the Unix/Linux world and is often used for humor, banners, or to add personality to scripts and shells.

## Challenge Walkthrough

As we see, the title of the lab and its description are about `cowsay`. After reaching the lab, we found a funny cow with a `{message}` parameter in the URL. Whatever we replace this parameter with gets treated as a command and is reflected in the page source—this means the server is likely executing the input as part of a shell command and returning the result.

This behavior is a classic sign of **Command Injection**, where user input is unsafely passed to the system shell. Even though this lab is themed around `cowsay` for fun, it introduces a serious vulnerability concept in a playful way.

All we need to do is wrap our command inside `$()`, which tells the shell to execute the command and insert the output in its place.

We’ll start simple by injecting the `ls` command

Exactly! Since we discovered that the flag is located in `falg.txt`, we can simply use the `cat` command to read its contents:

## The Point of This Lab

Nothing useful — just a light-hearted lab for fun, and a small reminder about what `cowsay` is. It’s a terminal tool that adds a bit of humor by letting a cartoon cow (or other characters) “say” messages. It’s not used for real web functionality, but it’s a nice touch in CTFs and playful environments.
