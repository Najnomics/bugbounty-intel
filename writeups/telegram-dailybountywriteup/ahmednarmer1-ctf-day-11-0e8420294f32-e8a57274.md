# CTF Day(11)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-11-0e8420294f32?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905221945/https://medium.com/@ahmednarmer1/ctf-day-11-0e8420294f32
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9910 (id 9910)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(11)

## picoCTF Web Exploitation: n0s4n1ty 1

## Introduction

### What is a Shell?

A **shell** is a command-line interface that allows users to interact with the operating system. In the context of cybersecurity and CTF challenges, **a shell often refers to gaining remote control over a target system**, typically through a **reverse shell** or a **web shell**. Once an attacker gets a shell on a system, they can execute commands, explore files, escalate privileges, or pivot to other systems.

### What is a File Upload Bug?

A **file upload bug** is a vulnerability that occurs when a web application improperly handles uploaded files. This can allow an attacker to upload **malicious files**, such as:

- **Web shells** (e.g., `.php`, `.jsp`, `.aspx`) that give remote access
- Scripts that exploit other vulnerabilities
- Malware or payloads used in further attacks

## Challenge Walkthrough

By reading the target’s description, you can save time and quickly understand that the goal is to test the file upload functionality and attempt to achieve Remote Code Execution (RCE).

Once the instance was launched, I was presented with a single page featuring a file upload function. After uploading a regular image file with a `.png` extension, I was redirected to `/upload.php`, which displayed the message:

**“The file Narmer.png has been uploaded. Path: uploads/Narmer.png.”**

This response reveals two important details:

1. **The web application is using PHP** — indicated by the `/upload.php` endpoint.
2. **Uploaded files are stored under the** **uploads/**
 **directory** – the path is shown directly in the message (`uploads/Narmer.png`), which means files can likely be accessed via direct URL.

So, to save time, reading the lab description and testing the functionality makes it clear that the goal is to **break the upload restriction** and successfully upload a **PHP file containing an RCE payload**.

all we need is a simple one-line PHP payload to test for RCE

```
<?php system($_GET['cmd']); ?>
/
<?php?> =>This is a PHP opening and closing tag.
system() => function in PHP is used to execute a system command
(like one you'd run in the terminal or command prompt) on the server.
$_GET[] =>superglobal variable that stores data from the URL's query string.
$_GET['cmd'] => take the value of the 'cmd' parameter from the URL.
/
```
After uploading the PHP file (shell.php), it will be available at the `uploads/shell.php` path. The code inside this file is designed to execute any system command passed through the `cmd` parameter in the URL. This means that whatever value you provide for `cmd` will be executed directly on the server.

Now, let’s test the vulnerability by visiting the endpoint `/uploads/shell.php?cmd=sudo -l`. The `sudo -l` command is used to list the privileges the current user has via sudo. After accessing the URL, check the server’s response to see if the command was successfully executed.

Now that we’ve confirmed that our PHP shell is working, it’s time to focus on our main target — accessing the contents of the `/root` directory. Use sudo from the shell to list everything in `/root`:

`sudo ls /root`

Once you’ve confirmed that the `/root` directory contains `flag.txt`, the next step is straightforward. Use sudo to display its contents by executing `sudo cat /root/flag.txt`. This command retrieves the flag and completes the challenge.

After reading it, we obtained the flag!

## The Point of This Lab

This lab serves as a simple introduction to Remote Code Execution (RCE) through unrestricted file uploads. It demonstrates how easily an attacker can gain command execution on a server when proper file validation is missing.
