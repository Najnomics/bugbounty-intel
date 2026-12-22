# Finding a Publicly Accessible Asset Leak

- **Source URL:** https://medium.com/@ashokpandiya71/finding-a-publicly-accessible-asset-leak-how-i-reported-a-critical-vulnerability-nasa-9fd626df59f5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250407030521/https://medium.com/@ashokpandiya71/finding-a-publicly-accessible-asset-leak-how-i-reported-a-critical-vulnerability-nasa-9fd626df59f5
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8944 (id 8944)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Finding a Publicly Accessible Asset Leak: How I Reported a Critical Vulnerability ##NASA**

This is my 1st hacking story!! 🚀🚀🚀

Hello researchers, my name is **Ashok kumar pareek**, and I’m a security researcher dedicated to ethical hacking and vulnerability research. One of my most interesting discoveries involved finding a publicly accessible asset leak that exposed sensitive operational data. Let me walk you through my journey of identifying, reporting, and securing this vulnerability.

Understanding Publicly Accessible Asset Leaks

A publicly accessible asset leak occurs when sensitive data is left exposed online without any authorization barriers. This can include logs, proprietary codes, internal schedules, and other confidential business data. When exposed, these assets can be accessed by unauthorized individuals, leading to operational disruptions, competitive disadvantages, or even security breaches.

One of the common ways to discover such leaks is by using **Google Dorking**, a technique that helps refine search queries to locate sensitive files on publicly available websites.

Here are some **Google Dork** queries that can help uncover exposed files:

site:target.com filetype:txt “confidential”

inurl:logs filetype:log

intitle:”index of” “secrets”

filetype:csv sensitive

Using such queries, security researchers can identify vulnerabilities before attackers exploit them.

**Discovering the Vulnerability:**

One day, I was conducting OSINT (Open-Source Intelligence) research, looking for publicly accessible files that could contain sensitive data. During this process, I used **Google Dorks** to scan specific endpoints and discovered several URLs that led to exposed operational logs and event schedules.

**Here are some of the endpoints I found:**

[https://xxx.nasa.gov/xxx/xxx/xxx/type4.txt](https://cdaw.gsfc.nasa.gov/CME_list/NOAA/org_events_text/type4.txt)

[https://xxx.nasa.gov/xxx/xxx/xxx/RNS\_list.txt](https://cdaw.gsfc.nasa.gov/CME_list/NOAA/org_events_text/RNS_list.txt)

[https://xxx.nasa.gov/xxx/xxx/xxx/2023/](https://cdaw.gsfc.nasa.gov/CME_list/NOAA/org_events_text/2023/)

Upon closer inspection, I realized that these files contained sensitive operational data, proprietary codes, and detailed schedules. Without proper security measures, unauthorized access to these logs could expose internal business processes, leading to potential disruptions or security risks.

**Reporting the Vulnerability:**

I immediately documented my findings and submitted a detailed report outlining the risk of publicly exposed data. The report included:

**The steps to reproduce were simple:**

Navigate to: [https://xxx.nasa.gov/xxx/xxx/xxx/RNS\_list.txt](https://cdaw.gsfc.nasa.gov/CME_list/NOAA/org_events_text/RNS_list.txt)

Observe that sensitive operational data is disclosed.

Access other exposed directories: [https://xxx.nasa.gov/xxx/xxx/xxx/2023/](https://cdaw.gsfc.nasa.gov/CME_list/NOAA/org_events_text/2023/)

Review the contents for sensitive information.

**The Response:**

After submitting my report, I received an acknowledgment within 15 hours. The security team confirmed the vulnerability, and after two days, the issue was triaged and marked as a valid security concern.

As a recognition for my efforts in responsible disclosure, I received a Hall of Fame for helping secure sensitive operational data!

And after one day, I got **Hall of Fame** From **NASA**

**Conclusion:** This experience taught me the importance of continuous OSINT research and Google Dorking in uncovering hidden security flaws. Publicly accessible asset leaks can pose serious threats, but ethical hackers can play a crucial role in securing digital assets by identifying and responsibly reporting vulnerabilities.

If you’re passionate about cybersecurity, keep exploring, stay curious, and always remember to test responsibly.

Happy hunting! 🚀🚀
