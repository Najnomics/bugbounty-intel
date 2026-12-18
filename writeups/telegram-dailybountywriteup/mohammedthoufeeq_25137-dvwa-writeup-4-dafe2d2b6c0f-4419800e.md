# DVWA Writeup — 4

- **Source URL:** https://medium.com/@mohammedthoufeeq_25137/dvwa-writeup-4-dafe2d2b6c0f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142017/https://medium.com/@mohammedthoufeeq_25137/dvwa-writeup-4-dafe2d2b6c0f
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1939 (id 1939)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# DVWA Writeup — 4

2 min readMar 8, 2023

## **Command Injection Vulnerability**

Here’s a step-by-step write-up on how to exploit command injection vulnerabilities in DVWA at easy, medium, and high levels:

## **Easy Level:**

1. Open the DVWA application and navigate to the “Command Injection” page.
2. In the input field, enter any random integer or character instead of the IP address.
3. Add a semi-colon (;) at the end of the input followed by the command you want to execute.
4. For example, you can use the payload “127.0.0.1;cat /etc/passwd”.
5. This will execute the command “cat /etc/passwd” on the server and display the contents of the passwd file.

## Medium Level:

1. Navigate to the “Command Injection” page on DVWA.
2. Enter any random integer or character instead of the IP address.
3. Add a pipe (|) character followed by the command you want to execute.
4. For example, you can use the payload “127.0.0.1 | cat /etc/passwd”.
5. This will execute the command “cat /etc/passwd” on the server and display the contents of the passwd file.
6. The pipe character will act as a separator between two commands, and the first command will be executed before the second.

## High Level:

1. Navigate to the “Command Injection” page on DVWA.
2. Enter any random integer or character instead of the IP address.
3. Use the pipe (|) character without any space after it.
4. For example, you can use the payload “127.0.0.1|cat /etc/passwd”.
5. This will execute the command “cat /etc/passwd” on the server and display the contents of the passwd file.
6. The system will replace any extra space before or after the pipe character, so make sure to use it without any space.
7. You can also use double pipe (||) character as an operator to execute the second command if the first command fails.
8. For example, you can use the payload “127.0.0.1 || cat /etc/passwd”.
9. This will execute the command “cat /etc/passwd” on the server if the first command fails to execute.

**Note:** It’s important to keep in mind that exploiting vulnerabilities in any system without permission is illegal and can lead to severe consequences. The information shared here is only for educational purposes, and it’s crucial to practice ethical hacking techniques and follow legal and ethical guidelines.
