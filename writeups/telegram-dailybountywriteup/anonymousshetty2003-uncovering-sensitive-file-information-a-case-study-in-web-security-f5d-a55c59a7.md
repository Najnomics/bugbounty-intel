# Uncovering Sensitive File Information

- **Source URL:** https://medium.com/@anonymousshetty2003/uncovering-sensitive-file-information-a-case-study-in-web-security-f5d03f2c5cd4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817012025/https://medium.com/@anonymousshetty2003/uncovering-sensitive-file-information-a-case-study-in-web-security-f5d03f2c5cd4
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6833 (id 6833)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Uncovering Sensitive File Information: A Case Study in Web Security

**Introduction:** As a security researcher, one of the most rewarding aspects of my work is uncovering and reporting vulnerabilities that could potentially compromise sensitive information. In this blog post, I will walk you through a recent discovery of sensitive file information on a web application, the tools and techniques used, and the importance of securing sensitive files.

\*\***Disclaimer:** This blog post is for educational purposes only. Always obtain proper authorization before testing for vulnerabilities on any web application.\*\*

**Step 1: Initial Reconnaissance**

The first step in the process is to gather information about the target web application. I used several reconnaissance tools to map the website’s structure and identify potential entry points:

- **Subdomain Enumeration:** Tools like **sublist3r** and **asset-finder** helped me identify subdomains associated with the target web application.
- **Google-dorking:** using combinations of:

*site:\*.\*.\* OR site:\*.\*.com -github -robots.txt -readme.txt inurl:home OR inurl:etc OR inurl:root OR inurl:\* ext:txt OR ext:log OR ext:bak intext:SECRET OR intext:CONFIDENTIAL OR intext:API\_KEY*

**Step 2: Directory and File Enumeration**

Once I had a map of the website’s structure, I focused on directory and file enumeration to uncover hidden or sensitive files. For this purpose, I used tools such as:

- **Dirsearch :** This tool performs a brute force attack to find hidden files and directories within a web server.
- **Gobuster:** A fast and flexible tool written in Go, ideal for directory and file brute-forcing.

**Step 3: Identifying Sensitive Files**

During the directory and file enumeration process, I discovered several files that could potentially contain sensitive information. Common types of sensitive files to look for include:

- Configuration files (`config.php`, `.env`, `web.config`)
- Backup files (`backup.zip`, `db_backup.sql`)
- Log files (`error.log`, `access.log`)
- Source code files (`index.php.bak`, `main.pyc`)

the one which i found was the /etc/passwd. This was not possible by just going to [https://redacted/home/etc/passwd.](https://redacted/home/etc/passwd.)

**Step 4: 403 bypass**

403-bypass.sh — url [https://](https://onemoney-assets-uat.setu.co/)REDACTED/\~adm/etc/passwd — exploit

**Step 5: Reporting the Vulnerability**

Responsible disclosure is an essential part of ethical hacking. I documented my findings, including:

- The vulnerable URL was found
- Screenshots of the sensitive information within the file
- Potential impact and severity of the vulnerability

I reported the vulnerability to the web application’s security team through their responsible disclosure program.

**Step 6: Remediation and Mitigation**

The web application’s security team acknowledged the vulnerability and implemented measures to secure sensitive files. Key remediation steps included:

- **Restricting Access:** Configuring the web server to prevent public access to sensitive files and directories.
- **Environment Variable Management:** Storing sensitive information securely and outside the web root directory.
- **Regular Audits:** Conducting regular security audits to identify and secure exposed files.

**Conclusion**

Finding and reporting sensitive file information is crucial in ensuring the security of web applications. By following a methodical approach and utilizing the right tools, security researchers can uncover vulnerabilities that might otherwise go unnoticed. If you’re a security researcher, always practice responsible disclosure and work collaboratively with organizations to enhance their security posture.
