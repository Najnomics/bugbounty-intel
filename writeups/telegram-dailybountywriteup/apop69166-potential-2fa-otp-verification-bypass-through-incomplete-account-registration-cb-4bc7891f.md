# Potential 2FA / OTP Verification Bypass Through Incomplete Account Registration

- **Source URL:** https://medium.com/@apop69166/potential-2fa-otp-verification-bypass-through-incomplete-account-registration-cb34314e78df
- **Fetched from:** https://medium.com/feed/@apop69166
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15049 (id 15049)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
السلام عليكم

### 1. Executive Summary

During security testing of the account registration functionality, I identified a potential flaw in the server-side registration and validation workflow that may allow an account to be created or partially persisted despite validation errors in user-supplied fields.

The issue was observed while submitting registration requests containing invalid HTML tags and special characters in the first\_name and last\_name fields.

The server correctly returned validation errors for these fields. However, subsequent requests using the same email address produced an additional error indicating that the email address was already associated with an existing account.

This behavior raised concerns that the registration process might have partially processed or persisted account data despite returning a validation failure.

After correcting the first\_name and last\_name values and resubmitting the registration request, registration succeeded. During the subsequent authentication flow, I was able to access the account without entering the OTP that was expected as part of the verification process.

This suggests a potential inconsistency between account creation, validation, and OTP verification states.

### 2. Vulnerability Description

The suspected root cause is improper handling of registration errors and incomplete transaction validation.

Specifically, the application appears to validate individual user fields and return errors when invalid values are supplied. However, the email address may be processed or persisted independently of the validation result for the remaining fields.

As a result, the application may enter an inconsistent account state:

1. The registration request contains an email address, password, and invalid name fields.
2. The server detects invalid first\_name and last\_name values and returns validation errors.
3. Despite the validation failure, subsequent requests indicate that the email address is already associated with an existing account.
4. The user corrects the invalid name fields and resubmits the registration request.
5. Registration succeeds.
6. The expected OTP verification step is not completed, yet access to the account is obtained.

The observed behavior raises the possibility that account creation and verification are not handled as one atomic operation, or that authentication state is established before OTP verification is completed.

**Important:** The partial account creation and its causal relationship to the OTP bypass are hypotheses based on the observed sequence. Database persistence and verification-state transitions have not yet been independently confirmed.

### 3. Steps to Reproduce

### Step 1 — Submit a registration request with invalid name fields

Intercept the account registration request using Burp Suite.

Modify the following fields:

- first\_name: Insert HTML tags and special characters.
- last\_name: Insert invalid HTML content.
- email: Use a test email address.
- password: Use a valid test password.

Example request body:

```
{
  "user": {
    "first_name": "<ul><li>Coffee</li><li>Tea</li><li>Milk</li></ul>",
    "last_name": "<img>",
    "email": "REDACTED_TEST_EMAIL",
    "password": "REDACTED"
  }
}
```
### Step 2 — Observe the validation response

The server returns a validation error indicating that the first and last name fields contain unsupported special characters.

Example response based on the observed behavior:

```
{
  "error": {
    "type": "request_error",
    "code": "invalid_field",
    "detail": "Request doesn't pass validation.",
    "errors": [
      {
        "field": "user.first_name",
        "message": "The user.first_name must not be longer than 50 characters and must not include special characters."
      },
      {
        "field": "user.last_name",
        "message": "The user.last_name must not be longer than 50 characters and must not include special characters."
      }
    ]
  }
}
```
### Step 3 — Resubmit the request

Submit another registration request using the same email address and invalid name fields.

The response now includes an additional validation error associated with:

user.email

The returned message indicates that the email may be invalid or already associated with an existing account.

This is an important observation because the application appears to recognize the email as already associated with an account even though the previous registration attempt returned validation errors.

### Step 4 — Correct the invalid fields

Modify the registration request by replacing the invalid values with ordinary names:

```
{
  "user": {
    "first_name": "Ahmed",
    "last_name": "Ashraf",
    "email": "REDACTED_TEST_EMAIL",
    "password": "REDACTED"
  }
}
```
Resubmit the request.

The registration process now succeeds.

### Step 5 — Observe the OTP verification flow

After successful registration, the application initiates an OTP verification step.

However, without entering or submitting the expected OTP, I was able to proceed to the account and access it.

This indicates a potential OTP verification enforcement failure.

The exact authentication state and session behavior should be verified to establish whether the OTP was genuinely bypassed.

### 4. Actual Result

- The application returns validation errors for invalid first and last name fields.
- A subsequent request reports that the email is already associated with an existing account.
- Correcting the name fields allows registration to succeed.
- The expected OTP verification step is not completed.
- Access to the account is obtained without submitting the OTP.

### 5. Expected Result

The application should:

- Validate all registration fields before committing account creation.
- Reject the entire registration operation if any required field fails validation.
- Avoid creating partially registered or inconsistent account records.
- Maintain a clear distinction between registered, pending-verification, and verified accounts.
- Prevent authenticated access to protected resources until the required OTP verification is successfully completed.
- Never establish a fully authenticated session before the required verification checks have passed.

### 6. Potential Security Impact

If confirmed, this vulnerability could result in:

- Bypassing the intended OTP verification requirement.
- Access to accounts without completing the required verification process.
- Inconsistent account registration and verification states.
- Potential unauthorized access to protected account functionality.

The actual impact depends on which resources are accessible before and after OTP verification.

### 7. Suspected Root Cause

The suspected underlying issue is improper sequencing and enforcement of registration and verification operations.

Possible contributing weaknesses include:

1. Partial persistence of registration data before all validation checks have completed.
2. Failure to roll back account creation when validation fails.
3. Inconsistent handling of account registration states.
4. Establishment of an authenticated session before successful OTP verification.
5. Missing server-side enforcement of OTP verification on protected endpoints.

These are potential explanations, not confirmed implementation details.

### 8. Recommended Remediation

- Implement atomic account registration: all required validation must pass before committing the account.
- Ensure failed registration attempts cannot leave usable or partially authenticated accounts.
- Introduce explicit account states such as pending\_verification and verified.
- Enforce OTP verification server-side before issuing a fully authenticated session.
- Validate account verification status on every protected endpoint.
- Ensure registration retries cannot accidentally promote an unverified account to a verified state.
- Add regression tests covering invalid registration fields, repeated registration attempts, and incomplete OTP verification.

### 9. Evidence

The following evidence was collected during testing:

- Burp Suite Repeater screenshots showing invalid first\_name and last\_name values.
- Server responses containing validation errors for the affected fields.
- A subsequent response indicating that the email address was already associated with an existing account.
- A successful registration attempt after correcting the name fields.
- The subsequent OTP verification and account access behavior.

Additional raw HTTP requests and responses should be attached to demonstrate the complete authentication sequence.

### 10. Conclusion

The observed behavior suggests a potential security flaw in the account registration and OTP verification workflow.

The most significant concern is that the application may process or persist account information despite returning validation errors, potentially resulting in an inconsistent registration state.

After correcting the invalid fields, registration succeeded, and account access was obtained without completing the expected OTP verification step.

Further investigation is required to establish whether partial account persistence directly causes the OTP bypass or whether these are two related but independent security weaknesses.

The application should ensure that registration, account-state transitions, and OTP verification are consistently enforced before granting authenticated access.
