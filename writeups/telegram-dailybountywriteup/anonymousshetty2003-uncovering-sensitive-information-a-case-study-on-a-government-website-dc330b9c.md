# Uncovering Sensitive Information

- **Source URL:** https://medium.com/@anonymousshetty2003/uncovering-sensitive-information-a-case-study-on-a-government-website-1f5ad0e158ec?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260222014513/https://medium.com/@anonymousshetty2003/uncovering-sensitive-information-a-case-study-on-a-government-website-1f5ad0e158ec
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6855 (id 6855)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Uncovering Sensitive Information: A Case Study on a Indian Government Website

**Introduction:** As a security researcher, uncovering vulnerabilities that could compromise sensitive information is a critical part of my work. Recently, I discovered a significant security flaw on a government website that exposed sensitive information such as database passwords and API keys. In this blog post, I will walk you through the steps I took to uncover this information, the tools I used, and the importance of securing sensitive data on government websites.

\*\***Disclaimer:** This blog post is for educational purposes only. Always obtain proper authorization before testing for vulnerabilities on any web application, especially government websites.\*\*

**Step 1: Initial Reconnaissance**

The first step in identifying vulnerabilities is gathering information about the target website. For this government website, I used several reconnaissance tools and techniques:

- **Subdomain Enumeration:** Tools like `Sublist3r` and `Amass` helped me identify subdomains associated with the government website.
- **URL Crawling:** Using `Burp Suite` and `OWASP ZAP`, I crawled through the website’s pages to identify accessible directories and files.

**Step 2: Directory and File Enumeration**

Once I had a map of the website’s structure, I focused on directory and file enumeration to uncover hidden or sensitive files. For this purpose, I used tools such as:

- **DirBuster:** This tool performs a brute force attack to find hidden files and directories within a web server.
- **WPSscan**: to find vulnerable paths through the use of wps-scan.

**Step 3: Identifying Sensitive Files**

During the directory and file enumeration process, I discovered several files that could potentially contain sensitive information. Common types of sensitive files to look for include:

- Backup files (backup.sql)
- Log files ( access.log)
- Source code files (admin.bal)
- text files(password.txt, [wordpress-wp.txt](http://www.lightmfb.com/Fox-CCFS/lightmfb-wordpress-wp.txt))

**Step 4: Analyzing the Sensitive Files**

One particular file stood out during the enumeration process: .[/REDAVTED-wordpress-wp.txt](http://www.lightmfb.com/Fox-CCFS/lightmfb-wordpress-wp.txt). This file is commonly used in web applications to store wordpress variables, including sensitive information such as database credentials, API keys, and secret tokens.

I downloaded the [/REDACTED-wordpress-wp.txt](http://www.lightmfb.com/Fox-CCFS/lightmfb-wordpress-wp.txt) file and analyzed its contents. As expected, it contained several critical pieces of information:

**Step 5: Reporting the Vulnerability**

Responsible disclosure is an essential part of ethical hacking. Given the sensitive nature of the information and the potential impact on a government website, I documented my findings thoroughly, including:

- The vulnerable URL where the `.env` file was found
- Screenshots of the sensitive information within the file
- Potential impact and severity of the vulnerability

I reported the vulnerability to the government website’s security team through their responsible disclosure program, ensuring they were aware of the issue and could take appropriate action.

**Step 6: Remediation and Mitigation**

The government website’s security team acknowledged the vulnerability and implemented several measures to secure sensitive files. Key remediation steps included:

- **Restricting Access:** Configuring the web server to prevent public access to sensitive files and directories.
- **Environment Variable Management:** Storing sensitive information securely and outside the web root directory.
- **Regular Audits:** Conducting regular security audits to identify and secure exposed files.

**Conclusion**

Finding and reporting sensitive information on government websites is crucial in ensuring the security and privacy of sensitive data. By following a methodical approach and utilizing the right tools, security researchers can uncover vulnerabilities that might otherwise go unnoticed. If you’re a security researcher, always practice responsible disclosure and work collaboratively with organizations to enhance their security posture.
