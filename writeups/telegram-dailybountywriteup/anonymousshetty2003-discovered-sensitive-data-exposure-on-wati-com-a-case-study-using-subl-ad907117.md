# Discovered Sensitive Data Exposure on Wati.com

- **Source URL:** https://medium.com/@anonymousshetty2003/discovered-sensitive-data-exposure-on-wati-com-a-case-study-using-sublist3r-and-dirbuster-409a03f8f75d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261015135707/https://medium.com/@anonymousshetty2003/discovered-sensitive-data-exposure-on-wati-com-a-case-study-using-sublist3r-and-dirbuster-409a03f8f75d
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6810 (id 6810)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Discovered Sensitive Data Exposure on Wati.com: A Case Study Using Sublist3r and DirBuster

In the realm of web security, finding sensitive information inadvertently exposed on the internet can be both alarming and enlightening. Recently, I discovered a critical vulnerability on the website **Wati.com** that exposed sensitive API keys and server information through a `.env` file. This blog post will walk you through the methodology I used, leveraging **Sublist3r** and **DirBuster** to uncover this sensitive data and discuss the importance of addressing such vulnerabilities.

- \*disclaimer: ethical hacking should be done only after getting permission to do so. do not do it illegally.\*\*

## Background

**Wati.com** is a website I selected for a security audit. During the process, I employed two widely used tools — **Sublist3r** for subdomain enumeration and **DirBuster** for directory and file brute-forcing. The discovery of the `.env` file revealed sensitive information that could potentially lead to significant security risks if exploited.

## Step-by-Step Process

## 1. Subdomain Enumeration with Sublist3r

To begin, I used **Sublist3r** to discover subdomains associated with Wati.com. This step helps to map out potential points of entry and areas where sensitive data might be exposed.

*sublist3r -d wati.com -o subdomains.txt -b -v -t 25*

## 2. Brute-Forcing Directories with DirBuster

Next, I focused on one of the subdomains identified by Sublist3r. Using **DirBuster**, I performed a directory and file brute-forcing scan to find hidden files or directories.

**Configuration:**

- **Target URL:** Selected subdomain from the list.
- **Wordlist:** Used a comprehensive directory and file list provided by DirBuster.

*dirb http://REDACTED.wati.com /usr/share/dirb/wordlists/personal\_wordlist.txt*

## Get Anonymousshetty’s stories in your inbox

Join Medium for free to get updates from this writer.

**Findings:**

During the scan, DirBuster discovered a sensitive file located at [http://REDACTED.wati.com/.env](http://subdomain.waitio.com/.env.)

## Implications of the Exposure

The exposed `.env` file on wati.com presents several serious risks:

1. **API Key Compromise:** Unauthorized access to APIs could lead to data breaches or misuse of the services.
2. **Database Breach:** Exposure of database credentials could allow attackers to access, modify, or delete data.
3. **Server Compromise:** Sensitive server configuration details might enable attackers to exploit known vulnerabilities or misconfigurations.

## Responsible Disclosure

Upon discovering the `.env` file, it is crucial to follow responsible disclosure practices:

1. **Notify the Organization:** Report the vulnerability to wati.com’s security team through their official contact channels.
2. **Provide Details:** Include information about the exposure, the potential risks, and any steps taken to reproduce the issue.
3. **Avoid Exploitation:** Do not use the information for malicious purposes. The goal is to help the organization secure their systems.

## Conclusion

The discovery of the `.env` file on wati.com underscores the importance of securing sensitive information and regularly auditing web applications for vulnerabilities. By using tools like **Sublist3r** and **DirBuster**, security professionals can identify hidden threats and help organizations protect their assets.
