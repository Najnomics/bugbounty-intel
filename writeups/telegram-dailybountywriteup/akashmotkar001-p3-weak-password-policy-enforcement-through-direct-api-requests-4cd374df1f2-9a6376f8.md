# P3 Weak Password Policy Enforcement Through Direct API Requests

- **Source URL:** https://medium.com/@akashmotkar001/p3-weak-password-policy-enforcement-through-direct-api-requests-4cd374df1f2d?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@akashmotkar001
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15002 (id 15002)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Severity:** P3 Medium 

**Vulnerability Type:** Improper Input Validation / Weak Authentication Controls

**CWE:**

- CWE-521 — Weak Password Requirements
- CWE-20 — Improper Input Validation
- CWE-602 — Client-Side Enforcement of Server-Side Security

**OWASP:** A07 — Authentication Failures

### 1. Description

The application’s password-change functionality may enforce password complexity requirements through client-side validation without consistently enforcing the same requirements on the backend.

During security testing, an authenticated user may be able to bypass password-strength restrictions by directly submitting a crafted API request rather than using the application’s normal interface.

For example, the frontend may require a minimum password length, uppercase and lowercase characters, numbers, and special characters. However, if the backend does not independently validate these requirements, it may accept passwords that do not satisfy the application’s documented password policy.

This weakness can result in users setting easily guessable passwords, reducing the effectiveness of the application’s authentication controls.

### 2. Affected Component

**Component:** Account Management / Password Change API

**HTTP Method:** POST / PUT / PATCH

**Affected Functionality:** Password modification

**Authentication Required:** Yes

### 3. Steps to Reproduce

### Prerequisites

- An authorized test account.
- Burp Suite.
- Access to the account password-change functionality.

### Step 1 Access password settings

Log in using a controlled test account and navigate to the password-change page.

### Step 2 Identify the password policy

Review the password requirements displayed by the application, such as minimum length and character complexity.

### Step 3 Intercept the password-change request

Submit a valid password change and intercept the request using Burp Suite.

Example:

POST /api/v1/account/change-password HTTP/1.1

Host: \<application-host>

Authorization: Bearer \<TEST\_TOKEN>

Content-Type: application/json

```
{
  "current_password": "<CURRENT_TEST_PASSWORD>",
  "new_password": "StrongPassword@123"
}
```
### Step 4 Modify the password value

Replace the new password with a value that violates the application’s stated policy.

Example:

```
{
  "current_password": "<CURRENT_TEST_PASSWORD>",
  "new_password": "123"
}
```
### Step 5 Forward the modified request

Send the request to the backend and inspect the response.

Determine whether the server rejects the password or accepts the modification.

### Step 6 Verify the result

Using the controlled test account, attempt authentication with the newly configured password.

A successful password change using a policy-violating password confirms that backend policy enforcement is missing or inconsistent.

### 4. Security Impact

**Weak Password Adoption:** Users may be able to configure passwords that are easier to guess or crack.

**Reduced Authentication Security:** Weak password requirements can reduce resistance to password guessing and credential-stuffing attacks.

**Inconsistent Security Controls:** The backend may permit operations that the application’s interface explicitly prohibits.

**Increased Account Compromise Risk:** If weak passwords are accepted, accounts may become more susceptible to password-based attacks.

### 5. Root Cause Analysis

The likely root cause is insufficient server-side enforcement of password complexity requirements.

The application may rely on frontend validation or fail to apply consistent password-policy rules across all password-management endpoints.

Security requirements must be enforced by the backend because client-side validation can be bypassed.

### 6. Remediation

1. Enforce password requirements on the server side.
2. Apply consistent validation across registration, password changes, and password-reset workflows.
3. Use a secure password policy aligned with current authentication guidance.
4. Screen new passwords against commonly used and compromised password lists.
5. Avoid relying exclusively on character-composition rules.
6. Provide clear validation errors when password requirements are not satisfied.
7. Add automated tests for direct API requests containing invalid passwords.

### 7. Classification

AttributeClassificationVulnerabilityPassword Policy Enforcement BypassSeverityP3 — MediumCWECWE-521, CWE-20OWASPA07 — Authentication FailuresAttack VectorNetworkPrivileges RequiredLowUser InteractionNoneStatusIllustrative — Requires Validation
