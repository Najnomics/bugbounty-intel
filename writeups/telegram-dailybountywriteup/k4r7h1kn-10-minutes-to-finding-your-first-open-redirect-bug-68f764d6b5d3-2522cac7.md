# 10 Minutes to Finding Your First Open Redirect Bug

- **Source URL:** https://medium.com/@k4r7h1kn/10-minutes-to-finding-your-first-open-redirect-bug-68f764d6b5d3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241222144547/https://medium.com/@k4r7h1kn/10-minutes-to-finding-your-first-open-redirect-bug-68f764d6b5d3
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8251 (id 8251)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 10 Minutes to Finding Your First Open Redirect Bug

Hi, I’m **Karthikeyan**, a passionate bug hunter and penetration tester with a deep interest in uncovering vulnerabilities and securing web applications. My journey in ethical hacking revolves around leveraging the latest tools and techniques to identify critical flaws that could pose risks to organizations. Through this blog, I aim to share my experience and methodologies to help others in the community enhance their bug-hunting skills.

In this blog post, I’ll walk you through the process I used to identify an open redirect vulnerability during a bug bounty engagement. Open redirect bugs can be critical if chained with other attacks, so detecting them is a valuable skill for security researchers.

**Step 1: Subdomain Enumeration with Subfinder**

The first step in reconnaissance is subdomain enumeration. I used **Subfinder**, a powerful tool that gathers subdomains from various sources.

subfinder -d target.com -o subdomains.txt

Here’s the command I used:

`subfinder -d target.com -o subdomains.txt`
- `-d target.com`: Specifies the target domain.
- `-o subdomains.txt`: Outputs the discovered subdomains to a file.

This provided me with a comprehensive list of subdomains associated with the target, laying the groundwork for further exploration.

**Step 2: Filtering Active Domains with HTTPX**

After enumerating subdomains, the next step was to identify which domains were active and accessible. For this, I used **httpx**, a tool that probes domains for live hosts and their details.

Here’s how I used it:

`httpx -l subdomains.txt -o active_domains.txt`
- `-l subdomains.txt`: Specifies the input file containing the list of subdomains.
- `-o active_domains.txt`: Outputs the active domains to a file.

This step helped me focus only on active targets, saving time and resources in subsequent testing.

**Step 3: Enumerating URLs with GAU and Katana**

Next, I needed to gather URLs from the active domains. I used **gau** (GetAllURLs) and **Katana** to collect endpoints and discover hidden paths.

**Using GAU:**

`gau -o urls.txt -f active_domains.txt`
**Using Katana:**

`katana -list active_domains.txt -o katana_urls.txt`
This step provided a rich dataset of URLs to analyze for vulnerabilities.

**Step 4: Filtering Redirect Patterns with GF**

With the URLs collected, I used **gf**, a tool that filters for specific vulnerability patterns. To find redirect-related endpoints, I applied the **redirect** pattern:

`cat urls.txt | gf redirect > potential_redirects.txt`
This narrowed down the URLs to those with parameters commonly associated with redirects. In the future, I will write a detailed blog about how to install GF patterns and configure.

**Step 5: Identifying the Vulnerable Endpoint**

Among the filtered URLs, one endpoint caught my attention:

[https://target.com/redirect?url=/](https://target.com/redirect?url=%2F)

The `url=/` parameter suggested potential for an open redirect vulnerability.

**Step 6: Testing with Redirect Payloads**

To confirm the vulnerability, I tested the endpoint using payloads designed to exploit open redirects. For example:

`https://target.com/redirect?url=//evil.com/%2e%2e%2f`
The application redirected me to `https://evil.com`, confirming the open redirect vulnerability.

I manually checked you can use automation tools or qsreplace to exploit it.

Payload List : [https://github.com/payloadbox/open-redirect-payload-list](https://github.com/payloadbox/open-redirect-payload-list)

This vulnerability demonstrates how improper validation of redirect parameters can lead to serious security issues like phishing or credential theft. By following a systematic approach using tools like **Subfinder**, **httpx**, **gau**, **Katana**, and **gf**, you can efficiently uncover such flaws.

Happy hunting! 🚀

Follow me on X : [https://www.x.com/k4r7h1kn](https://x.com/k4r7h1kn)
