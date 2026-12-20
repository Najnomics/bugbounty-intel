# [Web Security Academy] — Server-Side Vulnerabilities / Access Control

- **Source URL:** https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-access-control-906564782917?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821180128/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-access-control-906564782917
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10433 (id 10433)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# \[Web Security Academy\] — Server-Side Vulnerabilities / **Access Control**

In this write-up, I’ll introduce the topic of access control in web applications and walk through a lab that demonstrates a vertical privilege escalation vulnerability. Access control is a crucial security mechanism that ensures users can only access data and functionality appropriate to their roles. Failure to implement proper access control can lead to data leaks, privilege escalation, and full compromise of the application.

# 🧠 What is Access Control?

Access control vulnerabilities occur when an application fails to properly enforce authorization checks. Even if a user is authenticated, they should not be able to perform actions or access resources beyond their permissions. Common issues include missing or improper validation of:

— User roles (admin, regular user, guest)

— Resource ownership (your data vs. someone else’s)

— Operation type (read vs. write)

— HTTP methods (GET, POST, PUT)

# 📚 Common Types of Access Control Vulnerabilities

# 🔼 Vertical Privilege Escalation

A low-privileged user gains access to functionality intended for higher-privileged users (e.g., admin users).


Examples:

— Navigating to a URL like \`/admin\`

— Accessing hidden admin panel found in \`robots.txt\`

# 🔽 Horizontal Privilege Escalation

A user accesses resources that belong to other users while remaining on the same privilege level.


Examples:

— Modifying \`userId=123\` to \`userId=124\`

— Changing a GUID in the URL to view someone else’s data

# 🔁 Combined Privilege Escalation

Escalating from access to another user’s data to gaining higher privileges, such as accessing admin-level functionality.

# ⚙️ Weak Access Control Mechanisms

Some applications rely on weak client-side mechanisms for enforcing access control:

— Hidden form fields (\`\<input type=”hidden” value=”admin”>\`)

— Cookie values like \`role=1\`

— Query parameters like \`?admin=true\`


These approaches are insecure because they can be easily manipulated by the user.

# 🧪 Lab Walkthrough: Vertical Privilege Escalation

Out of all labs in this topic, I chose to walk through one that demonstrates a vertical privilege escalation vulnerability.

# 🔗 Lab Link

# 🎯 Objective

This lab has a user account page that displays the current user’s password in a masked input field.


To solve the lab, retrieve the administrator’s password and use it to delete the user CARLOS.


Log in using the provided credentials: WIENER:PETER

# 🔎 Initial Functionality Analysis

After launching the lab, a basic storefront with a login form is displayed.

# 🔎 Identifying the Vulnerable Parameter

Using the provided credentials, we log in as user \`wiener\`. In the browser, we observe that the URL includes a parameter like \`id=wiener\`.

# 🚨 Vulnerability Test

Intercepting the request in Burp Suite and modifying the \`id\` parameter to \`administrator\`, we can view the password field in the response. The password is masked in the UI, but the raw response reveals the actual value.

We then log in using the administrator credentials and navigate to the admin panel to delete user \`carlos\`.

# ✅ Lab Completion

# 📄 Bug Bounty-Style Report

🛠 Vulnerability: Vertical Privilege Escalation via ID Parameter Manipulation


🔍 Affected Endpoint:

\`GET /account?id=wiener\`


🧪 Steps to Reproduce:

1. Log in with user \`wiener:PETER\`.

2. Intercept the request to \`/account?id=wiener\`.

3. Change the parameter to \`id=administrator\` and forward the request.

4. Extract the administrator’s password from the response body.

5. Log in as administrator and delete user \`carlos\` via the admin panel.


📌 Impact:

— Unauthorized access to sensitive admin credentials.

— Ability to impersonate admin and perform restricted actions.

— Demonstrates lack of server-side authorization enforcement.


✅ Recommendation:

— Perform strict server-side checks to ensure the requested \`id\` matches the authenticated session user.

— Do not expose sensitive fields such as passwords in any response.

— Implement robust role-based access control mechanisms.
