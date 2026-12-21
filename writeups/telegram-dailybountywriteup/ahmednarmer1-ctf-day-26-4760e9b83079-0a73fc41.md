# CTF Day(26)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-26-4760e9b83079?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905100942/https://medium.com/@ahmednarmer1/ctf-day-26-4760e9b83079
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10141 (id 10141)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(26)

## picoCTF Web Exploitation: Secrets

## Introduction

### What is path traversal?

**Path Traversal**, also known as **Directory Traversal**, is a vulnerability that allows an attacker to access **files and directories outside the intended scope** of a web application.

By manipulating input paths (e.g., using `../` to move up directories), an attacker may be able to read **arbitrary files** stored on the server — such as:

- Application source code and configuration files
- Credentials for databases or APIs
- Sensitive system files (e.g., `/etc/passwd` on Linux)

This vulnerability can lead to serious information disclosure and, in some cases, **remote code execution** if combined with other bugs.

## Challenge Walkthrough

The lab description reads:

We have several pages hidden. Can you find the one with the flag?


This immediately hints at the presence of **hidden endpoints**. So where should we start looking?

The common approaches include:

- **Analyzing the HTML and JavaScript** for hardcoded paths or references.
- Checking **robots.txt**, which often lists disallowed (and possibly sensitive) directories.
- Trying tools like **Dirbuster, gobuster**, or **manual guessing**.

But wait — there’s another possibility: **Directory Traversal**.

By attempting to navigate through parent directories using patterns like `../`, we might access files or folders that were never meant to be exposed.

By inspecting the sources of the application we found folder secret/assets so what we have to do is go back go secret

While inspecting the application’s **source files**, we noticed a path that pointed to:`secret/assets`

This told us that there’s a folder named **secret**

Instead of going deeper into the `assets` folder, we decided to **move one level up** — directly visiting the **secret directory** itself.

After opening the `hidden` file inside the `/secret/` directory, we found a reference to **another file** named:**superhidden**

This pointed us to a deeper path:`/secret/hidden/superhidden`

By navigating to that endpoint, we finally uncovered the **flag**.

## The Point of This Lab

Nothing difficult here — just a simple step toward understanding what **Path Traversal** is and how it can be used to discover hidden files or directories within a web application.

It reinforces the importance of inspecting paths, navigating folder structures, and thinking beyond what’s immediately visible.
