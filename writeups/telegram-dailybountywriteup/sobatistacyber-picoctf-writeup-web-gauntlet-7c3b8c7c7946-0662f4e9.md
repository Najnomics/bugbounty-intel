# PicoCTF Writeup — Web Gauntlet

- **Source URL:** https://medium.com/@sobatistacyber/picoctf-writeup-web-gauntlet-7c3b8c7c7946?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502213008/https://medium.com/@sobatistacyber/picoctf-writeup-web-gauntlet-7c3b8c7c7946
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8544 (id 8544)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# PicoCTF Writeup — Web Gauntlet

Welcome back, CTF enthusiasts! Today, we’re solving the “Web Gauntlet” challenge from PicoCTF 2020. This one is all about web exploitation and defeating multiple filters to log in as an admin. Let’s break it down round by round and get the flag!

# Challenge Overview

- **Event:** PicoCTF 2020 Mini-Competition
- **Challenge Name:** Web Gauntlet
- **Category:** Web Exploitation
- **Difficulty:** Medium
- **Link**: [here](https://play.picoctf.org/practice/challenge/88)

# Challenge Description

## Description

Can you beat the filters? Log in as admin [http://jupiter.challenges.picoctf.org:44979/](http://jupiter.challenges.picoctf.org:44979/) [http://jupiter.challenges.picoctf.org:44979/filter.php](http://jupiter.challenges.picoctf.org:44979/filter.php)


**Hints:** You are not allowed to login with valid credentials. Write down the injections you use in case you lose your progress. For some filters it may be hard to see the characters, always (always) look at the raw hex in the response. sqlite. If your cookie keeps getting reset, try using a private browser window.

# The Challenge Setup

The challenge consists of **five rounds**, each adding new filters or restrictions. We need to craft SQL injection statements to bypass the login filters and progress to the next round. Let’s tackle them one by one!

The filter page lists the restricted keywords for each round, and our task is to bypass these filters to log in as the admin. The hint suggests using **SQL injection** techniques to bypass restrictions and advises checking raw hex in responses when characters seem hard to interpret.

# Round 1: Basic Bypass

**Filters:** *or*

Upon testing the login form, this was the result:

Executed query is:

`SELECT * FROM users WHERE username='user' AND password='user'`
We don’t know the password, but we can ignore the AND password=’user’ part by commenting it out. Since `--` is a common SQL comment, we inject in the user name field and random data in the password:

`admin' --`
Success!! Logged in as admin!

Final query to crack the round 1:

`SELECT * FROM users WHERE username='admin' -- AND password='pass'`
# Round 2: Advanced Comments

**Filters:** ***or***, ***and***, ***like***, *=,*`--`

Now the `--` comment is blocked. However, **SQLite** supports another type of comment: `/* */`. We use this to bypass the filter:

`admin' /*` This transforms the query into:

`SELECT * FROM users WHERE username='admin' /* AND password='pass'`
Result: Admin login bypassed again!

# Round 3: Statement Termination

**Filters:** ***or***, ***and***, ***like***, *=,*`--`, ***>***, *\<*

The filters now block most common operators. To bypass this, we use the ***;*** to terminate the SQL statement early:

`admin';`
This transforms the query into:

`SELECT * FROM users WHERE username='admin'; AND password='pass'`
The semicolon ends the query before the ***AND*** condition, effectively ignoring the password check.

Result: Another successful bypass!

# Round 4: Admin Blocked

**Filters:** ***or***, ***and***, ***like***, *=,*`--`, ***>***, *\<, admin*

Now, the ***admin*** keyword is blocked. To bypass this, we use SQLite’s **concatenation operator (||)** to reconstruct the word ***admin***:

`ad'||'min';`
This transforms the query into:

`SELECT * FROM users WHERE username='ad'||'min'; AND password='pass'`
The concatenation combines ***ad*** and ***min*** into ***admin***, allowing us to log in successfully.

Result: Another successful bypass!

# Alternative Round 4 Solution: UNION Statement

Another approach is to use the **UNION** statement with obfuscated spaces (***/\*\*/***) to bypass filters:

`SELECT * FROM users WHERE username='sobatista'/**/UNION/**/SELECT/**/*/**/FROM/**/users/**/LIMIT/**/1;`
Here’s what happens:

1. The first query checks for a username (***sobatista***) that doesn’t exist.
2. The ***UNION*** combines it with another query that selects all columns from the ***users*** table but limits the results to the first entry (likely the admin).

Result: The admin account is returned.

# Round 5: Final Challenge

**Filters:** ***or***, ***and***, ***like***, *=,*`--`, ***>***, *\<, admin, union*

The previous UNION method is blocked, but the concatenation trick from Round 4 still works. Using:

`ad'||'min';`
Once again, we successfully bypass the filter and log in as admin.

# Final Flag (in base64 encoding):

```
cGljb0NURnt5MHVfbTRkM18xdF85NjQ4NmQ0MTVjMDRhMWFiYmJjZjNhMmViZTFmNGQwMn0=
Note: To decode run:
echo -n "encoded_string" | base64 --decode
```
# Real-World Applications

This challenge demonstrates the importance of secure coding practices, especially when working with SQL queries. In real-world scenarios, improper input sanitization can lead to **SQL injection attacks**, allowing attackers to:

- Bypass authentication systems.
- Exfiltrate sensitive data.
- Alter or delete database entries.

## **Key lessons for developers:**

1. ***Always use parameterized queries or prepared statements.***
2. ***Validate and sanitize user inputs rigorously.***
3. ***Implement proper error handling to avoid exposing SQL query structures.***

# Final Thoughts

“Web Gauntlet” was a great challenge for practicing SQL injection techniques and understanding how different filters impact queries. It’s also a reminder of why web application security is so critical.

What did you think of this challenge? Share your thoughts or solutions in the comments — I’d love to hear how you approached it!

**Happy hacking, and I’ll see you in the next write-up!**

**Cheers,**

*SoBatista*
