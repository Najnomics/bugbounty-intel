# How I Discovered My First Bug

- **Source URL:** https://medium.com/@rupaitanudas/how-i-discovered-my-first-bug-worth-150-for-information-exposure-through-debug-logs-cwe-215-6a66dd10b21b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501185502/https://medium.com/@rupaitanudas/how-i-discovered-my-first-bug-worth-150-for-information-exposure-through-debug-logs-cwe-215-6a66dd10b21b
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7572 (id 7572)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Discovered My First Bug: Worth $150 for Information Exposure Through Debug Logs (CWE-215)

# Introduction

Every bug hunter remembers their first *win*. Mine came while exploring the fascinating world of web vulnerabilities, and I stumbled upon a seemingly innocent debug log file left accessible on a website. This experience introduced me to the critical vulnerability of **Information Exposure Through Debug Information (CWE-215)**. In this post, I’ll walk you through my journey, what I uncovered, how I reported it, and why even small oversights can have significant consequences.

# The Discovery: Exposed Debug Log

During a routine scan of a WordPress site — `https://example.com`—I came across an interesting URL:[https://example.com/wp-content/debug.log](https://example.com/wp-content/debug.log)

Intrigued, I clicked on it. **Bingo!** A text file loaded, revealing sensitive debug information:

\[13-Oct-2024 12:34:56\] PHP Notice: Undefined variable $user in /var/www/html/wp-content/plugins/plugin-name/file.php on line 32 

\[13-Oct-2024 12:35:01\] Database connection failed: User ‘admin’@’localhost’ access denied. 

\[13-Oct-2024 12:35:07\] Warning: API key exposed in /wp-content/plugins/example-plugin/config.php

This was a jackpot for any hacker — an exposed debug log filled with critical information.

# Why This Matters: CWE-215 Explained

The vulnerability I found belongs to **CWE-215: Information Exposure Through Debug Information**. This issue arises when web applications leak internal information through debug logs. Some common details that attackers can harvest include:

- **File paths** and **source code references**
- **Database connection errors** and **usernames**
- **API keys**, **tokens**, and **credentials**
- **Stack traces** exposing the backend logic

Exposing such logs publicly is equivalent to handing a roadmap to attackers, giving them insights that can help them target the site’s weaknesses.

# How Exposed Logs Can Be Exploited

An exposed `debug.log` file might seem trivial, but it opens several attack avenues:

1. **Exploiting Plugins or Themes**: Debug information related to plugins can hint at known vulnerabilities.
2. **Brute-Forcing**: Leaked usernames can help in brute-forcing login credentials.
3. **Unauthorized API Access**: Exposed API keys can grant attackers unauthorized access to external services.
4. **SQL Injection Opportunities**: Revealed database errors might provide clues about vulnerable queries.

# Reporting the Bug

After confirming the vulnerability, I prepared a **responsible disclosure report** with all the relevant details:

- **URL**: [https://example.com/wp-content/debug.log](https://example.com/wp-content/debug.log)
- **Description**: The file contains sensitive information such as API keys, database errors, and file paths.
- **Impact**: Information exposure that can lead to further exploitation of the site.
- **Steps to Reproduce**: Access the URL directly to view the contents.
- **Recommended Fix**: Disable debug mode on production or restrict access to sensitive files through `.htaccess`.

# Response from the Security Team

Soon after submitting the report, I received a response from the AirAsia Infosec Team:

*“A fix has been deployed for this vulnerability. Could you please verify that you cannot reproduce the bug nor bypass the fix?”*


I revisited the URL after the fix, and this time, the `debug.log` file was no longer accessible. **Issue confirmed resolved!** ✅

# Lessons Learned

Here are a few key lessons from this experience:

1. **Don’t Ignore the Basics**: Even small vulnerabilities like information exposure can open doors for attackers.
2. **Keep an Eye on Debug Files**: Logs that help developers can also help attackers if exposed publicly.
3. **Clear Reporting is Crucial**: Providing a well-documented report ensures faster resolutions.
4. **Celebrate Small Wins**: Every bug you find adds to your experience, so don’t undervalue minor findings.

# Tips to Prevent Information Exposure Through Debug Logs

1. **Disable Debugging in Production**: Make sure logging is off when your application goes live.
2. **Restrict Access to Logs**: Use `.htaccess` rules or firewall settings to block unauthorized access to sensitive files.
3. **Sanitize Logs**: Avoid logging sensitive information such as passwords or API keys.
4. **Regularly Audit Your Web Application**: Frequent vulnerability scans can help identify exposed logs and other security issues.

# A Milestone Moment

Reporting this bug was a milestone in my journey as a bug hunter. It reinforced the importance of vigilance and taught me that even minor findings can be impactful.

To make things even sweeter, I received a **reward** for this submission! 🎉

Feel free to share my excitement on Twitter:

**Tweet about this achievement!**

# Conclusion

Discovering and reporting my first bug — a **CWE-215: Information Exposure Through Debug Logs** — was an exciting experience that deepened my understanding of cybersecurity. It reminded me that **every bug, no matter how small, counts**.
