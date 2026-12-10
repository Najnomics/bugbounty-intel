# How I Found a Critical IDOR in a University System (and Why Ethical Hacking Matters)

- **Source URL:** https://medium.com/@j4k3l0ng/how-i-found-a-critical-idor-in-a-university-system-and-why-ethical-hacking-matters-5eb7f2ffffba?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@j4k3l0ng
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 11796)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
“Security isn’t about breaking systems. It’s about protecting people.”

you can reach me out from [(ex)twitter/X profile](https://x.com/j4k3l0ng)

### Introduction

I’ve always been passionate about cybersecurity, CTFs, and real-world bug hunting. Recently, I decided to take my skills into a more practical environment a university platform I have legitimate access to. While fuzzing endpoints and analyzing server responses, I uncovered a serious IDOR vulnerability that exposed private student information for the entire university population.

This post outlines how I discovered it, what it means, and why ethical hacking and responsible disclosure are so important — especially in educational institutions.

### What is an IDOR?

An Insecure Direct Object Reference (IDOR) occurs when an application exposes a reference to an internal object (like a user ID or document) and fails to check if the current user is authorized to access it.

In simpler terms: if changing a number in a URL lets you access someone else’s data — that’s an IDOR.

### Discovery: From Fuzzing to Full Data Exposure

I started by fuzzing various endpoints with common payloads, carefully monitoring server responses through Burp Suite. Most endpoints returned expected errors or authentication requirements, but one particular API endpoint caught my attention:

https://\[redacted\]/api/student/profile/46500

Unlike other endpoints that returned HTML pages with styling, this one returned raw JSON data — clean, structured student information without any HTML or CSS clutter. When I accessed my own profile ID, it displayed all my personal details in perfect JSON format.

The real concern emerged when I decided to test the ID parameter. I changed 46500 to 46501 and immediately received another student's complete profile information. No authentication, no authorization checks—just pure data exposure.

The worst part? The student IDs were completely sequential. With a simple Python script, I could have extracted every student’s private information from the entire university database:

import requests

for student\_id in range(46500, 48000):

response = requests.get(f"https://\[redacted\]/api/student/profile/{student\_id}")

if response.status\_code == 200:

print(f"Student {student\_id}: {response.json()}")

The exposed data included:

- Full name and contact information
- University email addresses
- Course enrollments and academic records
- Student ID numbers
- Personal academic history

### Impact

This wasn’t just a bug — it was a catastrophic data breach waiting to happen:

- Mass Data Exposure: Every student’s private information was accessible
- Privacy Violation: Personal identities and academic records exposed
- GDPR Compliance Failure: Severe violation of EU data protection regulations
- Institutional Risk: Potential legal consequences and reputation damage

### Why This Happens (Root Cause)

This vulnerability existed because of multiple security failures:

- API endpoints exposed raw data without authentication checks
- Sequential identifiers made enumeration trivial
- No rate limiting or suspicious activity monitoring
- Complete absence of access control validation
- Development vs production configuration issues

### How It Should Be Fixed

Addressing this requires a comprehensive security approach:

- Implement proper authentication and authorization middleware
- Use non-sequential, unpredictable identifiers (UUIDs)
- Add rate limiting and access monitoring
- Conduct regular security audits of API endpoints
- Ensure proper access controls in both development and production

### The Responsible Path

Upon discovery, I immediately followed ethical security research practices:

- I stopped testing after confirming the vulnerability scope
- I documented the technical details without extracting any real student data
- I prepared a responsible disclosure report with remediation recommendations
- I avoided any actions that could harm the institution or its students

### Why I’m Sharing This

This case demonstrates how systematic testing and careful observation can uncover critical vulnerabilities. The combination of fuzzing, response analysis, and understanding API behavior led to this discovery.

Ethical hacking isn’t about exploitation — it’s about identifying weaknesses before malicious actors can abuse them.

### Final Thoughts

This experience highlights that significant vulnerabilities can exist in the most unexpected places. The sequential ID pattern is a classic security anti-pattern that continues to plague systems worldwide.

To fellow security researchers: keep testing methodically, analyze responses carefully, and always prioritize responsible disclosure. Your work makes the digital world safer for everyone.

Let’s continue building a more secure internet — one vulnerability at a time.

*#cybersecurity #bugbounty #websecurity #idor #apisecurity #ethicalhacking*

Bug Bounty | Cybersecurity | Idor | API Security | Ethical Hacking
