# Responsible Disclosure

- **Source URL:** https://medium.com/@dhxrxx/responsible-disclosure-exposed-credentials-in-goverment-site-61245f1c29f4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905090432/https://medium.com/@dhxrxx/responsible-disclosure-exposed-credentials-in-goverment-site-61245f1c29f4
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9953 (id 9953)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Responsible Disclosure: Exposed Credentials in goverment site

**Introduction**

Recently, I identified a critical security vulnerability affecting the official portal of the Tamil Nadu Registration Department, site.gov.in. The issue involved exposed credentials embedded in URLs, enabling unauthorized access to internal portals. This blog post details the discovery, analysis, impact, and the responsible disclosure process followed.

## Methodology

**1. Discovery and Initial Research**

- **Open Source Intelligence (OSINT):** Conducted OSINT research using publicly available tools and services.
- **VirusTotal API:** Leveraged the VirusTotal API to search for archived URLs and historical data related to the target domain
- **Manual Review:** Examined archived URLs for patterns indicating embedded credentials.

**2. Vulnerability Identification**

- **URL Analysis:** Identified URLs containing usernames and passwords in the path or parameters, such as:
- [https://tnreginet.gov.in/portal/webHP:](https://tnreginet.gov.in/portal/webHP:sarathyprakash:Sarpa68@soft)(usr:passd)
- [https://tnreginet.gov.in/portal/:docmsv:](https://tnreginet.gov.in/portal/:docmsv:msvmani@1962)(usr:passd)
- [https://tnreginet.gov.in/portal/j_spring_security_check:](https://tnreginet.gov.in/portal/j_spring_security_check:thala2020:Arunpoo2006)(usr:passd)
- [https://tnreginet.gov.in/portal/:](https://tnreginet.gov.in/portal/:Abimanyu:Abi@tnreginet11)(usr:passd)
- [https://tnreginet.gov.in/portal/index.jsp:](https://tnreginet.gov.in/portal/index.jsp:Sriram34:8148575765@Dd)(usr:passd)

**Credential Validation:** Verified that these credentials were still active and could be used to access internal portals.

**3. Impact Assessment**

- **Unauthorized Access:** The exposed credentials allowed anyone with knowledge of these URLs to log in to internal systems.
- **Lack of Safeguards:** No multi-factor authentication (MFA) or alerting mechanisms were in place to detect or prevent unauthorized logins.

**4. Responsible Disclosure Process**

- **Initial Report:** Submitted a detailed report to CERT-In via email, outlining the vulnerability and its implications.
- **Proof of Concept:** Attached screenshots and logs as supporting evidence.
- **Follow-up:** Provided a list of vulnerable URLs as requested by CERT-In for further analysis.
- **Confirmation:** Received acknowledgment and incident registration from CERT-In (Ref: CERTIn-13461225).

## Recommended Remediation Steps

- **Immediate Credential Rotation:** Revoke and rotate all exposed credentials to prevent unauthorized access.
- **Endpoint Audit:** Conduct a thorough audit of all endpoints to identify and remove any hardcoded secrets.
- **Implement MFA:** Enforce multi-factor authentication for all internal portals.
- **Access Log Review:** Review access logs for any signs of unauthorized activity using the exposed credentials.

## Lessons and Best Practices

- **Avoid Hardcoding Credentials:** Never embed credentials in URLs, application responses, or any publicly accessible resources.
- **Regular Security Audits:** Perform periodic security audits to identify and mitigate vulnerabilities.
- **Responsible Disclosure:** Always report security vulnerabilities to the relevant authorities or affected organizations in a responsible manner.

## conclusion

This incident highlights the importance of secure credential management and the value of responsible disclosure. By following a structured methodology and collaborating with CERT-In, we can help protect sensitive systems and data from unauthorized access.
