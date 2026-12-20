# CTF Day(48)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-48-a054295afb49?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250810005626/https://medium.com/@ahmednarmer1/ctf-day-48-a054295afb49
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10477 (id 10477)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(48)

# picoCTF Web Exploitation: Irish-Name-Repo 1–2–3

# Introduction

## Debug Mode

In web development, many frameworks — such as Flask, Django, or Express — offer a **debug mode** to help developers troubleshoot errors during the build process. When `debug=true` is enabled, the application provides detailed error messages, stack traces, and sometimes even an **interactive console** for executing code on the server.

While this is extremely useful during development, leaving `debug` mode **enabled in a production environment** can be a serious security risk. Detailed error output can reveal:

- **Internal file paths** and directory structures
- **Environment variables** containing secrets (API keys, database passwords, etc.)
- **Source code snippets** that help an attacker understand the backend logic
- In some cases, a **remote code execution (RCE) interface** through the debug console

## ROT13 Encryption

**ROT13** (short for *“rotate by 13 places”*) is a simple letter substitution cipher that shifts each letter of the alphabet by 13 positions. For example, `A` becomes `N`, `B` becomes `O`, and so on. Because the English alphabet has 26 letters, applying ROT13 twice returns the original text.

# Challenge Walkthrough

As per the challenge instructions, our main objective was to **log in to the application**.

Upon accessing the lab environment, the first thing we noticed was a navigation bar containing an **“Admin Login”** option. Clicking it took us to a basic authentication form with two fields:**Username and Password**

Intercepting the login request in **Burp Suite**, we noticed a hidden `debug=0` parameter that hinted at a possible debug mode.

hanging `debug=0` to `debug=1` revealed the SQL query used for authentication. With this information, our next step was to attempt an SQL injection to bypass the login.

The query revealed by debug mode looked like:

`SELECT * FROM users WHERE name='admin' AND password='123'`

By injecting a single quote followed by `--` (SQL comment syntax), we could comment out the rest of the statement:

`SELECT * FROM users WHERE name='admin'--`

After completing **Irish-Name-Repo** parts 1 and 2, it was time to tackle part 3

We tried the payload:

`SELECT * FROM admin WHERE password = '' OR 1=1`

Since we didn’t know the actual password, the goal was to make the `OR` condition always evaluate to **true**. However, we noticed that `OR` was being transformed into `BE`. This was a clear sign that the input was being passed through **ROT13 encoding**.

To bypass this filter, we encoded our payload in ROT13 before sending it. The encoded payload became:

`SELECT * FROM admin WHERE password = '' BE 1=1`

Once the server applied ROT13, `BE` would turn back into `OR`

# The Point of This Lab

This challenge was a simple but valuable lesson on how **debug mode** can expose sensitive backend details and an introduction to what **ROT13 encoding** is.
