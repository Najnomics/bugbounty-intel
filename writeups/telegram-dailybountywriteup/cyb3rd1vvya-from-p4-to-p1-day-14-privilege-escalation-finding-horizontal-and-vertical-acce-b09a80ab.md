# From P4 to P1

- **Source URL:** https://medium.com/@cyb3rD1vvya/from-p4-to-p1-day-14-privilege-escalation-finding-horizontal-and-vertical-access-control-2e98c93f3f69
- **Fetched from:** https://web.archive.org/web/20261119192249/https://medium.com/@cyb3rD1vvya/from-p4-to-p1-day-14-privilege-escalation-finding-horizontal-and-vertical-access-control-2e98c93f3f69
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14973 (id 14973)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From P4 to P1: Day 14 — Privilege Escalation: Finding Horizontal and Vertical Access Control Vulnerabilities

**Series:** From P4 to P1

**Day:** 14 of 30

**Topic:** Privilege Escalation in Web Applications

**Category:** Web Application Security | Access Control

## 1. Introduction

Imagine registering on a web application as a normal user.

You can view your profile, update your information, and access your own dashboard.

But the application also has administrator functionality that should only be available to privileged users.

What happens if you discover that your normal account can access an administrative endpoint, modify another user’s permissions, or perform actions reserved for administrators?

This is where **Privilege Escalation** becomes important.

Privilege escalation occurs when a user gains permissions or capabilities beyond those they are authorized to have.

In web applications, this commonly happens because of broken access control, improper role validation, insecure API endpoints, or missing authorization checks.

For bug bounty hunters, privilege escalation findings can have significant impact because they may expose administrative functionality, sensitive data, or critical application operations.

Let’s understand how to identify, validate, and report privilege escalation vulnerabilities responsibly.

## 2. What Is Privilege Escalation?

Privilege escalation occurs when an attacker gains access to functionality or permissions beyond their intended authorization level.

Applications commonly have different roles, such as:

- Guest
- Registered User
- Support Agent
- Manager
- Administrator
- Super Administrator

Each role should have clearly defined permissions.

For example:

FunctionalityNormal UserAdministratorView own profileAllowedAllowedUpdate own profileAllowedAllowedView all usersRestrictedAllowedManage user accountsRestrictedAllowedChange user rolesRestrictedAllowedAccess admin settingsRestrictedAllowed

If a normal user can perform an administrator-only action without authorization, the application may have a privilege escalation vulnerability.

## 3. Types of Privilege Escalation

There are two major types of privilege escalation in web applications.

## A. Horizontal Privilege Escalation

Horizontal privilege escalation occurs when a user accesses another user’s resources or performs actions using another user’s privileges at the same authorization level.

Example:

- User A accesses User B’s private documents.
- User A modifies User B’s profile.
- User A views another user’s account information.

This is closely related to IDOR and Broken Object-Level Authorization (BOLA).

**Example:**

```
GET /api/users/102/profile HTTP/1.1
Host: example.com
Cookie: session=USER_A_SESSION
```
If User A can access User B’s profile without permission, this indicates an object-level authorization weakness.

## B. Vertical Privilege Escalation

Vertical privilege escalation occurs when a lower-privileged user gains access to functionality reserved for a higher-privileged role.

Example:

- Normal user accesses administrator endpoints.
- Normal user performs restricted management actions.
- Normal user changes their own role to administrator.
- Normal user accesses privileged application settings.

**Example:**

```
GET /api/admin/users HTTP/1.1
Host: example.com
Cookie: session=NORMAL_USER_SESSION
```
If the application returns administrative data to an ordinary user, this may indicate vertical privilege escalation.

The key difference:

- Horizontal: Accessing another user’s resources at a similar privilege level.
- Vertical: Accessing functionality belonging to a higher privilege level.

## 4. Where Should Bug Bounty Hunters Look?

Privilege escalation can appear in different parts of an application.

## A. Administrative Endpoints

Look for routes related to:

```
/admin
/admin/users
/admin/settings
/api/admin
/api/manage
/api/roles
```
Discovering an endpoint does not mean it is vulnerable.

The important question is whether the backend properly checks the user’s permissions.

## B. Role Management APIs

Look for functionality involving:

- User roles
- Account permissions
- Organization membership
- Team administration
- Access-level changes

Example request:

```
PATCH /api/users/profile HTTP/1.1
Host: example.com
Content-Type: application/json
```
```
{
  "name": "Test User"
}
```
Review whether the server accepts unauthorized changes to protected role or permission properties.

## C. Hidden or Restricted Buttons

Sometimes the frontend hides administrative functionality from normal users.

However, hiding a button is not an authorization control.

Test whether the corresponding backend endpoint independently enforces permissions.

## D. HTTP Method Variations

An endpoint may restrict one HTTP method but accidentally allow another.

For example:

```
GET /api/admin/users
POST /api/admin/users
PUT /api/admin/users/102
DELETE /api/admin/users/102
```
Only test methods and actions that are permitted by the program. Avoid destructive operations.

## E. Organization and Tenant Management

Applications with multiple organizations may have roles such as:

- Organization Member
- Organization Manager
- Organization Owner

Check whether users can access management functions outside their assigned organization or role.

## F. API Functionality

Do not focus only on frontend pages.

Review API endpoints that perform privileged operations, such as:

- User management
- Role assignment
- Account suspension
- Configuration changes
- Billing administration
- Integration management

## 5. Practical Privilege Escalation Testing Methodology

Always test within authorized scope. Use test accounts and avoid modifying real user accounts or production data.

## Step 1: Create Accounts With Different Roles

If the program permits multiple accounts, create:

- User A: Normal user
- User B: Administrator or another authorized test role

Document what each account is allowed to do.

Do not attempt to obtain real administrator credentials or elevate an account outside the program’s authorization.

## Step 2: Map Role-Based Functionality

Log in with each authorized account and identify the available functionality.

Record:

- Accessible pages
- API endpoints
- Available actions
- Account permissions
- Role-specific features

This gives you a baseline for comparison.

## Step 3: Intercept Requests Using Burp Suite

For example, an administrator may perform a user-management operation:

```
POST /api/admin/users/1042/disable HTTP/1.1
Host: example.com
Cookie: session=ADMIN_TEST_SESSION
```
Record the request and understand which endpoint performs the action.

## Step 4: Test With a Lower-Privileged Account

Using your normal test account, request the same endpoint without performing a destructive action.

## Get cyb3rD1vvy@’s stories in your inbox

Join Medium for free to get updates from this writer.

For example, test a read-only administrative endpoint:

```
GET /api/admin/users HTTP/1.1
Host: example.com
Cookie: session=NORMAL_USER_SESSION
```
Observe whether the application:

- Denies access.
- Returns an authorization error.
- Redirects to a permitted page.
- Exposes restricted information.

A successful response should be examined carefully to determine whether it actually contains protected information.

## Step 5: Review Role Assignment Controls

Inspect profile and account-management requests.

For example:

```
PATCH /api/users/me HTTP/1.1
Host: example.com
Content-Type: application/json
```
```
{
  "name": "Test User"
}
```
Determine whether protected role or permission fields are accepted from unauthorized users.

Do not attempt to assign real administrative privileges. Use an explicitly authorized test environment or a harmless validation method.

## Step 6: Validate the Security Boundary

A strong finding should demonstrate that:

1. The test account has a lower privilege level.
2. The requested functionality is restricted to a higher role.
3. The backend processes the request.
4. The application does not enforce the required authorization.
5. The response or resulting behavior demonstrates the unauthorized capability.

## Step 7: Document the Evidence

Capture:

- Account role and permissions.
- Original request.
- Modified request, if applicable.
- Response status and content.
- Evidence of the restricted functionality.
- Expected versus actual behavior.

Avoid exposing real user data in screenshots or reports.

## 6. Common Privilege Escalation Scenarios

## A. Administrative API Access

A normal user can access an endpoint intended only for administrators.

Potential impact: Unauthorized access to administrative information or functions.

## B. Unauthorized Role Modification

An application allows a user to modify protected role or permission properties.

Potential impact: A user may gain additional privileges if the change is actually persisted and enforced.

## C. Missing Function-Level Authorization

The frontend restricts administrative features, but the backend does not enforce the same restriction.

Potential impact: Unauthorized execution of privileged operations.

## D. Organization-Level Privilege Escalation

A user can access management functionality belonging to another organization or tenant.

Potential impact: Cross-organization data exposure or unauthorized administration.

## E. Support-to-Admin Privilege Escalation

An account with limited support permissions can access functionality reserved for administrators.

Potential impact: Unauthorized management of users, settings, or sensitive application operations.

## 7. Common False Positives and Mistakes

Not every unusual response indicates privilege escalation.

Avoid these mistakes:

**1. Assuming hidden endpoints are vulnerable**

An endpoint may be publicly discoverable but still correctly protected by server-side authorization.

**2. Confusing frontend restrictions with backend authorization**

A hidden button is not proof of a vulnerability. Validate the backend behavior.

**3. Treating HTTP 200 as proof of access**

A successful status code may contain an error message or empty response. Inspect the actual result.

**4. Reporting role fields without persistence**

Sending `"role":"admin"` in a request is not proof of privilege escalation. Confirm whether the unauthorized change was accepted and affected actual permissions, using only authorized test resources.

**5. Confusing IDOR with vertical escalation**

Accessing another user’s object is usually horizontal access control failure. Accessing administrator-only functionality is vertical privilege escalation.

**6. Ignoring organization boundaries**

A user may have administrative rights in one organization but not another. Validate the correct authorization context.

**7. Performing destructive tests**

Do not disable accounts, delete users, change real permissions, or modify production settings without explicit authorization.

## 8. Example Vulnerability Report

## Title

Vertical Privilege Escalation Through Missing Function-Level Authorization in Administrative API

**Severity:** Depends on the demonstrated functionality and impact.

**Category:** Broken Access Control / Privilege Escalation

**CWE:** CWE-862 — Missing Authorization

**Additional CWE:** CWE-863 — Incorrect Authorization

**OWASP Mapping:** OWASP Top 10:2021 — A01: Broken Access Control

**API Mapping:** OWASP API Security Top 10:2023 — API5: Broken Function Level Authorization (BFLA)

## Description

During the security assessment, an authorization weakness was identified in an administrative API endpoint.

The endpoint is intended to provide functionality restricted to privileged users. However, a lower-privileged test account was able to access the endpoint without the expected server-side authorization enforcement.

Testing demonstrated that the application did not consistently verify the authenticated user’s role before processing the restricted request.

This may allow users with insufficient privileges to access administrative functionality.

## Steps to Reproduce

1. Create or use an authorized normal test account.
2. Identify an administrative endpoint through normal application functionality or authorized testing.
3. Authenticate using the normal test account.
4. Intercept the request using Burp Suite.
5. Send the request to the administrative endpoint.
6. Observe whether the application processes the request.
7. Verify whether the returned information or functionality is actually restricted to administrators.

## Impact

An attacker with a normal account may be able to access functionality intended for higher-privileged users.

Depending on the affected endpoint, this could result in unauthorized administrative information disclosure, account management capabilities, or changes to application settings.

The severity should reflect the actual permissions and impact demonstrated.

## Remediation

- Enforce role-based authorization on the server.
- Validate permissions for every privileged API operation.
- Apply function-level access control consistently.
- Do not rely on frontend visibility or hidden buttons.
- Validate organization and tenant context.
- Use least-privilege access policies.
- Protect sensitive role and permission properties from unauthorized modification.
- Add automated authorization regression tests

## 9. Developer Checklist: Preventing Privilege Escalation

- Enforce authorization on every backend endpoint.
- Implement server-side role-based access control.
- Validate permissions for each sensitive operation.
- Prevent unauthorized role changes.
- Apply organization-level access restrictions.
- Avoid relying on frontend controls.
- Apply least-privilege principles.
- Log sensitive administrative operations.
- Test access using multiple roles.
- Add authorization regression tests.

## 10. Useful Tools for Privilege Escalation Testing

ToolPurposeBurp SuiteIntercept and modify requestsAutorizeAssist with authorization testingRepeaterManually validate endpoint accessPostmanTest API authorization behaviorBrowser Developer ToolsInspect frontend requestscurlSend controlled HTTP requests

Automated tools can help identify suspicious behavior, but manually validate every finding before reporting it.

## 11. Final Thoughts

Privilege escalation is one of the most important areas of web application security because it challenges the application’s authorization model.

A user should only be able to access the data and functionality assigned to their role.

For bug bounty hunters, the goal is to understand the application’s roles, identify restricted functionality, and prove that the backend fails to enforce the intended permission boundary.

Remember:

**Having access to an endpoint does not mean you are authorized to use it.**

A strong privilege escalation report should demonstrate the account’s original role, the restricted functionality, the missing authorization check, and the actual security impact.

Always use controlled accounts and avoid modifying real user data.

## Tomorrow: Day 15 — Business Logic Vulnerabilities

Next, we will explore how applications can be abused through flaws in their intended workflows, even when traditional security controls appear to be working.

**From P4 to P1 — Keep learning. Keep testing. Keep reporting responsibly.**
