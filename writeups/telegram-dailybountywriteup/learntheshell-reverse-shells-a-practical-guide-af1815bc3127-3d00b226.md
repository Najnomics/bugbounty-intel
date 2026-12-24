# Reverse Shells

- **Source URL:** https://medium.com/@learntheshell/reverse-shells-a-practical-guide-af1815bc3127?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260211121819/https://medium.com/@learntheshell/reverse-shells-a-practical-guide-af1815bc3127
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7446 (id 7446)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Reverse Shells: A Practical Guide

In the world of penetration testing, a **reverse shell** is a crucial concept. It allows an attacker to connect back to their own machine from a compromised target. Once connected, the attacker can execute commands on the target system, enabling various post-exploitation techniques.

If you’re not a member, you can read the article [here](https://learntheshell.com/posts/reverse-shells/).

## TL;DR

You can find a shorter cheat sheet version of this article [here](https://learntheshell.com/cheatsheets/reverse-shells/).

## How Does a Reverse Shell Work?

In a reverse shell scenario, the attacker opens a listener on their machine, waiting for a connection from the target system. Once the target machine is compromised, the reverse shell initiates a connection back to the attacker’s machine. Unlike a traditional shell where the attacker connects to the target, the reverse shell makes the connection outbound from the target.

This method is often preferred because outbound connections are less likely to be blocked by firewalls or intrusion detection systems. Attackers can then control the compromised system, running commands as if they were logged into it.

## Examples of Reverse Shells

Below are various methods and tools for establishing a reverse shell, each accompanied by a brief description to…
