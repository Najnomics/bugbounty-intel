# IDOR and Broken Access Control

- **Source URL:** https://samadhanshimple.medium.com/idor-and-broken-access-control-a-complete-guide-for-bug-bounty-hunters-by-samadhan-shimple-8e4e7c16cb70
- **Fetched from:** https://samadhanshimple.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Learn how IDOR and Broken Access Control vulnerabilities work, how to identify them using Burp Suite, understand their impact, and report them professionally.**

Access control is one of the most important security features in any web application. It decides what a user can see, access, modify, or delete.

But what happens when an application fails to check whether a user actually has permission to perform an action?

This is where Broken Access Control vulnerabilities come into the picture.

One of the most common examples is IDOR (Insecure Direct Object Reference). It can allow an authenticated user to access another user’s private information simply because the application does not properly verify resource ownership.

In this article, we’ll explore IDOR and Broken Access Control from a bug bounty perspective, including practical examples, vulnerability types, Burp Suite testing methodology, security impact, and prevention techniques.

### 1. What Is Broken Access Control?

Broken Access Control occurs when a web application does not properly enforce restrictions on what authenticated users are allowed to access or perform.

In simple terms, users should only be able to access resources and perform actions that their assigned permissions allow.

For example, imagine an application with three different user roles:

User RolePermissionNormal UserView and manage their own profileManagerManage assigned usersAdministratorManage all users

A normal user should not be able to access administrator functionality.

However, if the application allows a normal user to access an administrator dashboard or modify restricted information, it may contain a Broken Access Control vulnerability.

**Expected behavior:**

- Normal users should access only permitted resources.
- Administrators should have access to administrator functionality.
- Users should not modify records they do not own.

**Vulnerable behavior:**

- Normal users can access administrator pages.
- Users can access other accounts.
- Restricted information can be modified without permission.

Broken Access Control is classified as **A01:2025 — Broken Access Control** in the OWASP Top 10.

### 2. What Is IDOR (Insecure Direct Object Reference)?

IDOR stands for Insecure Direct Object Reference.

It occurs when an application uses a user-controlled identifier to access a resource without properly checking whether the authenticated user has permission to access that resource.

An object can be almost anything in a web application, such as:

- User profiles
- Invoices
- Orders
- Payment records
- Support tickets
- Uploaded documents
- Customer information
- Project records

Let’s understand this with a simple example.

Imagine a website contains the following API endpoint:

GET /api/users/1001/profile

Here, 1001 represents a user ID.

When a user requests this endpoint, the application should verify three things:

1. Who is making the request?
2. Which user’s profile is being requested?
3. Does the authenticated user have permission to access that profile?

If the application only checks whether someone is logged in but does not verify ownership or permissions, an IDOR vulnerability may exist.

**Important:** Changing an ID does not automatically prove an IDOR vulnerability. You must demonstrate that the server actually provides unauthorized access.

### 3. Difference Between IDOR and Broken Access Control

Many beginners confuse IDOR with Broken Access Control because both involve authorization problems.

However, they are not exactly the same.

FeatureIDORBroken Access ControlMeaningUnauthorized access through object referencesFailure to enforce access permissionsScopeMore specificBroader categoryMain issueMissing object-level authorizationMissing or incorrect authorizationExampleAccessing another user’s invoiceAccessing an admin dashboardAPI relevanceVery highVery high

Think of Broken Access Control as the larger security category and IDOR as one specific type of authorization weakness.

**Remember: Every IDOR is an access control problem, but not every Broken Access Control vulnerability is an IDOR.**

### 4. Important Types of IDOR Vulnerabilities

Understanding different IDOR types helps bug bounty hunters identify authorization weaknesses across different application features.

### 4.1 Read-Based IDOR

This happens when a user can view information belonging to another user.

For example, an application stores customer profiles and does not properly verify ownership when retrieving profile information.

A user may be able to access another customer’s private information.

**Potential impact:**

- Personal information exposure
- Customer data disclosure
- Privacy violations

### 4.2 Update-Based IDOR

Update-based IDOR occurs when a user can modify a resource belonging to someone else.

For example, an application allows customers to update their account details but fails to verify whether the selected record belongs to the authenticated user.

**Potential impact:**

- Unauthorized profile modification
- Changes to business records
- Data integrity issues

### 4.3 Delete-Based IDOR

This happens when an application allows a user to delete resources they are not authorized to manage.

For example, a support system may fail to check ownership before processing a ticket deletion request.

**Potential impact:**

- Unauthorized data deletion
- Business disruption
- Loss of important records

### 4.4 File-Based IDOR

File-based IDOR involves unauthorized access to files belonging to another account.

Common examples include:

- PDF invoices
- Private documents
- Uploaded files
- Customer reports

Applications should verify file ownership and access permissions before returning the requested file.

### 4.5 API-Based IDOR / BOLA

BOLA stands for Broken Object Level Authorization.

It is an important API security vulnerability, particularly in REST APIs.

Consider this example:

GET /api/orders/5001

The application should verify whether the authenticated user has permission to access order 5001.

If the API returns another user’s private order information without proper authorization, it may indicate a BOLA vulnerability.

IDOR and BOLA are closely related concepts. Both involve failures to enforce authorization at the object level.

### 4.6 Multi-Tenant IDOR

Multi-tenant IDOR occurs when an application supports multiple organizations but does not properly separate their data.

For example:

- Company A has its own customer records.
- Company B has separate customer records.
- Users from Company A should not access Company B’s private information.

If the application fails to enforce organization-level authorization, users may access resources belonging to another organization.

This can be particularly serious for SaaS platforms.

### 5. Important Types of Broken Access Control

Broken Access Control includes several authorization weaknesses beyond IDOR.

Here are some important types that bug bounty hunters should understand.

### 5.1 Horizontal Privilege Escalation

Horizontal privilege escalation happens when a user accesses another user’s resources while having the same general permission level.

For example, Customer A should only access their own orders.

If Customer A can access Customer B’s private orders, this indicates a possible horizontal authorization failure.

### 5.2 Vertical Privilege Escalation

Vertical privilege escalation occurs when a user gains access to functionality reserved for a higher-privilege role.

For example, a normal user should not have access to administrator functionality.

If the application fails to enforce role-based permissions, a normal user may gain unauthorized access to restricted operations.

### 5.3 Forced Browsing

Forced browsing occurs when restricted pages or resources are accessible without the required authorization.

For example, an application may hide an administrator page from normal users but fail to enforce access restrictions on the server.

Hiding a link from the user interface does not provide security.

### 5.4 Tenant Isolation Failure

This occurs when users from one organization can access information belonging to another organization.

It is especially important when testing enterprise applications and SaaS platforms.

### 5.5 Function-Level Authorization Failure

This happens when an application does not properly restrict access to specific functions or operations.

For example, a user may be allowed to view their own profile but should not have permission to access administrative management functions.

### 6. Where Should Bug Bounty Hunters Look for IDOR?

One of the most important parts of IDOR testing is identifying application features that reference individual resources.

Instead of focusing only on user profile endpoints, examine different application functionalities during an authorized security assessment.

Here are some common areas to review:

Application FeaturePossible Object ReferenceUser ProfileUser IDOrder HistoryOrder IDPayment HistoryTransaction IDDocument ManagementDocument IDSupport SystemTicket IDFile UploadsFile IDEmployee PortalEmployee IDProject ManagementProject IDSubscription ManagementSubscription IDE-commerceCart ID

Object references can appear in different parts of an HTTP request.

Common locations include:

- URL path parameters
- Query parameters
- JSON request bodies
- Form fields
- HTTP headers
- GraphQL variables
- Nested API resources

For example:

GET /api/orders/5001

An application may also use an identifier inside a JSON request:

```
{
  "order_id": "5001"
}
```
The important thing is to understand how the application identifies resources and whether it correctly verifies access permissions.

An identifier alone is not evidence of a vulnerability.

### 7. How to Test IDOR Using Burp Suite

Burp Suite is one of the most useful tools for understanding HTTP requests and testing authorization behavior.

It allows security researchers to inspect requests, analyze responses, and compare how an application handles different user sessions.

For learning purposes, perform these tests only on deliberately vulnerable training applications or applications where you have explicit testing authorization.

Use separate test accounts and resources that you control.

### Step 1: Understand the Application

Start by understanding the application’s functionality.

Identify important features such as:

- Registration
- Login
- User profiles
- Orders
- Documents
- Account settings
- API endpoints

The goal is to understand which resources belong to which accounts.

### Step 2: Create Two Test Accounts

Create two separate accounts in your authorized testing environment.

AccountPurposeUser AFirst test accountUser BSecond test account

Create separate test resources under both accounts.

For example:

- User A owns Document A.
- User B owns Document B.

### Step 3: Understand Authorization Rules

Before testing, establish what each account should be allowed to access.

User A should be able to access their own document, but should not automatically have access to User B’s private document.

This gives you a clear expected result against which to compare the application’s actual behavior.

### Step 4: Inspect HTTP Requests

Open Burp Suite and use its Proxy functionality to understand normal application requests.

Pay attention to:

- HTTP method
- Request URL
- Parameters
- JSON fields
- Authentication session
- Server response
- Authorization behavior

Look for requests that retrieve, update, or delete individual resources.

### Step 5: Compare Authorization Behavior

Use your controlled test accounts to verify whether the application enforces the expected permissions.

Compare the behavior of both accounts when accessing their own resources and when performing authorized cross-account checks using test data.

The purpose is to determine whether the server correctly enforces resource ownership.

### Step 6: Check Different HTTP Operations

Authorization should be enforced across all relevant HTTP methods.

HTTP MethodWhat to VerifyGETRead permissionsPOSTCreate permissionsPUTUpdate permissionsPATCHPartial update permissionsDELETEDelete permissions

A common security mistake is implementing authorization checks for one operation but forgetting to enforce them for another.

### Step 7: Verify the Result

Before considering a finding a confirmed IDOR, verify the following:

1. The resource belongs to another controlled test account.
2. The requesting account does not have permission to access it.
3. The server allows the unauthorized operation.
4. The response demonstrates an actual security impact.

A changed identifier, failed request, or different HTTP status code alone is not enough to confirm IDOR.

### 8. Understanding HTTP Responses During IDOR Testing

HTTP responses can help you understand how an application handles different requests.

However, the response status code alone cannot establish whether an authorization vulnerability exists.

For example, a 200 OK response does not automatically mean an IDOR exists.

You must verify whether the application actually exposed information or functionality that the authenticated user was not authorized to access.

### 9. Common Developer Mistakes That Cause IDOR

Many IDOR vulnerabilities happen because developers retrieve resources without properly checking ownership.

Consider this simplified Django-style example.

### Vulnerable Application Logic

def get\_invoice(invoice\_id):

invoice = Invoice.objects.get(id=invoice\_id)

return invoice

The application retrieves an invoice using the supplied ID.

However, there is no visible ownership verification in this example.

### More Secure Application Logic

def get\_invoice(request, invoice\_id):

invoice = Invoice.objects.get(

id=invoice\_id,

owner=request.user

)

return invoice

The second example restricts the invoice lookup to the authenticated user’s own resources.

This is a simplified illustration. Real applications also need appropriate error handling, permission checks, and business rules.

### Other Common Developer Mistakes

Here are some additional mistakes that can introduce access control vulnerabilities:

- Relying only on frontend restrictions.
- Assuming UUIDs automatically prevent IDOR.
- Checking authorization on GET but forgetting PUT.
- Trusting user-supplied account IDs.
- Failing to enforce tenant-level isolation.
- Applying authorization inconsistently across API endpoints.
- Returning sensitive object properties without field-level permission checks.

One important thing to remember is that unpredictable identifiers can make resource discovery more difficult, but they do not replace authorization checks.

### 10. Impact and Severity of IDOR

The severity of an IDOR vulnerability depends on what an unauthorized user can actually access or modify.

Not every IDOR has the same security impact.

Consider these examples:

ScenarioPotential SeverityAccess to non-sensitive public informationInformationalExposure of another user’s private profileLow–MediumAccess to confidential invoicesMedium–HighUnauthorized modification of important recordsHighAccess to sensitive customer or financial information at scaleHigh–Critical, depending on impact

There are three major impact categories to understand.

### Confidentiality

Confidentiality issues occur when private information becomes accessible to unauthorized users.

Examples include:

- Personal information exposure.
- Unauthorized document access.
- Customer record disclosure.

### Integrity

Integrity issues occur when users can modify information without the required permissions.

Examples include:

- Unauthorized profile modifications.
- Changes to business records.
- Modification of another user’s information.

### Availability

Availability issues occur when users can delete or disrupt resources without authorization.

Examples include:

- Unauthorized deletion of records.
- Removal of important documents.
- Disruption of business operations.

**Important:** Do not assign severity based only on the vulnerability name. Demonstrate the actual impact and follow the target’s bug bounty severity guidelines.

### 11. How to Write a Professional IDOR Bug Bounty Report

Finding a vulnerability is only one part of bug bounty hunting.

You also need to explain the issue clearly so the security team can understand, reproduce, and validate your finding.

A professional report should include the following sections.

### 1. Vulnerability Title

Example:

**Insecure Direct Object Reference (IDOR) Leading to Unauthorized Access to User Resources**

### 2. Vulnerability Description

Explain what is wrong with the application’s authorization logic.

For example:

The application does not properly enforce object-level authorization when accessing user-specific resources.

As a result, an authenticated user may be able to access resources belonging to another user without having the required permissions.

### 3. Affected Endpoint

\[Insert authorized test endpoint\]

### 4. Vulnerability Classification

- Category: Broken Access Control
- Subcategory: IDOR / BOLA
- CWE: CWE-639 or another appropriate classification
- OWASP: A01 — Broken Access Control

### 5. Preconditions

- Two authorized test accounts are available.
- Each account owns a separate test resource.
- Both accounts have the same intended permission level.

### 6. Steps to Reproduce

1. Authenticate using Test Account A.
2. Create or identify a resource owned by Test Account A.
3. Authenticate using Test Account B.
4. Perform the corresponding authorized test using the controlled resource reference.
5. Observe whether the server enforces the expected ownership restriction.
6. Record the response and compare it with the expected authorization behavior.

### 7. Expected Result

The application should deny access to resources that do not belong to the authenticated user or that the user has not otherwise been authorized to access.

### 8. Actual Result

Describe the confirmed unauthorized behavior.

Include sanitized request and response evidence from your authorized testing environment.

### 9. Security Impact

Explain how the vulnerability affects confidentiality, integrity, or availability.

For example, unauthorized access to another user’s private documents could expose confidential information.

### 10. Recommended Remediation

- Implement server-side object-level authorization.
- Verify resource ownership on every relevant request.
- Enforce authorization consistently across HTTP methods.
- Apply least-privilege principles.
- Add automated authorization regression tests.

A clear report with reproducible evidence is much more useful than a report that only mentions an endpoint and a changed identifier.

### 12. How Developers Can Prevent IDOR

Preventing IDOR requires proper authorization checks throughout the application.

Here are some important security recommendations.

Security ControlRecommendationServer-Side AuthorizationVerify permissions for every resource requestOwnership VerificationCheck resource ownershipRole-Based AccessImplement RBACAttribute-Based AccessUse ABAC where appropriateTenant IsolationEnforce organization-level boundariesSecure IdentifiersUse unpredictable identifiers as additional protectionAPI SecurityEnforce authorization on every API operationLoggingRecord relevant authorization failuresAutomated TestingAdd authorization regression tests

### Always Validate Authorization on the Server

Frontend restrictions are not sufficient.

Even if a button is hidden from a normal user, the backend must independently verify whether that user has permission to perform the requested action.

### Implement Proper Ownership Checks

Whenever a user requests a private resource, the application should verify that the authenticated user is authorized to access it.

### Follow the Least-Privilege Principle

Users should receive only the permissions necessary to perform their assigned tasks.

### Apply Consistent API Authorization

Authorization checks should be applied across all relevant API operations, including reading, creating, updating, and deleting resources.

### Add Automated Security Tests

Developers should regularly test authorization rules to ensure that changes to the application do not introduce new access control weaknesses.

OWASP also recommends server-side authorization checks and default-deny access policies.

### 13. IDOR Testing Checklist for Bug Bounty Hunters

Here is a practical checklist to use during authorized security assessments.

- Identify application resources that use object identifiers.
- Understand ownership and role permissions.
- Create two separate test accounts.
- Establish expected access permissions.
- Review relevant API endpoints.
- Review URL and JSON object references.
- Check read authorization.
- Check update authorization.
- Check delete authorization.
- Check file and document authorization.
- Check nested resources and relationships.
- Check tenant isolation.
- Check field-level permissions.
- Record sanitized request and response evidence.
- Confirm real security impact before reporting.
- Prepare remediation recommendations.

This checklist can help you maintain a consistent testing methodology instead of focusing only on changing IDs.

### 14. Recommended Learning Resources

If you want to understand IDOR and Broken Access Control in more detail, these resources are worth exploring.

**1. OWASP IDOR Prevention Cheat Sheet**

Learn about object-level authorization and secure implementation practices.

**2. OWASP Authorization Cheat Sheet**

Understand authorization design, RBAC, ABAC, and access control.

**3. OWASP Web Security Testing Guide**

Learn about authorization testing objectives and security assessment methodologies.

**4. MDN — Insecure Direct Object Reference**

A beginner-friendly explanation of IDOR and its security implications.

**5. OWASP REST Security Assessment**

Understand API authorization weaknesses, including BOLA.

### 15. Final Thoughts

IDOR and Broken Access Control are important topics for anyone working in web application security or bug bounty hunting.

One of the biggest lessons is that authentication and authorization are not the same thing.

Authentication verifies who a user is. Authorization determines what that user is allowed to access or perform.

An application can have a perfectly working login system and still contain serious authorization vulnerabilities.

When testing an application, don’t focus only on finding user IDs or changing resource identifiers. Understand how the application handles ownership, permissions, roles, and access restrictions.

Use Burp Suite to understand application behavior, test with controlled accounts, verify the actual impact, and document your findings clearly.

**Good bug bounty research is not just about finding unusual behavior. It’s about proving a real security issue with clear and reproducible evidence.**

*AI assistance: I used an AI-powered grammar and spelling checker to review this article. The ideas, research, technical analysis, and final content are my own.*

*Have questions or want to share your own workflow? Drop a comment below or connect with me on :*

🔗Linkdin: [https://www.linkedin.com/company/sam-shield/](https://www.linkedin.com/company/sam-shield/)

🔗Youtube: [https://www.youtube.com/@sam\_shield-w7l](https://www.youtube.com/@sam_shield-w7l)

🔗Medium: [https://medium.com/@samadhanshimple](https://medium.com/@samadhanshimple)
