# Day 5 of 30 Days — 30 Vulnerabilities | Open Redirects

- **Source URL:** https://medium.com/@kumawatabhijeet2002/day-5-of-30-days-30-vulnerabilities-open-redirects-386ea2fa1a66?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817003018/https://medium.com/@kumawatabhijeet2002/day-5-of-30-days-30-vulnerabilities-open-redirects-386ea2fa1a66
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6915 (id 6915)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Day 5 of 30 Days — 30 Vulnerabilities | Open Redirects

**Day 5: Mastering Open Redirects** — **Essential Tricks & Techniques Based on Personal Experience and Valuable POCs**

\[ In collaboration with Sunil Kumawat ([LinkedIn](https://www.linkedin.com/in/sunill-kumawat/) | [Twitter](https://x.com/it4chis3c))\]

Hey geeks, **Abhijeet kumawat (**[Twitter](https://x.com/AbhijeetKumaw10)) here with one more write-up on tricks & tips to detect **Open Redirect** vulnerability.

# Brief Description

An Open Redirect vulnerability allows an attacker to redirect users to an untrusted website of the attacker’s choice. This is typically done by manipulating parameters in URLs that the application uses to redirect users. The primary danger lies in phishing attacks, where a user is tricked into visiting a malicious site that appears legitimate due to the trusted domain in the initial URL.

# Where to Detect

Open Redirect vulnerabilities can be found in various parts of a web application, including:

1. **Login Pages**: Redirecting users to their intended destination post-login.
2. **Error Pages**: Redirecting users to error-specific pages.
3. **Parameter Handling**: URLs that include redirection parameters for handling post-transaction navigation.
4. **Marketing or External Links**: Redirecting users to promotional or external websites.

# How to Detect

To detect Open Redirect vulnerabilities, follow these steps:

1. **Manual Testing**:

- Identify all points in the application where redirection occurs.
- Modify the URL parameters to see if the redirection can be manipulated to point to an external domain.

**2. Automated Tools**:

- Use web vulnerability scanners that can detect open redirect vulnerabilities by testing common patterns.

**3. Intercepting Proxies**:

- Utilize tools like Burp Suite to intercept requests and modify redirection parameters in real-time, observing if the application redirects to unintended URLs.

# Payloads: Basic to Advanced

Here are some payload examples ranging from basic to advanced techniques used to exploit Open Redirect vulnerabilities:

# Basic Payloads

1. [http://example.com/redirect?url=http://evil.com](http://example.com/redirect?url=http%3A%2F%2Fevil.com)
2. [http://example.com/redirect?next=http://evil.com](http://example.com/redirect?next=http%3A%2F%2Fevil.com)
3. [http://example.com/redirect?redirect=http://evil.com](http://example.com/redirect?redirect=http%3A%2F%2Fevil.com)

# Intermediate Payloads

1. URL Encoding: [http://example.com/redirect?url=http%3A%2F%2Fevil.com](http://example.com/redirect?url=http%3A%2F%2Fevil.com)
2. Mixed Case Protocols: [http://example.com/redirect?url=HtTp://evil.com](http://example.com/redirect?url=HtTp%3A%2F%2Fevil.com)
3. Double Slashes: [http://example.com/redirect?url=//evil.com](http://example.com/redirect?url=%2F%2Fevil.com)

# Advanced Payloads

1. Using @ Symbol: [http://example.com/redirect?url=http://trusted.com@evil.com](http://example.com/redirect?url=http%3A%2F%2Ftrusted.com%40evil.com)
2. Prefix Manipulation: [http://example.com/redirect?url=http://trusted.com.evil.com](http://example.com/redirect?url=http%3A%2F%2Ftrusted.com.evil.com)
3. JavaScript URIs: [http://example.com/redirect?url=javascript:alert(document.cookie)](http://example.com/redirect?url=javascript%3Aalert%28document.cookie%29)

# Defense Bypass Techniques

Attackers often use various techniques to bypass defenses put in place to prevent Open Redirect vulnerabilities. Here are some common bypass techniques:

1. **Encoding Variants**:

- Using different encodings (e.g., URL encoding, UTF-8) to bypass simple string checks. For example, `%68%74%74%70%3a%2f%2f` represents [http://](http://.)
[.](http://.)

**2. Protocol Manipulation**:

- Using alternative protocols or variations like `HtTp://`, `//example.com`, or `https://` to bypass filters that only check for [http://](http://.)
[.](http://.)

**3. Prefix Manipulation**:

- Manipulating the URL structure to include a trusted domain as part of the untrusted URL. For instance, `http://trusted.com@evil.com` might be interpreted by some browsers as pointing to `evil.com`.

**4. Adding False URL Prefixes**:

- Inserting trusted domain names within the URL to fool basic substring checks. For example, [http://trusted.com.evil.com](http://trusted.com.evil.com.)
[.](http://trusted.com.evil.com.)

# Proof of Concept (POC)

Here are detailed Proof of Concept (POC) examples illustrating Open Redirect vulnerabilities and their impacts:

# POC 1: [Omise Dashboard Open Redirect](https://hackerone.com/reports/1444675)

**Description:** The Omise Dashboard is vulnerable to an Open Redirection flaw if the server receives a crafted X-Forwarded-Host header.

**Steps to Reproduce:**

1. Visit `https://dashboard.omise.co/signin` and sign in with your credentials without verifying your email.
2. After logging in, navigate to [https://dashboard.omise.co/test/dashboard](https://dashboard.omise.co/test/dashboard.)
[.](https://dashboard.omise.co/test/dashboard.)
3. Send the request to Repeater in Burp Suite and add the header `X-Forwarded-Host: bing.com` below `Host: dashboard.omise.co`.
4. Open the modified request in the browser and click “here” inside the message prompting email confirmation.
5. You will be redirected to a malicious page.

**Impact:** An attacker can redirect users to malicious websites, leading to phishing attacks.

# POC 2: [MoPub Login Open Redirect](https://hackerone.com/reports/683298)

**Description:** MoPub’s login page allows URL redirection using the “next” parameter, which can be manipulated to redirect users to any website, including enabling XSS with JavaScript URIs.

**Steps to Reproduce:**

1. Use the URL: [https://app.mopub.com/login?next=https://google.com](https://app.mopub.com/login?next=https%3A%2F%2Fgoogle.com.)
[.](https://app.mopub.com/login?next=https%3A%2F%2Fgoogle.com.)
2. Change `https://google.com` to any URL of your choice.
3. Visit the modified URL and log in.
4. You will be redirected to the specified site.

**Impact:** An attacker could use this for phishing, cookie jacking, and XSS attacks by embedding JavaScript URIs and using URL encoding to obfuscate the malicious URL.

# POC 3: Shopify Login Open Redirect

**Description:** Shopify’s login page is vulnerable to an open redirect using the “checkout\_url” parameter after user authentication.

**Steps to Reproduce:**

1. Use the URL: [http://mystore.myshopify.com/account/login?checkout_url=.np](http://mystore.myshopify.com/account/login?checkout_url=.np.)
[.](http://mystore.myshopify.com/account/login?checkout_url=.np.)
2. Visit the link and log in.
3. You will be redirected to `https://mystore.myshopify.com.np/`, which is not a Shopify domain.

**Impact:** Users can be redirected to non-Shopify domains, potentially malicious, leading to phishing and other attacks.

# POC 4: HackerOne Interstitial Redirect

**Description:** The interstitial redirect on HackerOne allows redirection without a stop for warnings, using the “zendesk\_session” parameter.

**Steps to Reproduce:**

1. Create a custom Zendesk account with a redirect in the header file: `<script>document.location.href = "http://evil.com";</script>`.
2. Use the URL: [https://hackerone.com/zendesk_session?locale_id=1&return_to=https://support.hackerone.com/ping/redirect_to_account?state=company:/](https://hackerone.com/zendesk_session?locale_id=1&return_to=https%3A%2F%2Fsupport.hackerone.com%2Fping%2Fredirect_to_account%3Fstate%3Dcompany%3A%2F.)
[.](https://hackerone.com/zendesk_session?locale_id=1&return_to=https%3A%2F%2Fsupport.hackerone.com%2Fping%2Fredirect_to_account%3Fstate%3Dcompany%3A%2F.)
3. Users clicking on the link are redirected to an untrusted site without any warning.

**Impact:** Attackers can exploit trusted links to redirect users to malicious sites without warning, leading to potential phishing attacks.

# Conclusion

Open Redirect vulnerabilities, while often considered less severe than other vulnerabilities like XSS or SQL injection, still pose significant risks, primarily in phishing and social engineering attacks. It’s crucial for developers to sanitize and validate all user inputs, especially those used in URL redirections. Implementing strict validation, avoiding the use of user-controllable data in redirects, and employing security-focused design patterns can significantly reduce the risk of these vulnerabilities.

# Resources

**Open Redirect Cheat Sheet:** [https://pentester.land/blog/open-redirect-cheatsheet/](https://pentester.land/blog/open-redirect-cheatsheet/)

**Techniques:** [https://techbrunch.github.io/patt-mkdocs/Open%20Redirect/](https://techbrunch.github.io/patt-mkdocs/Open%20Redirect/)

**OWASP Cheat Sheet:** [https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated\_Redirects\_and\_Forwards\_Cheat\_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)

If you are still reading & find this blog interesting then do follow me on Medium & [LinkedIn](https://www.linkedin.com/in/abhijeet-kumawat/) for more write-ups

**Stay tuned for Day 6, where we’ll dive into another vulnerability!**
