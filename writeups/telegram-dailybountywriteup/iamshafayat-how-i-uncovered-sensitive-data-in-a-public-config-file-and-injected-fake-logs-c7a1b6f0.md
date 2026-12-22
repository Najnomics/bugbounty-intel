# How I Uncovered Sensitive Data in a Public Config File and Injected Fake Logs

- **Source URL:** https://medium.com/@iamshafayat/how-i-uncovered-sensitive-data-in-a-public-config-file-and-injected-fake-logs-46496eb18f50?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250331090957/https://medium.com/@iamshafayat/how-i-uncovered-sensitive-data-in-a-public-config-file-and-injected-fake-logs-46496eb18f50
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9218 (id 9218)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Uncovered Sensitive Data in a Public Config File and Injected Fake Logs

As a bug bounty hunter, few things are as thrilling as stumbling upon a hidden gem during reconnaissance—a small oversight that opens the door to a significant vulnerability. Recently, while exploring a target within a public bug bounty program, I uncovered a misconfiguration that allowed me to inject fake telemetry data into the target’s monitoring system. This article walks through how I found it, exploited it, and what we can learn from it—all without revealing the specific target or sensitive details, per responsible disclosure principles.

# The Reconnaissance Phase: Finding the Needle in the Haystack

It all started with a subdomain. During my enumeration of a target’s assets (let’s call it “example-corp.com”), I discovered a lesser-known subdomain—something like **service.feature.example-corp.com**. Visiting it revealed a blank page, which isn’t unusual for utility endpoints, but it piqued my curiosity. Blank pages often hide interesting backend logic, so I opened the browser’s developer tools and inspected the page source.Among the usual HTML boilerplate, I spotted several linked JavaScript files. One caught my eye—a file with a hashed name, typical of modern web apps (e.g., **main.123abc456def.js**). I loaded it in my browser and began sifting through the minified code. After some digging, I found a reference to a configuration file path: **/static/config/settings.json**. Bingo! Configuration files are goldmines for sensitive data, so I navigated to **https://service.feature.example-corp.com/static/config/settings.json** and hit enter.

To my surprise, the browser returned a neatly formatted JSON file—no authentication, no restrictions, just raw data sitting in the open.

# The Discovery: A Treasure Trove of Sensitive Info

The JSON file was a snapshot of the application’s internals. It included:

- An API endpoint URL pointing to an Azure-hosted service.
- Authentication details for an Azure Active Directory (AAD) app, including a **tenantId**, **clientId**, and OAuth scopes.
- Validation rules for input fields.
- A link to an internal Slack channel.
- Most critically, an Azure Application Insights instrumentation key—a long, UUID-like string that looked suspiciously like a credential.

For those unfamiliar, Application Insights is a monitoring tool from Microsoft Azure that tracks app performance, errors, and custom events. The instrumentation key (or “iKey”) ties telemetry data to a specific instance. Normally, this key should be guarded like an API token, but here it was, exposed in a public file. My gut told me this was exploitable.

# The Hypothesis: Can I Inject Telemetry?

Exposing an instrumentation key in a public config file raised an immediate question: could I use it to send fake telemetry data to the target’s Application Insights dashboard? If so, this could disrupt their monitoring, trigger false alerts, or even hide real incidents under a flood of noise. To test this, I needed to understand how Application Insights accepts data.

A quick search revealed that telemetry is sent to a public ingestion endpoint: **https://dc.services.visualstudio.com/v2/track**. The endpoint relies on the iKey to route data to the correct instance—no additional authentication required, assuming you have a valid key. With the key in hand, I had everything I needed to craft a proof-of-concept (PoC).

# The Exploit: Injecting Fake Logs

I opted for a simple Python script to test the vulnerability. The payload would be a custom event—a benign message to prove the concept without causing harm. Here’s what I came up with (anonymized, of course):

```
import requests
import json
url = "https://dc.services.visualstudio.com/v2/track"
payload = {
    "name": "Microsoft.ApplicationInsights.Event",
    "time": "2025-03-28T12:00:00Z",
    "iKey": "[REDACTED-INSTRUMENTATION-KEY]",
    "data": {
        "baseType": "EventData",
        "baseData": {
            "ver": 2,
            "name": "BugBountyTestEvent",
            "properties": {
                "Researcher": "m4st3r_mind",
                "Message": "Testing telemetry injection for bug bounty PoC"
            }
        }
    }
}
response = requests.post(url, json=payload)
print(f"Status Code: {response.status_code}")
print(f"Response: {response.text}")
```
I ran the script, and the response came back almost instantly:

```
Status Code: 200
Response: {"itemsReceived":1,"itemsAccepted":1,"appId":null,"errors":[]}
```
Success! The **200 OK** status and **"itemsAccepted":1** confirmed that my fake event was ingested. The target’s Application Insights instance had accepted my telemetry, no questions asked. This meant anyone with access to that config file could inject data at will.

# The Impact: Why This Matters

While this vulnerability didn’t grant me direct access to systems or data, its operational impact shouldn’t be underestimated:

- **Log Pollution:** An attacker could flood the dashboard with thousands of fake events, drowning out legitimate telemetry and making it harder to spot real issues.
- **Alert Fatigue:** If the target had alerts tied to specific events (e.g., errors or custom triggers), I could spam them, desensitizing the team to genuine threats.
- **Obfuscation:** During a real attack, fake telemetry could mask malicious activity, like data exfiltration or unauthorized access.

In a security-conscious organization, monitoring is a critical line of defense. Undermining it with a single exposed key is a big deal.

# Lessons Learned and Takeaways

This find reinforced some key principles for both hunters and developers:

1. Recon Pays Off: Subdomains and source code are treasure troves. Don’t skip the basics—view-source and JS files can reveal more than you’d expect.
2. Config Files Are Risky: Publicly accessible configuration files are a common attack vector. If it’s not behind authentication, assume it’s compromised.
3. Secrets Don’t Belong Client-Side: Keys, tokens, and credentials should live server-side, ideally in environment variables or a secure vault. Client-side exposure is asking for trouble.
4. Responsible Testing: When proving a PoC, less is more. One successful injection was enough to make my case without crossing ethical lines.

For developers, this is a reminder to audit your assets. A simple **.htaccess** rule or a shift to server-side config could’ve prevented this.

# Final Thoughts

Unfortunately, my report was marked as a duplicate, but that doesn’t change the fact that such exposures still exist and pose real risks. Raising awareness about these issues is crucial to ensuring better security practices across the industry.
