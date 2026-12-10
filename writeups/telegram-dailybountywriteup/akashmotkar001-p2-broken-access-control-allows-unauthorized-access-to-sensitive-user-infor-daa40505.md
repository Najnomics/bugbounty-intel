# P2 Broken Access Control Allows Unauthorized Access to Sensitive User Information (IDOR)

- **Source URL:** https://medium.com/@akashmotkar001/p2-broken-access-control-allows-unauthorized-access-to-sensitive-user-information-idor-2cd0196cd297
- **Fetched from:** https://medium.com/feed/@akashmotkar001
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15039 (id 15039)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Severity:** P2 — High

**Vulnerability Type:** Broken Access Control / Insecure Direct Object Reference (IDOR)

**CWE:**

- CWE-639 — Authorization Bypass Through User-Controlled Key
- CWE-862 — Missing Authorization
- CWE-200 — Exposure of Sensitive Information to an Unauthorized Actor

**OWASP:** A01 — Broken Access Control

### 1. Description

The application’s API endpoints may contain an insecure direct object reference (IDOR) vulnerability due to insufficient server-side authorization checks when accessing user-specific resources.

During testing, an authenticated user may be able to manipulate object identifiers, such as user IDs, account IDs, profile IDs, transaction IDs, or other resource references, to access information belonging to another user.

The application appears to rely on client-supplied identifiers to determine which resources should be returned without consistently verifying whether the requesting user has permission to access the referenced object.

An attacker with a valid application account could potentially modify identifiers in API requests and retrieve sensitive information associated with other users.

This vulnerability represents a significant access-control weakness because authorization must be enforced on the server side for every protected resource request.

The severity may increase depending on the sensitivity, volume, and accessibility of the exposed information.

### 2. Affected Component

**Component:** Backend API Authorization Mechanism

**HTTP Method:** GET / POST / PUT / PATCH / DELETE

**Affected Functionality:** User profiles, account information, personal records, and other user-specific resources.

**Authentication Required:** Yes

**Attack Vector:** Manipulation of client-controlled resource identifiers.

### 3. Steps to Reproduce

### Prerequisites

- Burp Suite.
- Two test accounts with different privilege levels or ownership.
- Valid authentication sessions for both accounts.
- Access to an authorized testing environment.

### Step 1 Authenticate as User A

Log in using the first test account and navigate to a functionality that retrieves user-specific information.

Example:

GET /api/v1/users/1001/profile HTTP/1.1

Host: \<application-host>

Authorization: Bearer \<USER\_A\_TOKEN>

Accept: application/json

### Step 2Capture the API request

Intercept the request using Burp Suite Proxy and send it to Repeater.

Observe the resource identifier present in the URL or request parameters.

Example response:

HTTP/1.1 200 OK

Content-Type: application/json

```
{
  "user_id": 1001,
  "name": "Test User A",
  "email": "usera@example.com",
  "account_type": "standard"
}
```
### Step 3 Modify the resource identifier

Change the user ID from 1001 to 1002 while keeping User A's authentication token unchanged.

Modified request:

GET /api/v1/users/1002/profile HTTP/1.1

Host: \<application-host>

Authorization: Bearer \<USER\_A\_TOKEN>

Accept: application/json

### Step 4 Analyze the server response

Forward the modified request and inspect the response.

If the application returns User B’s actual profile information instead of denying access, it indicates a potential authorization bypass.

Example vulnerable response:

HTTP/1.1 200 OK

Content-Type: application/json

```
{
  "user_id": 1002,
  "name": "Test User B",
  "email": "userb@example.com",
  "account_type": "standard"
}
```
### Step 5 Validate the authorization weakness

Repeat the test using only resources belonging to controlled test accounts.

Verify that:

- User A can access User B’s resources without authorization.
- The server does not enforce resource ownership.
- The response contains information that should only be accessible to the resource owner.
- The behavior is reproducible.

Do not enumerate production user IDs or access unrelated users’ personal information.

### 4. Security Impact

**Unauthorized Information Disclosure:** Attackers may access personal information belonging to other application users.

**Privacy Violation:** Sensitive information, including email addresses, contact details, profile information, and account-related records, may be exposed.

**Cross-Account Data Access:** An authenticated user may access resources belonging to multiple users by manipulating object identifiers.

**Potential Account Manipulation:** If the same authorization weakness affects modification endpoints, attackers may be able to modify another user’s information.

**Business and Regulatory Impact:** Unauthorized access to personal information may result in privacy violations, regulatory exposure, and reputational damage.

**Horizontal Privilege Escalation:** A low-privileged user may access resources belonging to another user with equivalent privileges.

### 5. Root Cause Analysis

The likely root cause is insufficient server-side authorization validation when processing requests involving user-controlled object identifiers.

Potential contributing factors include:

1. Missing resource ownership verification.
2. Reliance on client-supplied user IDs.
3. Inadequate object-level authorization checks.
4. Inconsistent authorization enforcement across API endpoints.
5. Failure to implement centralized access-control mechanisms.

The application should validate both the authenticated user’s identity and their authorization to access the requested resource before returning or modifying any data.

### 6. Remediation

1. Implement server-side authorization checks for every object-level API operation.
2. Verify resource ownership before returning sensitive information.
3. Derive the authenticated user’s identity from the validated session or access token rather than trusting client-supplied identifiers.
4. Implement centralized authorization middleware.
5. Apply object-level access controls across GET, POST, PUT, PATCH, and DELETE operations.
6. Follow the principle of least privilege.
7. Return HTTP 403 Forbidden or an appropriate HTTP 404 Not Found response when unauthorized resources are requested.
8. Conduct authorization testing across all API endpoints that accept object identifiers.
9. Implement automated security tests to identify horizontal and vertical privilege-escalation vulnerabilities.
10. Review existing API endpoints for similar authorization weaknesses.
