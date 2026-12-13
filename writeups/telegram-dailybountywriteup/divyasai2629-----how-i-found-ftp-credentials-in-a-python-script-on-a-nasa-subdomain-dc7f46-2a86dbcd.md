# ️ How I Found FTP Credentials in a Python Script on a NASA Subdomain

- **Source URL:** https://medium.com/@divyasai2629/%EF%B8%8F-how-i-found-ftp-credentials-in-a-python-script-on-a-nasa-subdomain-dc7f4676444c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821183621/https://medium.com/@divyasai2629/%EF%B8%8F-how-i-found-ftp-credentials-in-a-python-script-on-a-nasa-subdomain-dc7f4676444c
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9692 (id 9692)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
🛰️ How I Found FTP Credentials in a Python Script on a NASA Subdomain

Bug bounty hunting is often about persistence, pattern recognition, and sometimes, a bit of luck. This is a write-up of a real experience where my recon process led me to discover FTP credentials, internal IPs, and internal paths — all hidden inside a publicly accessible Python script hosted on a NASA subdomain.

Yes, that NASA.

Let’s dive in.

🛰️ Step 1: Subdomain Reconnaissance

Every good hunt starts with recon. For this target, I began by enumerating subdomains related to NASA using tools like:

assetfinder

subfinder

amass

I compiled a list of subdomains and began exploring them for interesting content.

🔗 Step 2: Crawling for URLs and JavaScript Files

Next, I focused on discovering all possible endpoints and scripts. I used a combination of:

[katana](https://github.com/projectdiscovery/katana) – fast crawler

[gau](https://github.com/lc/gau) – gathers URLs from public sources

[waybackurls](https://github.com/tomnomnom/waybackurls) – retrieves archived URLs

The output went into two files for easier analysis:

all\_links.txt # All collected URLs

js.txt # All JavaScript files

🕵️♂️ Step 3: Grepping for Sensitive Keywords

This is where the real treasure hunt began. I started searching for common sensitive terms within the collected URLs using simple grep commands:

cat all\_links.txt | grep "dashboard" cat all\_links.txt | grep "admin" cat all\_links.txt | grep "internal"

Then I ran this:

cat all\_links.txt | grep "ftp"

To my surprise, it returned a few URLs — about 2 or 3 — that had "ftp" in their paths or parameters. One URL stood out because it pointed to a Python script hosted on a NASA subdomain.

🐍 Step 4: Discovering the Exposed Python Script

Curious, I visited the URL.

The script was publicly accessible and, upon inspection, I found:

✅ FTP host (internal IP)

✅ Username and password in plaintext

✅ Internal upload path

Here’s a redacted snippet:

ftp\_host = "192.168.x.x" ftp\_user = "nasa\_ftp\_user" ftp\_pass = "TopSecretFTP!@#" upload\_path = "/mnt/internal/upload\_data/"

It was a goldmine from a security perspective — credentials and internal infrastructure details being exposed in a live environment.

🛡️ Step 5: Responsible Disclosure

As always, responsible disclosure is key. I reported the issue through NASA’s responsible vulnerability disclosure program, ensuring that the team was aware of the exposed credentials and internal information. They responded professionally, and the file was taken down promptly.

No systems were accessed, no data was extracted — only reported, as any ethical hacker should.

🔧 Tools Used

subfinder, amass, assetfinder – for subdomain enumeration

katana, gau, waybackurls – for link and JS discovery

grep – for filtering and finding keywords

curl/wget – for checking URL contents

💡 Key Takeaways

Even large organizations are not immune to small misconfigurations.

Recon and grep hunting are powerful when used patiently and creatively.

Check for overlooked file types — .py, .json, .xml, .conf often contain sensitive data.

Always report, never exploit — the goal is to help improve security, not break it.

🚀 Final Thoughts

Bug bounty hunting isn’t always about complex exploits. Sometimes, it’s about staying curious, being methodical, and knowing what to look for.

In this case, a simple recon process led to discovering a potential security vulnerability on a NASA domain — a strong reminder that even the best can miss a spot, and why continuous security awareness is so important.

Thanks for reading — and happy hunting! 🕵️♂️

#BugBounty #CyberSecurity #NASA #EthicalHacking #kalilinux #hacking
