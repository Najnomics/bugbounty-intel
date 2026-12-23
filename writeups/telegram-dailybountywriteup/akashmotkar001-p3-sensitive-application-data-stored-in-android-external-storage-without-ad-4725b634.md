# P3 Sensitive Application Data Stored in Android External Storage Without Adequate Protection

- **Source URL:** https://medium.com/@akashmotkar001/p3-sensitive-application-data-stored-in-android-external-storage-without-adequate-protection-63756ad9085a
- **Fetched from:** https://medium.com/feed/@akashmotkar001
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15057 (id 15057)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Severity:** P3 — Medium 

**Vulnerability Type:** Insecure Data Storage / Sensitive Information Disclosure

**CWE:**

- CWE-922 — Insecure Storage of Sensitive Information
- CWE-200 — Exposure of Sensitive Information to an Unauthorized Actor
- CWE-312 — Cleartext Storage of Sensitive Information

**OWASP:** OWASP MASVS — MASVS-STORAGE / OWASP Mobile Top 10 — M9: Insecure Data Storage (2016 taxonomy).

### 1. Description

The Android application may store sensitive application-related information within externally accessible device storage without implementing adequate protection mechanisms.

During static and dynamic security testing, application-generated files, cached responses, exported documents, logs, or temporary data may be identified within shared external storage locations.

Unlike application-private internal storage, shared external storage may be accessible to other applications depending on Android version, storage permissions, target SDK, and scoped-storage restrictions.

If sensitive information is stored in these locations without encryption or appropriate access controls, another application with sufficient storage access or a user with local device access may be able to retrieve the stored information.

Potentially exposed information may include:

- Authentication-related information.
- User profile details.
- API response data.
- Application-generated reports.
- Cached documents.
- Personally identifiable information (PII).
- Transaction-related information.

The security impact depends on the sensitivity of the stored information and the accessibility of the affected files.

### 2. Affected Component

**Component:** Android Application Storage Mechanism

**Platform:** Android

**Affected Functionality:**

- External storage.
- Application cache.
- Downloaded documents.
- Temporary files.
- Application-generated logs.
- Exported API responses.

**Authentication Required:** Depends on the affected functionality.

**Attack Vector:** Local access to inadequately protected application files.

### 3. Steps to Reproduce

### Prerequisites

- Android test device or emulator.
- ADB (Android Debug Bridge).
- JADX or another APK analysis tool.
- Authorized application installation.
- Burp Suite (optional, for identifying cached API responses).

### Step 1 Identify the application package

Determine the installed application’s package name.

adb shell pm list packages | grep -i \<app-name>

Example:

adb shell pm path com.example.application

### Step 2 Inspect application storage locations

Inspect commonly used external storage locations.

adb shell ls -la /sdcard/Android/data/com.example.application/

Also inspect application-created directories under shared storage:

adb shell find /sdcard/ -type f 2>/dev/null

Focus on files created or modified by the application during normal usage.

### Step 3 Perform application operations

Log in using an authorized test account and perform normal application operations.

Examples:

- View the user profile.
- Access account information.
- Retrieve transaction history.
- Download an application-generated document.
- Use application functionality that generates temporary files.

### Step 4 Identify sensitive files

Repeat the storage inspection and identify newly created or modified files.

Example:

adb shell ls -lah /sdcard/Android/data/com.example.application/files/

Look for:

- .json
- .xml
- .txt
- .log
- .db
- Other application-generated files.

### Step 5 Inspect file contents

Where access is permitted, retrieve controlled test files for examination.

adb pull /sdcard/Android/data/com.example.application/files/ ./app\_files/

Inspect the files for sensitive information.

Example:

grep -RniE "token|password|authorization|email|account" ./app\_files/

### Step 6 Validate the security impact

Determine whether the identified files contain sensitive information and whether they can be accessed outside the application’s intended security boundary.

Verify:

1. Whether sensitive information is stored in plaintext.
2. Whether another application or unauthorized local user can access the files under the relevant Android configuration.
3. Whether the information remains accessible after logout.
4. Whether sensitive data persists after the application session ends.

### 4. Security Impact

**Sensitive Information Disclosure:** Application-generated files may expose personal or account-related information.

**Authentication Data Exposure:** If session tokens or authentication credentials are stored in accessible files, unauthorized parties may potentially reuse them.

**Privacy Risks:** Cached profile information, documents, and transaction-related data may expose confidential user information.

**Local Data Exposure:** Other applications with sufficient permissions or local device access may retrieve inadequately protected shared files.

**Persistent Data Exposure:** Sensitive files may remain on the device even after logout or completion of application operations.

**Further Attack Opportunities:** Disclosed information may support additional attacks against the application or associated user accounts.

### 5. Root Cause Analysis

The likely root cause is inadequate implementation of Android secure-storage practices.

Potential contributing factors include:

1. Storing sensitive information in shared external storage.
2. Writing API responses to files without encryption.
3. Failing to remove temporary sensitive files.
4. Storing authentication-related information in application-generated logs
5. Missing data classification and storage controls
6. Insufficient implementation of secure data lifecycle management.
7. Failure to validate storage accessibility across supported Android versions

### 6. Remediation

1. Store sensitive application data in Android application-private internal storage.
2. Avoid storing authentication tokens, passwords, or sensitive user information in shared external storage.
3. Encrypt sensitive files when persistent storage is necessary
4. Use Android Keystore to securely manage encryption keys.
5. Avoid writing sensitive API responses to external storage.
6. Remove temporary files containing sensitive information after their intended use.
7. Implement secure logout procedures that remove session-related cached information.
8. Prevent sensitive information from appearing in application logs.
9. Review storage permissions and scoped-storage implementation.
10. Conduct periodic mobile application security assessments against OWASP MASVS storage requirements.
