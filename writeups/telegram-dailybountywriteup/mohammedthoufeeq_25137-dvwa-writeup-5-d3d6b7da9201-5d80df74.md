# DVWA Writeup 5

- **Source URL:** https://medium.com/@mohammedthoufeeq_25137/dvwa-writeup-5-d3d6b7da9201?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230311220836/https://medium.com/@mohammedthoufeeq_25137/dvwa-writeup-5-d3d6b7da9201
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1940 (id 1940)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# DVWA Writeup 5

# File Inclusion Vulnerability

Local File Inclusion (LFI) is a cyber attack that allows an attacker to trick the web application into exposing or running files on the web server. An LFI attack can lead to information disclosure, remote code execution, or even Cross-site Scripting (XSS). In LFI vulnerability, an application uses the path to a file as input, and if the application treats this input as trusted, a local file may be used in the include statement.

Here’s how you can exploit the LFI vulnerability in DVWA:

**Easy Level:**

1. Login to DVWA, select the File Inclusion vulnerability, and set the security level to easy.
2. On the web page, a file is displayed. Exploit the web page by file inclusion by typing “../” which is used to change the back directory.
3. Try the payload “../../../../../etc/passwd” to see if it works.
4. If successful, the /etc/passwd file will be displayed on the web page.

**Medium Level:**

1. Login to DVWA, select the File Inclusion vulnerability, and set the security level to medium.
2. Try the same payload “../../../../../etc/passwd” from the easy level.
3. You will notice that the payload does not work. Analyze the source code to identify the cause of the failure.
4. In the source code, you will find an str\_replace method that filters out “../” from the input.
5. Remove the “../” from the payload and try again with “/etc/passwd”.
6. If successful, the /etc/passwd file will be displayed on the web page.

**Hard Level:**

1. Login to DVWA, select the File Inclusion vulnerability, and set the security level to hard.
2. Try the same payloads from the easy and medium levels, i.e., “../../../../../etc/passwd” and “/etc/passwd”.
3. You will notice that both payloads do not work.
4. Analyze the source code to identify the cause of the failure.
5. In the source code, you will notice that the code accepts files and displays them.
6. Try the payload “file:///etc/passwd/”.
7. If successful, the /etc/passwd file will be displayed on the web page.

In conclusion, Local File Inclusion (LFI) vulnerability can lead to severe consequences if left unpatched. By following the above steps, you can exploit and understand the LFI vulnerability in DVWA. Always remember to patch the vulnerabilities in your web applications to prevent exploitation by attackers.

**Note :** The source code is a critical component of software development as it serves as the blueprint for the software application. Analyzing the source code can provide a deep understanding of how the software works and how it interacts with external systems. By examining the source code, developers can gain insights into potential vulnerabilities and weaknesses in the software’s design. This information can be used to create customized payloads that can be used to test the software’s security posture and identify areas for improvement. Therefore, analyzing the source code is a crucial step in developing secure and robust software applications.
