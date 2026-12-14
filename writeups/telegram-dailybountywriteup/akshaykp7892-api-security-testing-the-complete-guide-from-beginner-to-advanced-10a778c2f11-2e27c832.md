# API Security Testing

- **Source URL:** https://medium.com/@akshaykp7892/api-security-testing-the-complete-guide-from-beginner-to-advanced-10a778c2f111
- **Fetched from:** https://medium.com/feed/@akshaykp7892
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15048 (id 15048)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### **A Practical Handbook Covering API Fundamentals, Reconnaissance, OWASP API Top 10, Real-World Vulnerabilities, Burp Suite Testing, Bug Bounty Hunting and Interview Preparation**

Hello guys, I’m Akshay!

Welcome to another cybersecurity write-up.

Today, almost every modern application communicates with backend services through APIs. Whether you’re using a banking application, shopping online, booking tickets, or accessing a mobile application, APIs are working behind the scenes.

But here is something interesting.

An API can look perfectly functional from the user’s perspective while having serious security weaknesses in its backend authorization, authentication, business logic, or data validation.

For penetration testers and bug bounty hunters, APIs provide a large attack surface.

In this article, we’ll understand API security from the ground up. I’ll explain the concepts, show practical testing approaches, discuss realistic attack scenarios, and demonstrate how to identify and validate vulnerabilities using Burp Suite.

You don’t need to be an API expert to start. We’ll move step by step, from fundamentals to advanced testing.

**Let’s get started!**

### PART 1: Understanding API Fundamentals

### 1. What is an API?

API stands for Application Programming Interface.

In simple words, an API allows two different software applications to communicate with each other.

For example, imagine you’re using an online shopping application.

1. You log in to your account.
2. You open your profile.
3. You click on My Orders.
4. The application sends an API request to the backend.
5. The backend retrieves your order information.
6. The API returns the response to your application.

The application doesn’t need direct access to the database. It communicates with the backend through APIs.

### Example API request

GET /api/v1/users/101/profile HTTP/1.1

Host: example.com

Authorization: Bearer USER\_TOKEN

Accept: application/json

### Example response

HTTP/1.1 200 OK

Content-Type: application/json

```
{
  "id": 101,
  "name": "Akshay",
  "email": "akshay@example.com",
  "account_type": "customer"
}
```
This is a basic example of how an API request and response work.

### 2. How does an API work internally?

Let’s understand the complete request lifecycle.

When a user performs an action in an application, the following process generally takes place:

1. Client sends an HTTP request.
2. API Gateway or web server receives the request.
3. Authentication verifies the user’s identity.
4. Authorization checks whether the user has permission.
5. Backend business logic processes the request.
6. Database operations are performed if required.
7. The server generates an HTTP response.
8. The client receives the response.

One important thing to understand:

Authentication and authorization are different.

- Authentication: Who are you?
- Authorization: What are you allowed to access?

A user may successfully authenticate but still be able to access another user’s information because of improper authorization checks.

This is one of the most common API security problems.

### 3. Types of APIs

### REST API

REST is one of the most commonly used API architectural styles.

It generally uses HTTP methods such as:

### SOAP API

SOAP is a protocol that commonly uses XML-based messages.

It is frequently found in enterprise applications, financial services, and legacy systems.

### GraphQL API

GraphQL allows clients to request specific data through a query.

Example:

```
query {
  user(id: "101") {
    id
    name
    email
  }
}
```
GraphQL introduces its own security testing considerations, including authorization at the resolver level, introspection exposure, query complexity, and excessive data access.

### WebSocket API

WebSockets provide persistent, bidirectional communication between clients and servers.

They are commonly used in real-time applications, messaging platforms, and trading systems.

Security testing should include connection authentication, message authorization, and session management.

### 4. Common HTTP Status Codes

Understanding status codes is important during API penetration testing.

**Important:** A 200 response doesn’t automatically mean a vulnerability exists, and a 403 response doesn’t guarantee that the endpoint is secure. Always investigate the actual behavior.

### PART 2: API Reconnaissance and Attack Surface Discovery

Before testing vulnerabilities, we need to understand the application’s attack surface.

This is where reconnaissance comes into the picture.

Imagine you’re assigned an API penetration testing project for an e-commerce application.

You receive only the main application URL.

What would you do first?

You shouldn’t immediately start testing SQL injection or IDOR.

First, understand the application.

### 5. API Endpoint Discovery

Your objective is to identify as many relevant API endpoints as possible within the authorized scope.

Some common methods:

**1. Browser Developer Tools**

- Open the application.
- Press F12.
- Navigate to the Network tab.
- Select Fetch/XHR.
- Perform different application actions.
- Observe the API requests.

**2. Burp Suite**

Configure your browser to use Burp Suite as a proxy.

Browse the application and observe:

- API endpoints
- HTTP methods
- Request parameters
- Authentication tokens
- Cookies
- Request headers
- Response data

**3. JavaScript Analysis**

Modern applications frequently contain API endpoints inside JavaScript files.

Look for:

- API base URLs
- Endpoint paths
- Authentication mechanisms
- API version information
- Feature-specific endpoints

**4. API Documentation Discovery**

Check whether the application exposes API documentation.

Common paths worth checking, where authorized:

/swagger

/swagger-ui

/swagger.json

/openapi.json

/api-docs

/v1/api-docs

An exposed API documentation page isn’t automatically a vulnerability. The security impact depends on what information or functionality is exposed.

**5. Endpoint Discovery Tools**

Some useful tools include:

- ffuf
- Kiterunner
- Arjun
- Burp Suite
- OWASP ZAP
- Nuclei

Remember: Tool output is only a starting point. Every finding requires manual validation.

### 6. API Versioning

Many applications maintain multiple API versions.

For example:

/api/v1/users

/api/v2/users

/api/v3/users

Sometimes older versions remain accessible even after newer versions are introduced.

### Testing approach

1. Identify the API versions used by the application.
2. Check whether older versions are still accessible.
3. Compare authentication and authorization behavior.
4. Check whether deprecated endpoints expose additional functionality.
5. Validate whether sensitive data is accessible.

A deprecated endpoint may introduce an unexpected security risk if it doesn’t receive the same security updates as the current version.

### PART 3: OWASP API Security Top 10

Now let’s move to the most important section.

OWASP introduced the API Security Top 10 to highlight common security risks in APIs.

We’ll discuss all ten categories, followed by additional API vulnerabilities frequently encountered during security assessments.

### 7. API1: Broken Object Level Authorization (BOLA)

Previously commonly discussed as IDOR, Broken Object Level Authorization occurs when an API fails to verify whether the authenticated user has permission to access a particular object.

### Real-world scenario

Imagine an online banking application.

You log in and access your account details.

Your request looks like this:

GET /api/v1/accounts/1001 HTTP/1.1

Host: example.com

Authorization: Bearer USER\_A\_TOKEN

The server returns your account information.

Now, imagine changing the account ID:

GET /api/v1/accounts/1002 HTTP/1.1

Host: example.com

Authorization: Bearer USER\_A\_TOKEN

If the server returns another customer’s confidential information without checking ownership, you may have identified a BOLA vulnerability.

### How to test it step by step

1. Create two test accounts, Account A and Account B.
2. Log in using Account A.
3. Capture a request that accesses Account A’s object.
4. Note the object identifier.
5. Log in using Account B.
6. Capture the equivalent request.
7. Attempt to access Account A’s object using Account B’s session.
8. Compare the responses.
9. Check whether unauthorized access actually occurred.

### Root cause

The backend checks whether a user is authenticated but doesn’t properly verify whether that user owns the requested object or has permission to access it.

### Impact

Depending on the application, this can expose:

- Personal information
- Customer records
- Order details
- Financial information
- Private documents

### Remediation

Implement object-level authorization checks on the server side for every request.

Never rely on hidden frontend IDs or client-side restrictions.

### 8. API2: Broken Authentication

Broken Authentication occurs when an application fails to properly protect authentication mechanisms.

### Real-world scenario

Imagine a login API:

POST /api/login HTTP/1.1

Host: example.com

Content-Type: application/json

```
{
  "email": "user@example.com",
  "password": "password123"
}
```
Potential security weaknesses include:

- Weak password policies
- Missing brute-force protection
- Weak session management
- Insecure token handling
- Improper password reset mechanisms
- Account enumeration
- Insecure authentication flows

### How to test it

1. Identify all authentication endpoints.
2. Test invalid credentials.
3. Compare responses for valid and invalid usernames.
4. Check account lockout and rate limiting.
5. Review password reset functionality.
6. Inspect token expiration.
7. Test logout and session invalidation.
8. Verify whether authentication can be bypassed.

### Example interview question

**Q: What is the difference between authentication bypass and broken authentication?**

Answer:

Authentication bypass is an outcome where an attacker accesses functionality without successfully authenticating.

Broken authentication is a broader security weakness in the authentication implementation that may allow account takeover, session compromise, or unauthorized access.

### 9. API3: Broken Object Property Level Authorization (BOPLA)

This vulnerability occurs when the API doesn’t properly control which properties a user can read or modify.

It combines security concerns previously discussed as excessive data exposure and mass assignment.

### Real-world scenario

Suppose a customer profile API returns:

```
{
  "id": 101,
  "name": "Akshay",
  "email": "akshay@example.com",
  "role": "customer",
  "is_verified": false
}
```
A normal customer should not be allowed to change administrative or security-sensitive properties.

Imagine the application accepts:

PATCH /api/v1/profile HTTP/1.1

Content-Type: application/json

Authorization: Bearer USER\_TOKEN

```
{
  "name": "Akshay",
  "role": "admin"
}
```
If the backend updates the role without authorization, this indicates a serious property-level authorization issue.

### How to test it

1. Identify API endpoints that return or update user objects.
2. Understand which properties are visible to normal users.
3. Identify sensitive properties such as role, permissions, account status, or verification state.
4. Review whether the application accepts unexpected properties.
5. Use only controlled test accounts.
6. Verify whether unauthorized changes are actually persisted.
7. Check whether the changed property affects access or application behavior.

### Root cause

The application accepts user-controlled properties without validating whether the user is authorized to modify them.

### Remediation

Use server-side allowlists and separate input and output models. Enforce property-level authorization.

### 10. API4: Unrestricted Resource Consumption

This vulnerability occurs when an API doesn’t properly control resource consumption.

### Real-world scenario

Imagine an application that allows users to request reports.

GET /api/reports?limit=10

Now imagine the application accepts an extremely large limit:

GET /api/reports?limit=1000000

If the backend processes an unreasonable amount of data without proper restrictions, it could cause excessive resource consumption.

### What to test

- Missing rate limits
- Excessive pagination values
- Large file uploads
- Expensive search queries
- Unrestricted API requests
- Expensive report-generation operations
- Resource-intensive GraphQL queries

### Steps to reproduce

1. Identify resource-intensive endpoints.
2. Understand their normal request behavior.
3. Check pagination and size restrictions.
4. Test reasonable boundary values.
5. Observe response time and resource behavior.
6. Check whether controls prevent excessive requests.

Perform controlled tests in authorized environments. Never deliberately overload production services.

### Remediation

Implement rate limits, request-size restrictions, pagination limits, timeouts, and resource quotas.

### 11. API5: Broken Function Level Authorization (BFLA)

BFLA occurs when a user can access functionality that should be restricted to another role.

### Real-world scenario

Consider an application with three user roles:

- Customer
- Support Agent
- Administrator

An administrator may have access to:

GET /api/admin/users

But what happens if a normal customer can access the same endpoint?

If the backend fails to enforce role-based permissions, this may indicate BFLA.

### How to test

1. Identify application roles.
2. Create or use authorized test accounts with different roles.
3. Map endpoints used by each role.
4. Capture privileged requests.
5. Replay them using a lower-privileged account.
6. Test alternative HTTP methods where relevant.
7. Verify whether restricted functionality is actually available.

### Root cause

The backend doesn’t consistently enforce function-level permissions.

### Remediation

Enforce authorization policies on every sensitive server-side function.

### 12. API6: Unrestricted Access to Sensitive Business Flows

This vulnerability focuses on abuse of legitimate business functionality.

Not every API vulnerability involves SQL injection or authentication bypass.

Sometimes the API works exactly as designed, but the business logic can be abused.

### Real-world scenario

Imagine an e-commerce platform offering a limited-time promotional discount.

A user can repeatedly invoke a promotional API to obtain benefits beyond the intended business rules.

Potential examples:

- Coupon abuse
- Referral reward manipulation
- Ticket reservation abuse
- Promotional offer exploitation
- Inventory reservation abuse
- Automated purchasing of limited products

### How to test

1. Understand the normal business workflow.
2. Identify sensitive business actions.
3. Understand the intended restrictions.
4. Test repeated actions using authorized test accounts.
5. Check whether limits are enforced server-side.
6. Validate whether an unintended business benefit occurs.

### Important

A missing rate limit is not automatically a business logic vulnerability.

You need to demonstrate how the business flow can be abused and what the actual impact is.

### 13. API7: Server-Side Request Forgery (SSRF)

SSRF occurs when an application makes server-side requests to destinations controlled or influenced by an attacker.

### Real-world scenario

Imagine a website offering a feature that fetches an image from a URL.

The API request looks like this:

POST /api/fetch-image HTTP/1.1

Host: example.com

Content-Type: application/json

```
{
  "url": "https://example.org/image.png"
}
```
If the backend fetches arbitrary user-supplied URLs without proper validation, SSRF may be possible.

### How to test

1. Identify endpoints accepting URLs.
2. Understand how the application processes the URL.
3. Use an authorized external callback server.
4. Submit a controlled URL.
5. Observe whether the backend makes a request.
6. Check whether redirects and alternate address formats are safely handled.
7. Validate whether internal network access is possible only in an authorized lab.

### Root cause

Insufficient validation of user-supplied URLs and unrestricted server-side network access.

### Remediation

- Use destination allowlists.
- Block private and reserved network ranges.
- Validate resolved IP addresses.
- Revalidate redirects.
- Apply network-level egress restrictions.

### 14. API8: Security Misconfiguration

Security misconfiguration occurs when APIs are deployed with insecure settings.

### Common examples

- Debug mode enabled
- Detailed error message
- Exposed stack traces
- Insecure CORS configuration
- Missing security headers
- Unnecessary HTTP methods
- Default credentials
- Exposed API documentatio
- Improper TLS configuration

### Real-world scenario

An API returns:

```
{
  "error": "Database connection failed",
  "debug": "Connection refused at internal-db-server"
}
```
Detailed error information may expose internal implementation details.

### How to test

1. Review API responses.
2. Check security-related HTTP headers.
3. Inspect CORS behavior.
4. Review error handling.
5. Identify exposed debug endpoints.
6. Check unnecessary HTTP methods.
7. Validate whether the misconfiguration has a meaningful security impact.

### Remediation

Follow secure configuration standards, disable debug mode in production, and return generic error messages.

### 15. API9: Improper Inventory Management

This category focuses on poor management of API endpoints and versions.

### Real-world scenario

Imagine an application currently using:

/api/v3/payment

But an older endpoint still exists:

/api/v1/payment

The older endpoint might use outdated authentication or authorization logic.

### How to test

1. Discover API versions.
2. Review available documentation.
3. Identify deprecated endpoints.
4. Compare authentication mechanisms.
5. Compare authorization behavior.
6. Check whether older endpoints expose sensitive functionality.
7. Validate the issue using authorized accounts.

### Remediation

Maintain an API inventory, remove deprecated endpoints, and enforce security controls consistently across all versions.

### 16. API10: Unsafe Consumption of APIs

This category focuses on applications that consume third-party or other external APIs without sufficient security validation.

### Real-world scenario

Imagine an e-commerce application fetching product information from a third-party API.

The application trusts the external response without validating its structure or content.

Potential problems include:

- Untrusted external data
- Improper response validation
- Unsafe redirects
- Insecure integration authentication
- Unexpected response handling

### How to test

1. Identify third-party integrations.
2. Understand how external responses are consumed.
3. Review data validation.
4. Check authentication between services.
5. Inspect error handling.
6. Test unexpected responses in an authorized integration environment.

### Remediation

Validate external API responses, use secure service authentication, and avoid blindly trusting third-party data.

### PART 4: Additional API Vulnerabilities

The OWASP API Top 10 is an excellent starting point, but it doesn’t cover every vulnerability you may encounter during an API security assessment.

Let’s understand some additional issues.

### 17. SQL Injection in APIs

SQL Injection occurs when untrusted input is incorporated into database queries without safe parameterization.

### Example

GET /api/products?id=101 HTTP/1.1

Host: example.com

A tester may investigate whether the id parameter is safely handled.

### Testing steps

1. Identify database-backed API endpoints.
2. Locate parameters used in searches, filters, or identifiers.
3. Test normal input and boundary conditions.
4. Use harmless SQL syntax variations in an authorized lab.
5. Compare responses and error behavior.
6. Validate whether the input changes database query behavior.
7. Use controlled, non-destructive proof of impact.

### Root cause

Dynamic SQL construction using untrusted input.

### Remediation

Use parameterized queries and safe ORM methods. Never rely solely on input filtering.

### 18. NoSQL Injection

NoSQL Injection occurs when untrusted input changes the logic of a NoSQL database query.

For example, an application may accept JSON input:

```
{
  "username": "akshay",
  "password": "example"
}
```
The backend must validate the expected data types and must not interpret user-controlled JSON operators as database query instructions.

### Testing steps

1. Identify authentication or search endpoints backed by NoSQL databases.
2. Understand expected parameter types.
3. Check whether object or array inputs are accepted unexpectedly.
4. Observe application behavior using controlled test values.
5. Verify whether query logic can be altered.

### Remediation

Validate data types, reject unexpected operators, and use safe database query construction.

### 19. Mass Assignment

Mass assignment occurs when an application automatically maps user-supplied fields to internal object properties without proper restrictions.

Example:

```
{
  "name": "Akshay",
  "email": "akshay@example.com",
  "is_admin": true
}
```
### Testing steps

1. Capture a profile update request.
2. Identify accepted properties.
3. Review response behavior.
4. Test unexpected properties using a controlled account.
5. Check whether the backend persists unauthorized changes.
6. Verify the resulting privilege or functionality change.

### Remediation

Allowlist writable properties and never expose sensitive internal fields to unrestricted updates.

### 20. JWT Vulnerabilities

JWT stands for JSON Web Token.

It is commonly used to represent claims between clients and servers.

A JWT generally contains three parts:

Header.Payload.Signature

Example decoded header:

```
{
  "alg": "HS256",
  "typ": "JWT"
}
```
Example decoded payload:

```
{
  "sub": "101",
  "role": "user",
  "exp": 1800000000
}
```
Remember that Base64URL encoding is not encryption.

### Common JWT security issues

- Weak signing secrets
- Improper algorithm validation
- Missing signature verification
- Missing expiration validation
- Incorrect issuer or audience validation
- Insecure key management
- Sensitive information in token claims

### Testing steps

1. Identify JWT usage.
2. Decode the token.
3. Review header and claims.
4. Inspect expiration and issuer.
5. Test whether modified claims are rejected.
6. Verify signature validation.
7. Check whether expired or revoked tokens remain usable.

### Remediation

Use secure signing algorithms, validate signatures and claims, protect signing keys, and implement proper token lifecycle management.

### 21. OAuth 2.0 Security Issues

OAuth 2.0 is an authorization framework used to grant applications access to resources.

Common security testing areas include:

- Redirect URI validation
- State parameter validation
- PKCE implementation
- Authorization code handling
- Token leakage
- Scope validation
- Token audience validation

### Real-world scenario

Suppose an application allows users to log in through a third-party identity provider.

If the redirect URI validation is weak, an attacker may be able to manipulate the authorization flow.

### Testing steps

1. Identify the OAuth flow.
2. Review authorization requests.
3. Check redirect URI validation.
4. Verify state parameter handling.
5. Inspect PKCE usage where applicable.
6. Check token exposure and scope enforcement.
7. Verify that authorization codes cannot be reused.

### 22. CORS Misconfiguration

CORS stands for Cross-Origin Resource Sharing.

It controls which browser origins are allowed to access resources.

Example response:

Access-Control-Allow-Origin: https://example.com

Access-Control-Allow-Credentials: true

Potential issues include:

- Untrusted origins being allowed
- Unsafe wildcard configurations
- Improper credential handling
- Dynamic origin reflection

### Testing steps

1. Identify API endpoints returning CORS headers.
2. Send requests with different Origin values.
3. Observe Access-Control-Allow-Origin.
4. Check whether credentials are allowed.
5. Verify whether an untrusted origin can actually read sensitive responses in a browser context.

### Remediation

Use a strict origin allowlist and configure credential access carefully.

### 23. Rate Limit Bypass

Rate limiting controls how frequently clients can access an API.

Consider a login endpoint that permits only a limited number of failed attempts.

Testing should verify whether the restriction is consistently applied.

### What to check

- Missing rate limits
- Per-account versus per-IP limits
- Inconsistent limits across endpoints
- Distributed request handling
- Reset behavior
- Account recovery endpoints

### Testing steps

1. Identify sensitive endpoints.
2. Establish normal request behavior.
3. Send a small, controlled number of repeated requests.
4. Observe rate-limit responses.
5. Check whether limits apply consistently across relevant operations.
6. Document the actual security impact.

Do not perform high-volume testing against production systems without explicit permission.

### 24. GraphQL Security Vulnerabilities

GraphQL has a different request structure from traditional REST APIs.

Common security issues include:

- Broken object authorization
- Broken function authorization
- Excessive data exposure
- Introspection exposure
- Query complexity abuse
- Nested query abus
- Insecure mutations
- Improper resolver authorization

### Testing steps

1. Identify GraphQL endpoints.
2. Review the schema where accessible.
3. Identify queries and mutations.
4. Check authorization at object and resolver levels.
5. Test access using different user roles.
6. Review query complexity restrictions.
7. Verify whether sensitive fields are properly protected.

### 25. Race Condition in APIs

Race conditions occur when the outcome of an operation depends on the timing of concurrent requests.

### Real-world scenario

Imagine an e-commerce application with only one item remaining in stock.

Two requests attempt to purchase the same item almost simultaneously.

If the backend doesn’t handle concurrency correctly, both transactions might succeed.

### Testing steps

1. Identify sensitive operations.
2. Understand their normal execution.
3. Use authorized test accounts.
4. Send controlled concurrent requests.
5. Compare transaction results.
6. Check inventory, balances, or transaction records.
7. Verify whether an unintended state was created.

### Remediation

Use atomic database operations, transaction isolation, and appropriate locking mechanisms.

### 26. HTTP Parameter Pollution

HTTP Parameter Pollution occurs when an application receives multiple parameters with the same name and handles them inconsistently.

Example:

GET /api/users?id=101&id=102 HTTP/1.1

Host: example.com

Different components may interpret duplicate parameters differently.

### Testing steps

1. Identify important parameters.
2. Submit duplicate parameter values.
3. Observe how the frontend, gateway, and backend process them.
4. Compare response behavior.
5. Validate whether inconsistent parsing leads to unauthorized access or another security impact.

### 27. HTTP Request Smuggling

HTTP Request Smuggling can occur when different HTTP processing components disagree about request boundaries.

It is particularly relevant to systems involving reverse proxies, load balancers, and backend servers.

### Testing steps

1. Understand the HTTP architecture.
2. Identify proxy and backend components.
3. Review request parsing behavior.
4. Use specialized, safe testing methods in an authorized environment.
5. Validate whether the components interpret requests differently.

Do not test this against production systems without explicit authorization because malformed requests can disrupt traffic.

### 28. Insecure Direct Access to File APIs

Many applications expose APIs for document uploads and downloads.

Common issues include:

- Unauthorized document access
- Predictable file identifiers
- Weak ownership validation
- Insecure file type validation
- Sensitive file disclosure
- Improper deletion permissions

### Testing steps

1. Identify upload and download endpoints.
2. Upload a harmless test file.
3. Observe generated identifiers.
4. Test access using another authorized test account.
5. Check ownership enforcement.
6. Verify deletion and modification permissions.

### PART 5: Practical API Penetration Testing with Burp Suite

Now let’s bring everything together.

Imagine you have received an API security assessment assignment for a customer management application.

You have two test accounts:

- Account A: Normal customer
- Account B: Normal customer

Your objective is to assess whether the API properly protects customer information.

### Step 1: Configure Burp Suite

1. Open Burp Suite.
2. Start a temporary project.
3. Open Burp’s browser.
4. Navigate to your authorized test application.
5. Open Proxy → HTTP History.
6. Perform normal application actions.
7. Observe the captured requests.

### Step 2: Identify API Endpoints

Look for requests such as:

GET    /api/users/me

GET /api/users/101

POST /api/users

PATCH /api/users/101

DELETE /api/users/101

GET /api/orders

GET /api/orders/5001

POST /api/orders

Create an endpoint inventory.

### Step 3: Understand Authentication

Check:

- Where tokens are stored.
- Whether cookies are used.
- Whether tokens expire.
- Whether logout invalidates sessions.
- Whether different roles receive different permissions.

### Step 4: Perform Authorization Testing

This is one of the most important parts of API penetration testing.

Use two accounts and compare their permissions.

For example:

GET /api/orders/5001 HTTP/1.1

Host: example.com

Authorization: Bearer ACCOUNT\_A\_TOKEN

Then repeat with Account B’s token.

Check whether Account B can access Account A’s order.

Remember, the test must establish unauthorized access, not merely show that an identifier can be changed.

### Step 5: Test Input Validation

Review parameters in:

- Query strings
- JSON bodies
- Path parameters
- Headers
- Cookies

Check how the API handles:

- Empty values
- Null values
- Unexpected data types
- Very long values
- Special characters
- Duplicate parameters
- Unexpected properties

### Step 6: Test Business Logic

Think like an attacker, not just a scanner.

For example:

- Can an order be cancelled after shipment?
- Can a user apply the same coupon repeatedly?
- Can a user modify another customer’s address?
- Can an already-used invitation be redeemed again?
- Can a payment action be repeated?
- Can an account change its own permissions?

The objective is to identify whether the backend enforces the intended business rules.

### Step 7: Validate and Document

For every finding:

1. Reproduce the behavior.
2. Identify the security control that failed.
3. Establish the actual impact.
4. Collect request and response evidence.
5. Confirm that the issue is repeatable.
6. Avoid accessing real customer data.
7. Prepare remediation guidance.

### PART 6: API Security Testing Tools

Here are some useful tools to include in your API testing toolkit.

ToolPrimary purposeBurp SuiteManual API testingPostmanAPI request testingOWASP ZAPAutomated security testingffufEndpoint discoveryKiterunnerAPI route discoveryArjunParameter discoveryNucleiTemplate-based vulnerability scanningjwt\_toolJWT security testingGraphQL VoyagerGraphQL schema visualizationmitmproxyHTTP/HTTPS traffic inspection

A tool cannot replace manual testing.

For example, an automated scanner may identify an endpoint that returns a 200 response. But it cannot always determine whether the returned information is actually accessible to an unauthorized user.

That requires understanding the application’s business logic and authorization model.

### PART 7: How Bug Bounty Hunters Can Find API Vulnerabilities

Now let’s discuss something important for people who want to enter bug bounty hunting.

API testing is one of the areas where understanding application behavior can make a real difference.

You don’t need to discover a completely new vulnerability class. Sometimes a small authorization mistake in an API can have significant security consequences.

Here is a practical workflow.

### Step 1: Select a Bug Bounty Program

Choose a program on platforms such as:

- HackerOne
- Bugcrowd
- Intigriti
- YesWeHack

Read the program policy carefully.

Understand:

- In-scope domains
- Out-of-scope assets
- Testing restrictions
- Rate limits
- Prohibited activities
- Data handling requirements

Never assume that every subdomain or API belonging to a company is in scope.

### Step 2: Perform Reconnaissance

Start by understanding the target application.

Identify:

- Main application domains
- API subdomains
- API documentation
- JavaScript files
- Mobile application endpoints
- Authentication endpoints
- Third-party integrations

Maintain an organized list of discovered endpoints.

### Step 3: Create Multiple Test Accounts

This is especially useful for authorization testing.

Create two accounts if the program allows it.

For example:

Account A

Email: researcher-a@example.com

Account B

Email: researcher-b@example.com

Use only accounts and data you control.

Now you can test whether one account can access or modify resources belonging to the other.

### Step 4: Map the API Attack Surface

Explore the application’s features.

For example:

### Step 5: Prioritize High-Value Testing

I would recommend giving additional attention to:

1. BOLA/IDOR
2. BFLA
3. BOPLA
4. Authentication weaknesses
5. Business logic vulnerabilities
6. Mass assignment
7. Sensitive information exposure
8. Payment and transaction workflows
9. File access controls
10. JWT and OAuth implementation

These areas often require manual reasoning rather than just running automated tools.

### Step 6: Validate the Actual Impact

This is where many beginner bug bounty hunters struggle.

Finding unusual behavior doesn’t automatically mean you have discovered a valid vulnerability.

Consider this example.

You identify:

GET /api/profile/101

You change the identifier to:

GET /api/profile/102

The API returns HTTP 200.

Is this automatically a valid IDOR?

No.

You must determine:

- Does the second identifier belong to another user?
- Is the information actually unauthorized?
- Is the data sensitive?
- Does the application enforce ownership elsewhere?
- Can the behavior be reproduced reliably?

The vulnerability is established by the authorization failure and its impact, not simply by changing a parameter.

### A tip for bug bounty hunters

Don’t try to extract as much data as possible to prove impact.

If you have already demonstrated unauthorized access using two controlled accounts, that may be sufficient.

Never download bulk customer records, access unrelated accounts, or perform destructive actions just to increase the severity of a report.

Responsible validation is more professional and safer.

### PART 7: API Security Interview Questions and Answers

Let’s prepare for interviews.

These questions are based on the kinds of situations a penetration tester or application security engineer may encounter.

### Q1. What is the difference between authentication and authorization?

**Answer:** Authentication verifies the identity of a user, while authorization determines what resources or functionality that user is allowed to access.

For example, logging into an application is authentication. Accessing only your own profile instead of another user’s profile is authorization.

### Q2. How would you test an API for IDOR?

**Answer:** I would first identify endpoints that accept object identifiers.

Then I would create two test accounts, capture a request from Account A, and attempt to access the same object using Account B’s session.

If Account B can access an object belonging to Account A without authorization, I would investigate and document the BOLA vulnerability.

### Q3. What is the difference between BOLA and BFLA?

**Answer** BOLA is related to unauthorized access to specific objects, while BFLA is related to unauthorized access to restricted functions.

For example:

- BOLA: Accessing another customer’s order.
- BFLA: A normal customer accessing an administrator-only function.

### Q4. How would you test JWT security?

**Answer:** I would inspect the JWT header and payload, review the signing algorithm, validate expiration handling, and test whether modified claims are rejected.

I would also review issuer, audience, signature validation, and token lifecycle management.

### Q5. How would you identify mass assignment?

**Answer:** I would capture an API update request and understand which properties are intended to be writable.

Then, using a controlled test account, I would check whether unexpected properties such as role, account status, or permissions can be modified.

I would verify whether the changes are actually persisted and whether they affect security.

### Q6. What is the difference between 401 and 403?

**Answer:** 401 generally indicates that valid authentication credentials are missing or invalid.

403 indicates that the server understood the request but refuses to authorize the requested operation.

### Q7. How would you test API rate limiting?

**Answer:** I would identify sensitive endpoints such as login, OTP verification, password reset, and resource-intensive operations.

Then I would perform controlled repeated requests and check whether the application enforces request limits consistently.

### Q8. What is the difference between REST and GraphQL?

**Answer:** REST generally exposes multiple resource-based endpoints, whereas GraphQL typically provides a query interface where clients request specific fields and related data.

Both require proper authentication, authorization, and input validation.

### Q9. Can an API be vulnerable even if the frontend doesn’t expose the functionality?

**Answer:** Yes.

Frontend restrictions are not security controls. An attacker may communicate directly with backend API endpoints.

The backend must independently enforce authorization and business rules.

### Q10. How do you prove an API vulnerability?

**Answer:** I reproduce the issue, identify the failed security control, collect request and response evidence, and demonstrate the actual security impact using authorized test data.

I also provide clear remediation and retesting steps.

### Q11. Is every HTTP 200 response a vulnerability?

**Answer:** No. HTTP 200 only indicates that the request was successfully processed at the HTTP level.

The response must be analyzed to determine whether unauthorized access, sensitive data exposure, or another security issue actually occurred.

### Q12. What is the difference between API security testing and web application security testing?

**Answer:** Web application security testing covers the overall web application’s attack surface, including frontend and backend functionality.

API security testing focuses specifically on interfaces used for communication between clients and backend services.

API testing places particular emphasis on object-level authorization, function-level authorization, property-level authorization, token handling, and business logic.

### Q13. How do you prioritize API vulnerabilities?

**Answer:** I consider the sensitivity of affected data, required privileges, attack complexity, exploitability, and potential business impact.

For example, unauthorized access to sensitive financial information is generally more serious than an endpoint exposing harmless public information.

### Q14. What would you do if an API returns sensitive information but you cannot modify anything?

**Answer:** I would investigate whether the information is genuinely unauthorized and sensitive.

Read-only access can still be a serious security vulnerability. I would use controlled accounts, collect minimal evidence, and document the confidentiality impact.

### Q15. What is your API penetration testing methodology?

**Answer:** My methodology starts with scope validation and reconnaissance, followed by endpoint discovery and API mapping.

Then I assess authentication, authorization, input validation, business logic, session management, and configuration.

Finally, I validate findings, evaluate impact, prepare a detailed report, and perform retesting after remediation.

### PART 8: Complete API Security Testing Checklist

Here is a checklist you can use during an authorized API security assessment.

### Reconnaissance

- Identify API endpoints.
- Identify API versions.
- Review API documentation.
- Analyze JavaScript files.
- Identify authentication endpoints.
- Map application functionality.
- Identify third-party integrations.

### Authentication

- Test login functionality.
- Review password reset.
- Check session expiration.
- Review JWT implementation.
- Check token revocation.
- Review OAuth implementation.
- Check account enumeration.

### Authorization

- Test BOLA.
- Test BFLA.
- Test BOPLA.
- Check role-based restrictions.
- Check ownership validation.
- Test access to other users’ resources.

### Input Validation

- Test SQL injection.
- Test NoSQL injection.
- Test command injection where applicable.
- Test parameter pollution.
- Test mass assignment.
- Review data type validation.
- Review error handling.

### Business Logic

- Test coupon functionality.
- Test payment workflows.
- Test transaction handling.
- Test race conditions.
- Review account management.
- Test sensitive business flows.

### Configuration

- Review CORS.
- Review HTTP security headers.
- Check debug information.
- Review TLS configuration.
- Check rate limiting.
- Review API version management.
- Check exposed documentation.

### Reporting

- Document affected endpoints.
- Include reproduction steps.
- Capture request and response evidence.
- Explain root cause.
- Explain business impact.
- Provide remediation.
- Verify the fix.

### PART 10: Final Thoughts

If you’ve reached this point, you now have a foundation for understanding API security testing from beginner to advanced levels.

But I want to share one important thing.

**API penetration testing is not about changing parameters randomly or running automated tools against endpoints.**

It is about understanding how an application works, how its backend processes requests, and whether its security controls are correctly implemented.

When you test an API, always ask yourself:

- What is this endpoint supposed to do?
- Who should be allowed to access it?
- What happens if another user sends the same request?
- Does the backend validate every property?
- Can the business workflow be abused?
- Is sensitive information properly protected?

These questions will help you think beyond automated scanning.

For beginners, my recommendation is to practice on authorized labs such as:

- PortSwigger Web Security Academy
- OWASP crAPI
- OWASP Juice Shop
- VAmPI

Build your understanding through practical testing, not memorization.

For bug bounty hunters, remember that a small, well-proven authorization issue can be more valuable than dozens of unvalidated scanner findings.

And for people preparing for cybersecurity interviews, don’t just memorize definitions. Understand the root cause, internal working, discovery methodology, impact, remediation, and how to verify the fix.

**Keep learning, keep testing, and always hack responsibly.**

Thank you for reading!

If you found this article useful, please share it with other cybersecurity enthusiasts and follow me for more practical cybersecurity content.
