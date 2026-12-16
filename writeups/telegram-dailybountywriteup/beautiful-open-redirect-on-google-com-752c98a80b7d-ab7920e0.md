# Beautiful open redirect on Google.com

- **Source URL:** https://biswajeetray7.medium.com/beautiful-open-redirect-on-google-com-752c98a80b7d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821180254/https://biswajeetray7.medium.com/beautiful-open-redirect-on-google-com-752c98a80b7d
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9542 (id 9542)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Beautiful open redirect on Google.com

Hello geeks, **Biswajeet Ray** Here, Security Professional, OSINT & Threat Analyst and common human.

I’ve been acknowledged by Apple, Microsoft, IBM, Lenskart, US Secret Service, Panasonic, HP and many companies and governments for reporting security vulnerabilities.

**Let’s begin,**

It was a typical Sunday night — while everyone else was enjoying the IPL in my room, I decided to open my laptop and take a look at the crawl data I had gathered through my automation.

`echo google.com | gau | tee googleurls.txt``cat googleurls.txt | gf redirect | | uro | qsreplace "https://evil.com" | httpx-toolkit -silent -fr -mr "evil.com"` After collecting and reviewing a wide range of URLs, I manually tested each one for potential vulnerabilities. During this process, I discovered an open redirect vulnerability on the main `google.com` domain. Although this specific issue fell outside the scope of Google’s Vulnerability Reward Program (VRP), I responsibly disclosed it and received permission from the Google VRP team to share my findings publicly.

# 🔍 Breakdown of Each Command:

```
1. echo google.com | gau | tee googleurls.txt
This command uses the gau (GetAllUrls) tool to fetch all known URLs for google.com from public sources such as Wayback Machine, Common Crawl, and others. These URLs are typically historical and may include hidden or deprecated endpoints. The output is saved into a file named googleurls.txt using the tee command so it can be reused later.
2. cat googleurls.txt | gf redirect
This command reads the saved URLs from googleurls.txt and pipes them through gf, which uses a predefined pattern named redirect to extract URLs that potentially contain redirect parameters (like url=, redirect=, next=, etc.). This helps narrow down to only the URLs that may be vulnerable to open redirection.
3. | uro
uro stands for "Unique URLs Only" — it de-duplicates the list of URLs passed through the pipeline. This ensures that only unique redirect-vulnerable URLs are passed on, reducing redundancy and speeding up further processing.
4. | qsreplace "https://evil.com"
This tool replaces the query string parameter values in each URL with https://evil.com, simulating a malicious redirection. This step essentially tests if redirect parameters can be manipulated to point to an attacker-controlled domain.
5. | httpx-toolkit -silent -fr -mr "evil.com"
The final command sends requests to the modified URLs using httpx-toolkit. The -silent flag suppresses verbose output, -fr follows redirects, and -mr "evil.com" checks if the response actually leads to evil.com, confirming a successful open redirect.
```
**Url:** google.com

**Vulnerable parameter:** [/url?sa=D&q=https://evil.com](https://www.google.com/url?sa=D&q=https%3A%2F%2Fevil.com)

# **What is Open Redirect :**

An **Open Redirect vulnerability** arises when a web application redirects users to external URLs without properly validating the input. While it may seem harmless at first, this flaw can be dangerous — especially in phishing scenarios — where attackers craft legitimate-looking links that lead users to malicious sites. Exploiting the trust in a known domain, attackers can deceive users into sharing sensitive information, such as login credentials. Additionally, open redirects can be used to bypass security mechanisms, aid in social engineering attacks, or serve as part of more complex exploits like session hijacking or token theft. Ultimately, the impact can include phishing, account takeover, data exposure, and other high-risk threats.

# Understanding Open Redirect Vulnerabilities

An **open redirect vulnerability** occurs when a web application allows user-controlled input to dictate a redirect’s destination without validation, enabling redirects to arbitrary sites (e.g., evil.com). Classified as **CWE-601: URL Redirection to Untrusted Site**, these flaws fuel phishing, trust exploitation, and chained attacks (e.g., XSS, SSRF)

## Why Hunt Them?

- **Phishing Power**: Trick users with trusted URLs.
- **Bug Bounty Rewards**: Earn $100-$10,000 in diffrent programs.
- **Chaining**: Combine with XSS or SSRF for bigger impact.
- **Easy to Find**: Manual testing shines here!

# Techniques to Find Open Redirects

This guide covers reconnaissance, manual testing (with extra manual tricks), automation, OAuth/API testing, and chaining vulnerabilities. Let’s start hunting!

## 1. Reconnaissance: Scoping the Target

**Goal**: Find potential redirect endpoints.

- **Crawl the Site**: Use tools like katana or gospider and other tools to collect URLs.
- Command: katana -u [https://example.com](https://example.com) > urls.txt
- **Filter Parameters**: Look for url, redirect, next, q, goto, dest, or return.
- Command: cat urls.txt | grep “url=” > redirect\_urls.txt
- **Check Source Code**: Search JavaScript for window.location or location.href.
- **Google Dorks**: Try site:example.com inurl:(redirect | url).
- **Wayback Machine**: Find old endpoints with waybackurls example.com.

## 2. Manual Testing: The Bug Hunter’s Craft

**Goal**: Manipulate parameters to trigger redirects.

Manual testing is where the magic happens! Here’s a detailed playbook, with new techniques to uncover tricky redirects.

## Basic Testing

- **Find a URL**: E.g., [https://example.com/redirect?url=https://safe.com.](https://example.com/redirect?url=https%3A%2F%2Fsafe.com.)
- **Test External Redirects**:
- Try: [https://example.com/redirect?url=https://evil.com](https://example.com/redirect?url=https%3A%2F%2Fevil.com)
- Check for a 302 Found with Location: [https://evil.com](https://evil.com) using curl -I.
- **Monitor Responses**: Use browser developer tools (F12 → Network) or Burp Suite.

## Some payloads

- **External Domains**: [https://evil.com,](https://evil.com,) [http://malicious.com.](http://malicious.com.)
- **Subdomains**: [https://evil.example.com,](https://evil.example.com,) [https://example.com.attacker.com.](https://example.com.attacker.com.)
- **JavaScript URLs**: javascript:alert(document.cookie) (for XSS).
- **Internal URLs**: [http://localhost,](http://localhost,) [http://169.254.169.254](http://169.254.169.254) (for SSRF).
- **Encoded URLs**: %68%74%74%70%73%3A%2F%2Fevil.com (bypasses filters).
- **Relative Paths**: ../evil.com, /evil.com.
- **Protocol-Relative**: //evil.com.
- **Null Bytes**: [https://evil.com%00@trusted.com.](https://evil.com%00@trusted.com.)
- **Data URLs**: data:text/html,\<script>alert(1)\</script>.
- **Unicode**: https://evïl.com.

## Manual Testing Tricks

- **Parameter Tampering**:
- Test: [https://example.com/redirect?url=https://safe.com&next=https://evil.com](https://example.com/redirect?url=https%3A%2F%2Fsafe.com&next=https%3A%2F%2Fevil.com)
- Why? Secondary parameters may override the redirect.
- **Case Sensitivity**:
- Test: [https://example.com/redirect?URL=https://evil.com](https://example.com/redirect?URL=https%3A%2F%2Fevil.com)
- Why? Case-sensitive servers may miss validation.
- **Parameter Injection**:
- Test: [https://example.com/redirect?url=https://safe.com;url=https://evil.com](https://example.com/redirect?url=https%3A%2F%2Fsafe.com%3Burl%3Dhttps%3A%2F%2Fevil.com)
- Why? Parsing errors can prioritize malicious URLs.
- **Fragment Tricks**:
- Test: [https://example.com/redirect?url=https://safe.com#https://evil.com](https://example.com/redirect?url=https%3A%2F%2Fsafe.com#https://evil.com)
- Why? Fragments may confuse redirect logic.
- **HTTP Method Switch**:
- Test with POST: curl -X POST -d “url=https://evil.com" [https://example.com/redirect](https://example.com/redirect)
- Why? Different methods may bypass checks.
- **Cookie-Based Redirects**:
- Set cookie: curl -b “redirect=https://evil.com" [https://example.com/login](https://example.com/login)
- Why? Cookies may control redirects.
- **Referer Header**:
- Test: curl -e “https://evil.com" [https://example.com/redirect](https://example.com/redirect)
- Why? Referer may influence redirect logic.
- **Double Redirects**:
- Test: [https://example.com/redirect?url=https://example.com/redirect?url=https://evil.com](https://example.com/redirect?url=https%3A%2F%2Fexample.com%2Fredirect%3Furl%3Dhttps%3A%2F%2Fevil.com)
- Why? Chained redirects may bypass validation.
- **Broken Link Hijacking**:
- Check external links (e.g., [https://example.com/redirect?url=https://old-partner.com).](https://example.com/redirect?url=https%3A%2F%2Fold-partner.com%29.)
- Register expired domains if possible.
- **JavaScript Inspection**:
- Open browser developer tools (F12 → Sources), search for window.location.
- Why? DOM-based redirects hide in client-side code.
- **Cross-Domain Redirects**:
- Test: [https://sub1.example.com/redirect?url=https://sub2.example.com](https://sub1.example.com/redirect?url=https%3A%2F%2Fsub2.example.com)
- Why? Misconfigured trust between domains.

## Edge Cases

- Empty: ?url=
- Invalid: ?url=ftp://evil.com
- Long URLs: ?url=https://evil.com/very/long/path/...
- Multiple: ?url=https://safe.com&url=https://evil.com

## Workflow

1. Configure Burp Suite as a proxy.
2. Visit a candidate URL (e.g., [https://example.com/redirect?url=https://safe.com).](https://example.com/redirect?url=https%3A%2F%2Fsafe.com%29.)
3. In Burp Interceptor, change url to [https://evil.com.](https://evil.com.)
4. Check for Location header or JavaScript redirects.
5. Test advanced payloads and new tricks (e.g., POST, cookies).
6. Use browser Sources tab for client-side redirects.
7. Document with curl -I or screenshots.

## Impact of Open Redirect Vulnerabilities

## 1. Phishing and Credential Theft

- **Impact**: Attackers craft URLs (e.g., [https://example.com/redirect?url=https://fake-login.com)](https://example.com/redirect?url=https%3A%2F%2Ffake-login.com%29) that appear legitimate, tricking users into entering credentials on spoofed pages.

## 2. Trust Exploitation

- **Impact**: URLs starting with trusted domains (e.g., google.com) bypass user suspicion and email filters, increasing phishing success rates.
- **Example**: A malicious link in an email (“Verify your account: https://example.com/redirect?url=https://malware.com”) looks safe due to the trusted domain.

## 3. Malware Distribution

- **Impact**: Redirects to sites hosting exploit kits or malicious downloads infect user devices.
- **Example**: A redirect to [https://evil.com/malware.exe](https://evil.com/malware.exe) could deploy ransomware.

## 4. Chained Attacks

- **Impact**: Open redirects amplify other vulnerabilities:
- **XSS**: Redirects to javascript:alert(document.cookie) execute scripts in the trusted domain’s context.
- **SSRF**: Redirects to [http://localhost](http://localhost) access internal resources.
- **OAuth Token Leakage**: Redirects to [https://evil.com?code=leaked\_token](https://evil.com/?code=leaked_token) expose sensitive tokens.

# 5. Bypassing Security Filters

- **Impact**: Trusted domains are often allowlisted by email gateways or WAFs, letting malicious redirects slip through.
- **Example**: A phishing email with [https://example.com/redirect?url=https://evil.com](https://example.com/redirect?url=https%3A%2F%2Fevil.com) bypasses spam filters.

# 6. Reputation Damage

- **Impact**: Users lose trust in brands (e.g., Google) if phishing links originate from their domains.
- **Example**: Repeated phishing via google.com URLs harms Google’s credibility.

# 7. Regulatory and Legal Risks

- **Impact**: Breaches caused by phishing or malware via redirects may trigger fines under GDPR, CCPA, or India’s DPDP Act.
- **Example**: Stolen user data from a phishing campaign could lead to penalties.

## Recommendations to Mitigate Open Redirects

To prevent open redirects, developers and organizations must adopt robust defenses. Here are practical, actionable recommendations:

## For Developers

1. **Allowlist Trusted Domains**:

- Restrict redirects to approved domains (e.g., example.com, sub.example.com).
- **Implementation** (Python example):

`from urllib.parse import urlparse def is_safe_url(url):     allowed = ["example.com", "sub.example.com"]     return urlparse(url).netloc in allowed`
- Reject javascript:, data:, or internal URLs (http://localhost).

1. **Avoid Dynamic Redirects**:

- Use static URLs or server-side mappings (e.g., ?id=1 maps to [https://safe.com).](<https://safe.com).>)
- Example: Store mappings in a database and validate id.

1. **Sanitize and Validate Inputs**:

- Escape special characters and reject encoded URLs (e.g., %68%74%74%70%73%3A%2F%2Fevil.com).
- Use libraries like OWASP ESAPI for sanitization.

1. **Enforce HTTPS**:

- Ensure redirects use secure protocols to prevent man-in-the-middle attacks.
- Set Strict-Transport-Security header: Strict-Transport-Security: max-age=31536000.

1. **Deploy Security Headers**:

- Use Content Security Policy (CSP):

`Content-Security-Policy: default-src 'self'; form-action 'self'`
- Set Referrer-Policy: no-referrer to prevent leaking sensitive URL parameters.

1. **Implement User Confirmation**:

- Show an interstitial page for external redirects (e.g., “You are leaving example.com”).
- Example: Google’s safe browsing warnings.

**POC Video of Google open redirect:**

# **Resources with credits:**

· [https://alike-lantern-72d.notion.site/Advance-Web-Application-Penetration-Checklist-6e941fa2c305431192889a2ea4f3bf91](https://alike-lantern-72d.notion.site/Advance-Web-Application-Penetration-Checklist-6e941fa2c305431192889a2ea4f3bf91) ( By Tushar Verma)

· [https://github.com/devanshbatham/OpenRedireX](https://github.com/devanshbatham/OpenRedireX) ( Tool by Devansh Batham)

· [https://github.com/payloadbox/open-redirect-payload-list](https://github.com/payloadbox/open-redirect-payload-list) (By Payloadbox)

[https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Open%20Redirect/README.md](https://github.com/swisskyrepo/PayloadsAllTheThings/blob/master/Open%20Redirect/README.md) (swisskyrepo)

· [https://gowsundar.gitbook.io/book-of-bugbounty-tips/open-redirect](https://gowsundar.gitbook.io/book-of-bugbounty-tips/open-redirect) (By Gowsundar)

· [https://www.intigriti.com/researchers/blog/hacking-tools/open-url-redirects-a-complete-guide-to-exploiting-open-url-redirect-vulnerabilities](https://www.intigriti.com/researchers/blog/hacking-tools/open-url-redirects-a-complete-guide-to-exploiting-open-url-redirect-vulnerabilities) ( By Intigriti)

· [https://www.brightsec.com/blog/open-redirect-vulnerabilities/](https://www.brightsec.com/blog/open-redirect-vulnerabilities/) (Brightsec)

Thanks Internet for this information.

**For more you can contact me here:**

[https://www.linkedin.com/in/biswajeet-ray-397742200/](https://www.linkedin.com/in/biswajeet-ray-397742200/) \[Linkedin\]

[https://twitter.com/BiswajeetRay7](https://twitter.com/BiswajeetRay7) \[X formerly Twitter\]
