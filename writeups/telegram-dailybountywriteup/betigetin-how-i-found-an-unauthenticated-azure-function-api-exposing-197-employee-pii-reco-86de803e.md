# How I Found an Unauthenticated Azure Function API Exposing 197 Employee PII Records

- **Source URL:** https://medium.com/@betigetin/how-i-found-an-unauthenticated-azure-function-api-exposing-197-employee-pii-records-18b7a5aa664c?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@betigetin
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15023 (id 15023)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Rewarded: $$$**

### Background

Bug bounty hunting is not always about chasing the most popular targets. Sometimes the interesting finds are sitting quietly on assets that do not get much attention. The target in this writeup does not run a formal public bug bounty program, but like many companies they accept responsible disclosure and do reward valid findings. This particular chain of vulnerabilities started with an exposed config file and ended with full employee PII enumeration and privilege mapping via a Broken Object Level Authorization (BOLA) flaw.

### The Initial Discovery

While reviewing publicly accessible assets associated with the target, I came across a frontend configuration file:

https://\[redacted\]/config.json

Inside that file was a property called blendApiKey, containing a live Azure Function Host Key. This key was sitting in plain text, unauthenticated, with no headers required to retrieve it.

curl -s https://\[redacted\]/config.json | jq -r '.blendApiKey'

A host-level function key for an Azure Function App grants access to every function inside that app. The question was: what could this key actually reach?

### Enumerating the Backend

The backend API was hosted on an Azure Function App endpoint under the target’s infrastructure. I began testing endpoints with the key. Without any Bearer token, without any session cookie, just the x-functions-key header, the /api/navuser endpoint returned the full employee directory.

**Without the key:**

```
curl -s -w "\nHTTP: %{http_code}\n" \
  https://[redacted]/api/navuser
# HTTP: 401
```
**With the key:**

curl -s "https://\[redacted\]/api/navuser" \

-H "x-functions-key: \[redacted\]" \

| jq '{total: length, active: (map(select(.active)) | length), sample: (.\[0\] | {fullName, email, username})}'

**What came back:** 197 employee records. Each record contained fullName, email, username, store assignment, role, and active status.

### The BOLA on /api/usermenu

The second endpoint, /api/usermenu, accepts a username query parameter and returns that user's full permission set. No Bearer token. No check that the requesting caller owns that username. Any internal username could be supplied, and the response would include every system permission assigned to that account.

curl -s "https://\[redacted\]/api/usermenu?username=\[redacted\]" \

-H "x-functions-key: \[redacted\]" \

| jq '.\[0:5\] | map({id, nav\_name})'

The response returned permissions such as Payables, Revenue Control, Sales Audit, Payroll, and Facilities Accounting. By iterating usernames, it was possible to map which accounts had super-admin-level access to payroll, HR, finance, and IT systems.

This is a textbook BOLA, also documented as IDOR at the object level in the OWASP API Security Top 10. The API trusted the input parameter without verifying that the caller had any right to view that user’s data.

### Why This Was a High-Severity Finding

Combining both issues created a clear attack chain:

1. Retrieve the exposed key from config.json (zero authentication required).
2. Call /api/navuser to dump the full employee directory, 197 records with PII.
3. Use the usernames from that dump to call /api/usermenu for each one.
4. Identify accounts with privileged access to payroll, HR, and finance systems.
5. Use the harvested emails and usernames to stage highly targeted phishing or credential stuffing attacks against the identity provider.

Each step required only a single curl command. There was no brute force involved. The key was public and the endpoints accepted it directly.

### The Fix and Re-test

The team acknowledged the finding and deployed a fix. I re-tested and confirmed the endpoints were moved behind Azure API Management with JWT enforcement in place, and the exposed key was rotated. At that point, the function key alone no longer granted access.

### Remediation Summary

What the team ultimately implemented:

- Removed the key from the publicly accessible config file.
- Rotated the exposed function key.
- Moved the affected endpoints behind Azure API Management, enforcing JWT validation on every request.

What any team dealing with Azure Function Apps should keep in mind:

- Never store API keys in frontend config files served over the public internet. Use Azure Key Vault or App Service environment variables.
- Function-level or host-level keys are infrastructure access controls, not application authorization. Add proper identity-based auth (Azure AD, JWT) on top.
- Endpoints that accept user identifiers as query parameters must verify that the caller is authorized to access that specific object. A key alone does not establish user identity.

### Takeaway

Config files served from public domains are worth checking during recon. config.json, settings.json, app.config, and similar names frequently appear in frontend applications built on SPAs, and developers sometimes leave API keys or backend URLs in them for convenience. Pairing a leaked key with an API that lacks object-level authorization checks produces a critical finding even without any exploit complexity.

The re-test phase here was also a useful reminder: always verify that the actual root cause is fixed, not just the most visible symptom. Removing a key from a config file does not rotate the key, and rotating the key does not add authorization logic to the endpoints.
