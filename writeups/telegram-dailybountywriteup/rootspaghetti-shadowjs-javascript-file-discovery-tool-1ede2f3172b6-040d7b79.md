# ShadowJS

- **Source URL:** https://medium.com/@rootspaghetti/shadowjs-javascript-file-discovery-tool-1ede2f3172b6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250613164825/https://medium.com/@rootspaghetti/shadowjs-javascript-file-discovery-tool-1ede2f3172b6
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8186 (id 8186)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
ShadowJS: JavaScript File Discovery Tool

ShadowJS is a JavaScript file discovery tool created by Rootspaghetti. Designed specifically for bug bounty hunters and penetration testers, it scans domains and subdomains to identify JavaScript files, making it easier to analyze potential security vulnerabilities.

Features

Detect JavaScript files: Scans specified domains or subdomains to find JavaScript files.

Flexible scanning options: Supports scanning a single domain or a list of subdomains.

Avoids duplicates: Ensures that files with the same name or URL are recorded only once.

Export results: Saves discovered files to an output file for later analysis.

---

Installation

Follow these steps to install ShadowJS:

```
git clone https://github.com/Rootspaghetti/shadowjs
cd shadowjs
chmod +x shadowjs.go
go run shadowjs.go -h
```
Usage

ShadowJS supports 3 main parameters:

1\. -d: Scan a single domain for JavaScript files.

2\. -subs: Scan a list of subdomains for JavaScript files.

3\. -o: Save scan results to an output file.

Example Commands

1\. Scan a single domain

`go run shadowjs.go -d https://example.com`
2\. Scan using a subdomain list

`go run shadowjs.go -subs subdomains.txt`
3\. Save results to an output file

`go run shadowjs.go -d https://example.com -o output.txt`
---

Contributing

You are welcome to contribute to ShadowJS by:

Submitting a pull request to add features or fix issues.

Reporting bugs or feature requests in the issues section of the repository.

---

Conclusion

ShadowJS is a valuable tool for security researchers, offering an efficient way to discover JavaScript files on domains and subdomains. By speeding up the process, it helps uncover more vulnerabilities in less time. Try ShadowJS today and take your security research to the next level!

for contact:

rootspaghetti@gmail.com
