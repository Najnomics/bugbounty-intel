# Subdomain Bruteforcing Using Burp Suite

- **Source URL:** https://medium.com/@hacker_might/subdomain-bruteforcing-using-burp-suite-a-step-by-step-guide-for-ethical-hackers-6f48f59b9f00?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250217201507/https://medium.com/@hacker_might/subdomain-bruteforcing-using-burp-suite-a-step-by-step-guide-for-ethical-hackers-6f48f59b9f00
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8819 (id 8819)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Subdomain Bruteforcing Using Burp Suite: A Step-by-Step Guide for Ethical Hackers**

Subdomain enumeration isn’t rocket science, but let’s be honest — there are way too many ways to do it. From passive lookups to DNS bruteforcing, every hacker has their favorite trick. In this guide, we’re focusing on subdomain bruteforcing with Burp Suite — because sometimes, the old-school ‘try-every-possible-subdomain’ approach is exactly what you need to uncover hidden assets.

**Setting Up Burp Suite for Subdomain Bruteforcing:**To perform subdomain enumeration and bruteforcing, we need two essential tools — Burp Suite and a high-quality subdomain wordlist.

**Installing Burp Suite:**Burp Suite is one of the most powerful penetration testing tools, widely used by ethical hackers and bug bounty hunters. It helps in discovering hidden subdomains, misconfigured assets, and potential security vulnerabilitie

**s**.

To install Burp Suite, follow these steps:

1. Visit the official [PortSwigger website](https://portswigger.net/).

2\. Download the Community Edition (or the Professional version if you have access).

3. Install and configure Burp Suite based on your OS.

Once installed, we can move on to gathering a powerful subdomain wordlist for bruteforcing.

**Getting the Best Subdomain Wordlist:**

*A good subdomain wordlist is essential for effective subdomain bruteforcing. Instead of manually collecting subdomains, we’ll use Jhaddix’s subdomain list, one of the best wordlists available for subdomain discovery.*

Download it using the following command:

`wget https://gist.githubusercontent.com/jhaddix/86a06c5dc309d08580a018c66354a056/raw -O subdomains.txt`
Now that we have Burp Suite installed and our subdomain wordlist ready, let’s perform subdomain enumeration and subdomain bruteforcing on apple.com. Burp Suite’s Intruder module allows us to automate this process and extract valuable reconnaissance data, which is essential for penetration testing, bug bounty hunting, and ethical hacking.

**Steps to Perform Subdomain Bruteforcing Using Burp Suite:**1. Open up apple.com in your browser and ensure Burp Suite’s intercept proxy is running.

2\. Intercept the request in Burp Suite and send it to Intruder, which is used for automated subdomain enumeration.

3\. Mark as the picture bellow in the request as the attack point.

4\. Select “Battering Ram” as the attack type, which will systematically replace the marked value with entries from our subdomain wordlist.

5\. Upload the subdomain list (Jhaddix’s subdomains.txt) into the payload section.

6\. Start the attack and let it run — it will take some time, as domain subdomain bruteforcing via Burp Suite Intruder is resource-intensive but highly effective.

**Why This Subdomain Bruteforcing Method is Powerful:**While the attack runs, Burp Suite provides detailed information about the discovered subdomains, helping ethical hackers analyze:

• **Which subdomains are alive** — This helps identify hidden services and attack surfaces.

• **HTTP status codes for each discovered subdomain** — Useful for filtering valid responses from errors.

• **Response headers and content** — Essential for gathering useful reconnaissance data.

**Advanced Reconnaissance with Burp Suite:**To enhance our subdomain reconnaissance, we can:

Use Burp Suite Pro’s **“Search”** feature to look for specific keywords in responses across all discovered subdomains.

By combining Burp Suite Intruder with a high-quality subdomain wordlist, we can perform subdomain discovery, penetration testing, and security assessments with precision.

**Conclusion — Subdomain Bruteforcing with Burp Suite: Slow but Worth the Hunt**

Subdomain bruteforcing with Burp Suite is slow — painfully slow — but it gives precise control over payloads and response filtering. Identified status codes and response data to filter out junk. Extracted valuable reconnaissance data for penetration testing and bug bounty hunting. Leveraged Burp Suite Pro’s search feature to hunt for specific keywords in responses. The best approach? Combine passive, active, and brute-force techniques — because the best-hidden things are usually the most vulnerable.
