# Bug Bounty Findings

- **Source URL:** https://medium.com/@maakthon/bug-bounty-findings-10-major-vulnerabilities-exposed-in-cloverleafs-web-application-part-1-95f659ff7d0a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251011175540/https://medium.com/@maakthon/bug-bounty-findings-10-major-vulnerabilities-exposed-in-cloverleafs-web-application-part-1-95f659ff7d0a
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8153 (id 8153)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Bug Bounty Insights: 10 Key Findings - Open Redirect - Part 1**

### **Abstract:**

This article explores 10 security vulnerabilities found in a web application, called *app.target.me* for privacy. Each issue is described along with its impact and suggested fixes. The vulnerabilities, ranging from Open Redirect to Zero-Click Account Takeover, reveal significant platform weaknesses and emphasize the need for proactive security testing. By sharing these findings, the goal is to highlight the importance of web application security and show how bug bounty programs help identify and fix vulnerabilities before they are exploited.

### **Vulnerability Findings:**

**Vulnerability 1: Open Redirect via Login and Callback Endpoints**

**What is Open Redirect vulnerability:**


An open redirect vulnerability occurs when a web application or website allows an attacker to redirect users to a malicious external URL without proper validation.

**Description**:


The application is vulnerable to **Open Redirect** attacks in two key endpoints: the **SSO login endpoint** (*api/auth/sso/login*) and the **callback endpoint** (*api/auth/sso/callback*) used in authentication and after a successful authentication. These vulnerabilities allow an attacker to manipulate the redirection process, potentially redirecting users to malicious sites before logging in via Single Sign-On (SSO).

**How was it identified:**


During the reconnaissance phase of my assessment, I used tools like **ffuf** to discover hidden endpoints and paths across the application. While exploring the application, I came across a specific endpoint that allowed user redirection. To identify the parameters used in this endpoint, I leveraged the **Arjun** tool, which helped me uncover that the endpoint accepted a “subdomain” parameter. This led me to further investigate its functionality, revealing the open redirect vulnerability.

**SSO Login Endpoint (api/auth/sso/login):**


The *api/auth/sso/login?subdomain=* endpoint is used to initiate SSO authentication. When an organization registers with target’s application and enables SSO functionality, a unique subdomain is assigned to the organization. After successful authentication, the user is redirected to this subdomain. However, the application fails to adequately validate the subdomain parameter, which allows attackers to inject arbitrary domain names into the redirect URL.

*For example, an attacker can manipulate the subdomain parameter as follows:*

`https://app.target.me/api/auth/sso/login?subdomain=maldevo`
The application will first check if maldevo has SSO enabled. If not, it redirects the user to maldevo.target.com error page.

However, if the attacker appends a slash (/) to the subdomain value:

`https://app.target.me/api/auth/sso/login?subdomain=google.com/`
The application treats this as a valid subdomain and performs a redirection to the malicious domain google.com, leading to a potential phishing or social engineering attack.

**SSO Callback Endpoint (api/auth/sso/callback):**


Similarly, before SSO login, the application uses a callback subdomain to complete the redirection to the user’s designated subdomain. However, this endpoint is also susceptible to an Open Redirect attack. The callback subdomain is not adequately validated, allowing an attacker to craft a malicious Domain. For instance, an attacker can manipulate the callback subdomain parameter like this:

`https://app.target.me/api/auth/sso/callback?subdomain=attacker.com/`
The callback mechanism does not properly sanitize this parameter, users will be redirected to attacker.com after successfully clicking the link, potentially exposing them to phishing or data theft.

**Impact:**


These vulnerabilities allow attackers to:

- Redirect users to malicious websites, which could appear similar to the legitimate application and lead to phishing attacks
- Conduct social engineering attacks by exploiting trust in the Target platform.
- Capture sensitive user credentials or personal information through a maliciously crafted site that mimics the original login page.

**Remediation**:


To mitigate the Open Redirect vulnerabilities in both the login and callback endpoints, Clover should implement the following measures:

- **Validate the subdomain Parameter:** Ensure that only valid subdomains within the Target application (e.g., \*.target.me) are accepted, rejecting any fully qualified domain names (FQDNs) such as google.com.
- **Sanitize Input:** Implement strict input validation to prevent the injection of arbitrary domains or path segments (e.g., the / character).

**References**:


[What is Open Redirect Vulnerability](https://www.acunetix.com/blog/web-security-zone/what-are-open-redirects/)

Tools used: [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload) , [FFuF](https://github.com/ffuf/ffuf) , [Arjun](https://github.com/s0md3v/Arjun)

LinkedIn : [https://www.linkedin.com/in/abdalkarim](https://www.linkedin.com/in/abdalkarim/)
