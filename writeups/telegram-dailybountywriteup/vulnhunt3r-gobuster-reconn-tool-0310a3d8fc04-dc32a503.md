# Gobuster (reconn tool)

- **Source URL:** https://medium.com/@VulnHunt3r/gobuster-reconn-tool-0310a3d8fc04?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905105813/https://medium.com/@VulnHunt3r/gobuster-reconn-tool-0310a3d8fc04
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10751 (id 10751)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Gobuster (reconn tool)

## Day-1

🚀 **Uncover Hidden Web Paths with GoBuster!** 🔍

In the world of **cybersecurity, penetration testing, and ethical hacking**, finding hidden directories, files, and subdomains is crucial. These hidden paths can sometimes expose sensitive information, backup files, or admin portals that attackers might exploit. That’s where **GoBuster** becomes an indispensable tool.

## 🔹 What is GoBuster?

GoBuster is a fast, flexible tool used to brute-force:

- **Web directories and files**
- **DNS subdomains** (with wildcard support)
- **Virtual host names**
- **Open cloud storage buckets** (Amazon S3, Google Cloud)
- **TFTP servers**

Whether you’re a **pentester, cybersecurity researcher, or forensic expert**, GoBuster can quickly reveal **hidden resources** that manual browsing might miss.

## 🔹 Why GoBuster?

- **Fast and efficient**: Supports multi-threading for quick scans.
- **Highly configurable**: Customize file extensions, threads, and status codes.
- **Supports multiple targets**: Directories, subdomains, virtual hosts, and cloud storage.
- **Open-source & widely used**: Backed by the security community.

## 🔹 Getting Started

1️⃣ **Install GoBuster**

`sudo apt install gobuster`
Or via Go:

`go install github.com/OJ/gobuster/v3@latest`
2️⃣ **Choose a Wordlist**

- Wordlists are essential for brute-forcing.
- Popular option: [SecLists](https://github.com/danielmiessler/SecLists)
- Example: `/usr/share/seclists/Discovery/Web-Content/common.txt`

3️⃣ **Run a Basic Scan**

`gobuster dir -u <targetdomain> -w <wordlist>`
-u → https://example.com

-w →/usr/share/seclists/Discovery/Web-Content/common.txt

4️⃣ **Advanced Options for Better Scanning**

- `-t <threads>` → Number of concurrent threads
- `-x <extensions>` → File extensions to check (php, html, txt)
- `-o <output>` → Save results to a file
- `-r` → Don’t follow redirects
- `-b <status>` → Blacklist specific HTTP codes (e.g., 404)
- `--wildcard` → Detect wildcard responses

**Example:**

`gobuster dir -u http://example.com -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -t 50 -x php,html -o gobuster_results.txt`
## 🔹 Analyzing Results

Look for interesting or sensitive paths such as:

`/admin/` `/backup/` `/.git/` `/config/` `/uploads/`

💡 **Pro Tip:** Combine GoBuster with tools like **Burp Suite** or **Dirsearch** for deeper reconnaissance.

## 🔹 Legal & Ethical Reminder

⚠️ Always run GoBuster **on systems you own or have explicit permission** to test. Unauthorized scans can be **illegal** and may have serious consequences.

## 🔹 Key Takeaways

- GoBuster is **fast, efficient, and essential** for web recon.
- Wordlists are your **best friend** — choose carefully depending on your target.
- Advanced options help **reduce noise** and focus on interesting results.
- Perfect tool for learning **real-world penetration testing** techniques.

Example:

\# my target ===> [http://testphp.vulnweb.com/](http://testphp.vulnweb.com/)

command ====> gobuster dir -u [http://testphp.vulnweb.com/](http://testphp.vulnweb.com/) -w /usr/share/wordlists/dirb/common.txt -t 100

## result:

I hope you enjoyed this article.

Let me know in the comments if you have any doubts or questions.

Happy hacking! 🧑💻.
