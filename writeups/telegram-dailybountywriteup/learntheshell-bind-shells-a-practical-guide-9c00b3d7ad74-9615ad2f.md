# Bind Shells

- **Source URL:** https://medium.com/@learntheshell/bind-shells-a-practical-guide-9c00b3d7ad74?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501132945/https://medium.com/@learntheshell/bind-shells-a-practical-guide-9c00b3d7ad74
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7672 (id 7672)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Bind Shells: A Practical Guide

In continuation of the discussion on [reverse shells](https://learntheshell.com/posts/reverse-shells/), we now shift our focus to bind shells. Both methods offer remote access to systems, but while reverse shells require the target machine to connect back to the attacker’s system, bind shells work the opposite way.

# What is a Bind Shell?

A bind shell sets up a listener on the target machine, waiting for the attacker to connect. This is particularly useful when the target machine is accessible over the network, and it allows the attacker to start communication.

In a bind shell, the target machine “binds” a command shell to a specific port. The attacker then connects to this port and gains access to the machine.

# How it Works

1. **Target Machine Sets a Listener**: The target machine creates a socket and listens on a port, waiting for a connection from the attacker.
2. **Attacker Connects**: Once the listener is active, the attacker can connect from their machine and take control of the command shell.

The target machine acts as the server, and the attacker as the client.

# Netcat

One of the simplest ways to create a bind shell is using `netcat`. Let's take a look at how this can be done:
