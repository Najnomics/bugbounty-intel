# Learning Web-Sec — Day 21 — Directory/Path Traversal Vulnerabilities

- **Source URL:** https://secoverflowshanks.medium.com/learning-web-sec-day-21-directory-path-traversal-vulnerabilities-7c02624a4a5a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230711104704/https://secoverflowshanks.medium.com/learning-web-sec-day-21-directory-path-traversal-vulnerabilities-7c02624a4a5a
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3289 (id 3289)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Learning Web-Sec — Day 21 — Directory/Path Traversal Vulnerabilities

## Part IV — Solving PortSwigger’s Lab 5 and 6 of Directory Traversal

--

In today’s blog, we’ll delve into the Solution and logic of 5th and 6th lab focused on Directory Traversal, offered by PortSwigger’s Academy.


## Lab 5 — File path traversal, validation of start of path ([Link](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path))

Level of Lab: Practitioner

Description of Lab:

This lab contains a file path traversal vulnerability in the display of product images.

The application transmits the full file path via a request parameter, and validates that the supplied path starts with the expected folder.

To solve the lab, retrieve the contents of the /etc/passwd file.


1\. Access the lab.

2\. Open the Image in a new tab and let’s look at the URL.

We can see that the URL starts with **/var/www/images**, We can try appending **/../../../etc/passwd** in front of the **images** part of the URL.

3\. It worked. We were successful in performing a Directory Traversal attack.

4\. And now we’re done with the lab.

## Lab 6 — File path traversal, validation of file extension with null byte bypass ([Link](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass))

Level of Lab: Practitioner

Description of Lab:

This lab contains a file path traversal vulnerability in the display of product images.

The application validates that the supplied filename ends with the expected file extension.

To solve the lab, retrieve the contents of the /etc/passwd file.


1\. Access the lab.

2\. Open any image from the webpage in a new tab.

Let’s now try appending null character and file extension to the URL.

3\. And we here don’t get a **No such file** error. That means we were successful performing Directory Traversal attack.

4\. And we’ve solved all the directory traversal labs.

In conclusion, the Directory Traversal Labs Walkthrough Blog provides a comprehensive and insightful exploration of the topic. Throughout the walkthrough, we delved into the fundamentals of directory traversal vulnerabilities, exploring their impact and potential exploitation techniques. The walkthrough showcased real-world scenarios and common attack vectors, enabling readers to develop a solid understanding of the subject matter.


Dear readers,

I appreciate your time and attention in reading my blog post. If you found the content valuable and insightful, I kindly encourage you to show your support by following, applauding, and leaving a comment. Your engagement fuels my motivation to continue sharing knowledge and insights on this platform. I look forward to hearing your thoughts and connecting with you further.

Thank you,

Nimish Dudhe
