# Admin Hunter

- **Source URL:** https://medium.com/@rootspaghetti/admin-hunter-fast-and-efficient-admin-panel-discovery-6461e818942c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241228195333/https://medium.com/@rootspaghetti/admin-hunter-fast-and-efficient-admin-panel-discovery-6461e818942c
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8314 (id 8314)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Admin Hunter: Fast and Efficient Admin Panel Discovery

In web security and penetration testing, gaining access to admin panels is a critical step. Admin Hunter is a Ruby tool designed to streamline this process. Combining a sleek interface with powerful features, Admin Hunter is a must-have for bug bounty hunters and pentesters a like.

What is Admin Hunter?

Admin Hunter is a tool for discovering hidden admin panel paths on target websites.

Creator: Rootspaghetti

Purpose: Quickly identify admin panel paths to simplify the reconnaissance phase of security assessments.

Target Audience: Bug bounty hunters and penetration testers.

---

Key Features

Fast and efficient admin panel discovery across a domain.

Customizable scans using the -u, -w, and -o parameters.

User-friendly, color-coded output.

Default or custom wordlist support.

Option to save scan results to a file.

---

Installation

Install Admin Hunter by following these steps:

```
git clone https://github.com/Rootspaghetti/admin-hunter
cd admin-hunter
ruby admin_hunter.rb -h
```
Ensure Ruby is installed on your system. If any dependencies are missing, install them using Ruby’s package manager, gem.

---

Usage

Admin Hunter supports three main parameters:

1\. -u: Target URL (Required).

2\. -w: Path to the wordlist file (Default: admin.txt) \[Optional\].

3\. -o: File to save results \[Optional\].

Examples

1\. Basic Scan with Default Wordlist

`ruby admin_hunter.rb -u http://example.com`
2\. Scan with Custom Wordlist and Save Results to a File

`ruby admin_hunter.rb -u http://example.com -w custom_wordlist.txt -o output.txt`
---

Contributing

To contribute to Admin Hunter:

Add new features by submitting a pull request.

Report bugs or suggest improvements in the issues section.

---

Final Thoughts

Admin Hunter is a highly effective tool, especially when time is critical in bug bounty processes. If you’re looking to discover admin panels efficiently during security assessments, this tool is for you.

GitHub Repository:

[https://github.com/Rootspaghetti/admin-hunter](https://github.com/Rootspaghetti/admin-hunter)

- —

for contact:

rootspaghetti@gmail.com
