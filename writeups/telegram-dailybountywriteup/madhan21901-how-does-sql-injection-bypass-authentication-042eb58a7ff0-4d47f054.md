# How Does SQL Injection Bypass Authentication?

- **Source URL:** https://medium.com/@madhan21901/how-does-sql-injection-bypass-authentication-042eb58a7ff0
- **Fetched from:** https://medium.com/feed/@madhan21901
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15042 (id 15042)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Vulnerable API Endpoint in OWASP Juice Shop:**

**1. /rest/user/login**

Vulnerability: **Error Based SQL Injection**

Tested the email parameter by appending a single quote (') to the input (e.g., testuser') and sending the modified request through Burp Suite.

The server returned a database-related error, indicating a potential Error-Based SQL Injection vulnerability in the email parameter.

**Note:** The password parameter was also tested with SQL injection payloads, but no vulnerability was identified.

Vulnerability: **Boolean based sql injection**

Sent the payload ' OR '1'='1 in the email parameter to test for Boolean-Based SQL Injection. The application accepted the manipulated input, resulting in an authentication bypass.

**Impact:** An attacker could bypass the login mechanism without valid credentials.

### How Does SQL Injection Bypass Authentication?

The main reason SQL Injection can lead to authentication bypass is the way the application handles authentication.

In a vulnerable design, the application checks only whether the database query returns any result or an empty response. If the query returns any result, the application treats the user as authenticated, without separately verifying the submitted password.

An attacker can manipulate the SQL query using a payload such as ' OR '1'='1 to make the condition evaluate to true. As a result, the query may return a row containing the username, causing the application to treat the user as authenticated and bypass the login check.

**How can this be prevented?**

Use a safer authentication flow:

1. Fetch the user’s stored password hash from the database using a parameterized query.
2. Compare the submitted password with the stored password.
3. Authenticate the user only if the password verification succeeds.

NOTE:

This approach prevents an SQL injection payload from directly satisfying the password verification step. However, SQL injection must still be fixed using parameterized queries. Changing the authentication flow alone does not eliminate the SQL injection vulnerability.
