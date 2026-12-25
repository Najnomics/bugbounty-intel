# P3 Sensitive Information Exposed Through Android Application Logs (Logcat)

- **Source URL:** https://medium.com/@akashmotkar001/p3-sensitive-information-exposed-through-android-application-logs-logcat-d835c7a8eb3a
- **Fetched from:** https://medium.com/feed/@akashmotkar001
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15059 (id 15059)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Severity:** P3 Medium (subject to demonstrated sensitivity and accessibility of logged information)

**Vulnerability Type:** Sensitive Information Disclosure / Insecure Logging

**CWE:**

- CWE-532 — Insertion of Sensitive Information into Log File
- CWE-200 — Exposure of Sensitive Information to an Unauthorized Actor
- CWE-922 — Insecure Storage of Sensitive Information

**OWASP:** OWASP MASVS — MASVS-STORAGE / OWASP Mobile Top 10 — M9: Insecure Data Storage (2016 taxonomy).

### 1. Description

The Android application may disclose sensitive information through system and application-generated log messages during normal execution.

Android applications commonly use logging mechanisms such as Log.d(), Log.i(), Log.w(), and Log.e() to record debugging information, application events, API communication details, and exception messages.

However, if sensitive information is included in these log messages, it may become accessible through Android’s logging infrastructure under certain device configurations and application privilege conditions.

During dynamic security testing, application logs may reveal information such as authentication tokens, user identifiers, email addresses, API request parameters, session-related information, or backend response data.

If sensitive information is logged without appropriate sanitization, an attacker with sufficient local access or logging privileges may potentially retrieve information that should remain confidential.

The issue becomes more significant when authentication credentials, access tokens, or other reusable secrets are exposed through application logging.

Even when the application correctly implements encrypted network communication and secure local storage, sensitive information written to logs may introduce an additional information disclosure channel.

### 2. Affected Component

**Component:** Android Application Logging Mechanism

**Platform:** Android

**Affected Functionality:**

- Authentication and login operations
- API request and response processing.
- User profile operations.
- Session management.
- Exception handling.
- Application debugging and diagnostics.

**Authentication Required:** Depends on the affected functionality.

**Attack Vector:** Local information disclosure through Android logging infrastructure.

### 3. Steps to Reproduce

### Prerequisites

- Android test device or emulator.
- ADB installed.
- Authorized application installation.
- Burp Suite (optional).

### Step 1 Identify the application package

Determine the package name of the installed application.

adb shell pm list packages | grep -i \<app-name>

Example:

adb shell pm path com.example.application

### Step 2 Monitor Android application logs

Connect the Android device to the testing workstation and execute:

adb logcat -c

Start capturing application logs:

adb logcat -v time > application\_logs.txt

### Step 3 Perform normal application operations

Open the application and perform common functionality using an authorized test account.

Examples:

- User authentication.
- Password recovery.
- Profile retrieval.
- API communication.
- Transaction history access.
- Session refresh.

### Step 4 Identify application-generated log entries

Stop the log capture and search for potentially sensitive information.

grep -iE "token|password|authorization|bearer|email|session|apikey" application\_logs.txt

Review the identified entries and determine whether they contain actual sensitive values rather than generic debugging messages.

### Step 5 Analyze exposed information

Look for sensitive information such as:

- JWT access tokens.
- Refresh tokens.
- Authentication headers.
- User email addresses.
- Session identifiers.
- API keys.
- Sensitive API response data.
- Personally identifiable information.

Example of an insecure logging implementation:

```
Log.d("API_RESPONSE",
      "Authorization: Bearer " + accessToken);
```
Illustrative exposed log:

D/API\_RESPONSE: Authorization: Bearer eyJhbGciOi...

### Step 6 Validate accessibility and impact

Determine whether the sensitive log entries can be accessed by an unauthorized application or user under the relevant Android version and privilege model.

Verify:

1. Whether the information is genuinely sensitive.
2. Whether the values remain valid.
3. Whether the logs are accessible outside the application’s intended security boundary.
4. Whether the information can be retrieved without elevated privileges.
5. Whether the issue persists in the production application build.

Do not assume that visibility through ADB on a debugging workstation means ordinary third-party applications can access the same logs.

### 4. Security Impact

**Authentication Information Disclosure:** If valid access or refresh tokens are recorded in logs, unauthorized parties with access to those logs may potentially obtain authenticated application access.

**Personally Identifiable Information Exposure:** User information, including email addresses and account identifiers, may be disclosed through application logging.

**Session Security Compromise:** Exposure of reusable session identifiers may weaken the application’s session-management security.

**API Information Disclosure:** Request and response logging may reveal sensitive backend communication details.

**Privacy Risks:** Sensitive user activities and account-related information may become visible to individuals with access to device logs.

**Further Attack Opportunities:** Disclosed credentials or tokens may facilitate additional attacks against application functionality.

### 5. Root Cause Analysis

The likely root cause is insufficient sanitization and protection of application-generated log messages.

Potential contributing factors include:

1. Logging authentication tokens and session identifiers.
2. Logging complete API request and response bodies.
3. Retaining verbose debugging statements in production builds.
4. Logging sensitive exception details.
5. Missing centralized logging sanitization.
6. Inadequate separation between development and production logging configurations.
7. Insufficient review of third-party SDK logging behavior

### 6. Remediation

1. Remove authentication tokens, passwords, and other secrets from application logs.
2. Implement centralized logging sanitization.
3. Avoid logging complete API request and response bodies.
4. Disable unnecessary verbose debugging in production builds.
5. Mask sensitive information before generating diagnostic logs.
6. Avoid logging authorization headers and session identifiers.
7. Review logging behavior of integrated third-party SDKs.
8. Ensure exception messages do not expose confidential information
9. Apply appropriate Android production build configurations.
10. Conduct dynamic security testing to identify sensitive information disclosure through Logcat.
