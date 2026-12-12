# Unmasking Open Redirect Vulnerabilities

- **Source URL:** https://medium.com/@360Security/unmasking-open-redirect-vulnerabilities-a-real-world-discovery-348081e5d03e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502081847/https://medium.com/@360Security/unmasking-open-redirect-vulnerabilities-a-real-world-discovery-348081e5d03e
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8013 (id 8013)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Unmasking Open Redirect Vulnerabilities: A Real-World Discovery

2 min readNov 29, 2024

While testing a web application, I discovered an **Open Redirect vulnerability** that could potentially be used for phishing or redirecting unsuspecting users to malicious websites. Here’s a quick breakdown of the steps I followed to exploit it.

## The Vulnerable URL

I came across this URL during my testing:

`https://example.com/actions.php?action="enter_site_here"`
It seemed like the `action` parameter was used to define where the page should redirect users. Naturally, I decided to test if I could manipulate it.

## Step-by-Step Exploitation

- **Analyze the URL**:
I noticed that the`action` parameter could potentially accept a custom URL.
- **Craft a Malicious URL**:
I replaced the placeholder value with my test URL:

[https://example.com/actions.php?action=http://evil.com](https://example.com/actions.php?action=http%3A%2F%2Fevil.com)
- **Observe the Redirect**:
The application redirected me directly to`http://evil.com`. No validation or warnings were in place to block the redirect.

# What Next?

With this knowledge, attackers could craft phishing links that look legitimate but secretly redirect users to malicious websites.

Thank you for taking the time to read this! Stay curious, stay secure.
