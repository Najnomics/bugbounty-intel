# CTF Day(33)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-33-aef2b1477fa5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821170937/https://medium.com/@ahmednarmer1/ctf-day-33-aef2b1477fa5
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10241 (id 10241)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(33)

# picoCTF Web Exploitation: More SQLi

# Introduction

**SQL Injection (SQLi)**

SQL Injection is a common web vulnerability that occurs when user input is improperly handled in SQL queries. It allows attackers to manipulate database queries by injecting malicious SQL code, potentially gaining unauthorized access to data or bypassing authentication. Understanding SQLi is essential in cybersecurity, as it highlights the importance of secure coding practices and input validation in web applications.

# Challenge Walkthrough

Well, after reading the lab title, it was clear that our target is **SQL Injection**. Upon accessing the lab, we found a single login form with two inputs: **username** and **password**.

After attempting to log in with the credentials `admin` and `123`, we received a response showing the SQL query:

`SELECT id FROM users WHERE password = '123' AND username = 'admin'`
This revealed that the application is vulnerable to **SQL Injection**. To bypass authentication, we can inject a payload that always evaluates to true using `OR 1=1`, and comment out the rest of the query using `--`.

**Final Payload:**

`SELECT id FROM users WHERE password = '' OR 1=1;-- ' AND username = 'admin'`
As a result, the condition becomes always true, and we successfully bypass the login and reveal the flag.

# The Point of This Lab

Nothing hard — just a simple step to understand what SQL injection (SQLi) is and how it can be used to bypass login form when input validation is missing.
