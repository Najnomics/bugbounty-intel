# Security report Write-up (CORS) | Logo URL Bypass leads to IP stealing |Bounty — €400

- **Source URL:** https://medium.com/@asharm.khan7/security-report-write-up-cors-logo-url-bypass-leads-to-ip-stealing-bounty-400-fa6907c06ef5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142317/https://medium.com/@asharm.khan7/security-report-write-up-cors-logo-url-bypass-leads-to-ip-stealing-bounty-400-fa6907c06ef5
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4112 (id 4112)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Bounty — €400 | Security report Write-up | Logo URL Bypass leads to IP stealing

Hello, My name is Ashar Mahmood, a passionate 21-year-old cybersecurity enthusiast, am thrilled to share this security write-up on the issue CORS.

This write-up serves as a reminder of the potential impact a single vulnerability can have on the security of online platforms. With this achievement, I take a confident step forward on my cybersecurity journey, eager to make further contributions and establish myself as a promising talent in this dynamic industry. Let us Begin with the Report :

### Description:

In the realm of web security, even seemingly minor oversights can lead to substantial vulnerabilities. The Logo URL Bypass vulnerability I recently unearthed allows users to sidestep the default URL for a website’s logo. This means they can replace the intended logo with an image from any external server or website. The implications of this vulnerability are far-reaching, not only enabling unauthorized replacement but also potentially leading to “IP Stealing”.

### How the Vulnerability Operates

I Begin my expedition at target.com and log into my account. I always go the settings page post login therefore, Without hesitation, I navigated to the settings page.

Under the settings option I got “My Business” option, [https://target.com/dealership-details/ID.](https://target.com/dealership-details/ID.)

I saw feature to Add a **LOGO**. Click “*Add Logo*” and select any image file and uploaded it.As always I checked the HTTP history, and the very first thing I noticed was the website was sending a parameter name “*Logourl*” Which includes the cloud URL where the Picture was getting stored.

The Upload feature includes set of 2 request’s :

1\) Upload image (2) Save Uploaded image

Possible issues : SSRF, STORED XSS , XXE , XML INJECTION, SQLI, CORS etc.

As I delved into the depths of the platform, my hacker’s instinct tingled. An initial attempt at SSRF payloads on request 2, but this does not worked. The frustration simmered, but I knew the breakthrough was just around the corner.

I just left it for a moment and, I found myself immersed in the world of Twitter feeds. And there it was — a tantalizing cloud-based Image URL. My heart raced with excitement as I swiftly copied and pasted it into the elusive “LogoUrl” parameter. With a triumphant “Bam!” the image materialized on the UI before me.

Curiosity piqued, I decided to take it a step further. Clicking to open the image in a new tab, the logo URL had transformed, guiding me to an entirely new website. An idea sparked in my mind — what if I could manipulate this?

I crafted an image embedded with a bitly link, and the results exceeded my expectations. Both the image and the URL danced elegantly on the UI.

In that moment, I knew I had unearthed a pathway to escalate the issue, elevating its impact to new heights. The arsenal of Canarytoken and IP logger web apps provided the perfect ammunition to esclate my findings.

I inserted a crafter image which, whenever any User was clicking on the Profile , their IP address was getting triggered.

For those who don’t know about Canary tokens and IPlogger visit :

### Impact

1. IP Address and Additional Data Stealing: Crafting custom URLs for logo replacement can include techniques to capture users’ IP addresses using Canary tokens (Token type = Custom image web bug) and IP Logger. This information can be leveraged for targeted attacks, unauthorized profiling, or privacy violations
2. Unauthorized Content Exposure: Users may be redirected to websites containing inappropriate, offensive, or malicious content, potentially causing harm or exposing them to security risks.
3. Phishing and Scam Attacks: Attackers can exploit the bug by redirecting users to phishing websites that mimic legitimate platforms, tricking them into divulging sensitive information such as login credentials, financial details, or personal data.
4. Malware Distribution: By redirecting users to malicious websites, attackers can deliver malware, including viruses, ransomware, or keyloggers, which can compromise the security of users’ devices and data.

For more Follow :

LinkedIn 🔗 [https://www.linkedin.com/in/asharmahmood](https://www.linkedin.com/in/asharmahmood?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)
Twitter✖️[https://twitter.com/Hx\_0p](https://twitter.com/Hx_0p)
