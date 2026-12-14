# What’s a net cat? — CyLab Academy

- **Source URL:** https://medium.com/@Kamal_S/whats-a-net-cat-cylab-academy-b660fae1cd38
- **Fetched from:** https://medium.com/feed/@Kamal_S
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15048 (id 15048)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
If you are just getting started with Capture The Flag (CTF) challenges or cybersecurity fundamentals, you will quickly run into tasks that require interacting directly with a remote server over a specific port.

In this walkthrough, we will solve the **What’s a net cat?** challenge on ***CyLab Academy*** and break down how ‘**nc**’ works.

**What is Netcat(ncat/nc)?**

Most of the tools we use every day speak a very specific language. For example, browser speaks HTTP, an SFTP client speaks a file-transfer protocol, and SSH sets up an encrypted shell session.

Netcat (usually typed as nc) simply opens a raw TCP or UDP connection to a target machine and lets user send and receive plain data over that connection. We can execute the **nc -h** command to understand its usage and available options

**The Challenge Overview**

The setup for **“What’s a net cat?”** on CyLab Academy is straightforward. We have received a remote hostname and a port number, and our goal is to connect to it

If you are using Linux, open terminal and execute the command below:

**nc \<hostname> \<port>**

Once you hit Enter, nc completes the TCP handshake, and the remote server executes its challenge script and sends the response straight to your terminal.

Copy the flag value, paste it into the CyLab Academy submission box, and solve the challenge.

**Key Takeaways**

The main takeaway from the “What’s a net cat?” challenge is learning how to establish a raw network connection using the nc \<hostname> \<port> syntax without relying on a web browser or specialized client. Mastering this simple command lays the groundwork for almost every level of cybersecurity and CTF work, as you will use this exact same mechanism later on to grab service banners, interact with vulnerable binaries, and catch reverse shells.
