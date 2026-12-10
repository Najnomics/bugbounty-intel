# Professional Bug Bounty Hunting

- **Source URL:** https://medium.com/techaion/professional-bug-bounty-hunting-bug-types-8e3b1dd5bfd3?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/techaion
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15002 (id 15002)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Professional bug bounty hunting is the systematic process of identifying, validating, documenting, and responsibly reporting security vulnerabilities in authorized digital assets. It requires more than familiarity with security tools or the ability to execute automated scans. A professional bug bounty hunter must understand how web applications work, how their components communicate, how authentication and authorization are implemented, and how vulnerabilities can affect the confidentiality, integrity, and availability of information systems.

Modern web applications are complex ecosystems. They consist of front-end interfaces, back-end services, databases, APIs, authentication providers, cloud infrastructure, third-party integrations, and distributed communication systems. Every component introduces potential security weaknesses.

Consequently, bug bounty hunting covers a broad range of vulnerability classes. Some vulnerabilities originate from improper input validation, while others result from incorrect access controls, insecure application logic, inadequate cryptographic implementation, or infrastructure misconfiguration.

Understanding vulnerability classifications provides a structured approach to security testing. Instead of randomly testing endpoints, hunters can organize their activities around specific vulnerability categories, identify relevant attack surfaces, and systematically evaluate security controls.

This article presents sixteen major categories of web application vulnerabilities. Each category includes important vulnerability types, their underlying concepts, potential security impacts, and their relevance to professional bug bounty hunting.

The objective is to establish a comprehensive vulnerability reference that can support reconnaissance, application mapping, security testing, vulnerability validation, and professional reporting.

#### Part 1: Injection Vulnerabilities

Injection vulnerabilities occur when an application accepts untrusted input and processes it as part of an executable command, query, expression, or instruction.

They commonly arise when applications fail to separate user-controlled data from executable instructions.

Injection vulnerabilities can affect databases, operating systems, directory services, XML processors, application templates, and other software components.

1\. SQL Injection (SQLi)

SQL Injection occurs when an attacker manipulates database queries through untrusted input. Depending on the database configuration and application permissions, SQLi can expose sensitive information, modify records, bypass authentication, or potentially lead to server compromise.

Important subtypes include:

\- Union-Based SQL Injection.

- Error-Based SQL Injection.

- Boolean-Based Blind SQL Injection.

- Time-Based Blind SQL Injection.

- Out-of-Band SQL Injection.

- Second-Order SQL Injection.

2\. NoSQL Injection

NoSQL Injection targets databases that use query structures other than traditional SQL. Improper handling of user-controlled query operators or objects can result in authentication bypass, unauthorized data access, and database manipulation.

3\. OS Command Injection

Command Injection occurs when an application incorporates untrusted input into operating system commands. Successful exploitation may allow unauthorized command execution under the privileges of the application process.

4\. Code Injection

Code Injection occurs when user-controlled input is interpreted as executable application code. It can affect dynamically evaluated expressions, scripting environments, and application execution mechanisms.

5\. LDAP Injection

LDAP Injection manipulates Lightweight Directory Access Protocol queries. It can potentially bypass authentication controls or expose directory information.

6\. XPath Injection

XPath Injection manipulates XML document queries. It may allow unauthorized access to XML data or authentication bypass.

7\. XML Injection

XML Injection occurs when untrusted input modifies XML structures or instructions, potentially affecting application processing and data integrity.

8\. Server-Side Template Injection (SSTI)

SSTI occurs when untrusted input is interpreted by a server-side template engine. Depending on the engine and security configuration, it may result in sensitive information disclosure or remote code execution.

9\. Client-Side Template Injection (CSTI)

CSTI occurs when untrusted input is interpreted as executable template expressions in a client-side rendering framework.

10\. Other Injection Vulnerabilities

Additional injection types include CRLF Injection, CSV Injection, HTML Injection, CSS Injection, Markdown Injection, SSI Injection, Null Byte Injection, and HTTP Parameter Pollution.

Professional testing considerations

Injection testing should cover URL parameters, request bodies, HTTP headers, cookies, API inputs, search functionality, authentication forms, and file-processing workflows.

The primary objective is to determine whether user-controlled input can influence an unintended execution context.

#### Part 2: Cross-Site Vulnerabilities

Cross-site vulnerabilities involve interactions between websites, browsers, origins, and user sessions. They frequently exploit weaknesses in browser security boundaries, request validation, or output handling.

1\. Cross-Site Scripting (XSS)

XSS occurs when an application allows untrusted content to execute as script in another user's browser.

Important subtypes include:

\- Reflected XSS.

- Stored XSS.

- DOM-Based XSS.

- Blind XSS.

- Self-XSS.

Stored XSS is particularly significant because malicious content may persist and affect multiple users.

Depending on application protections and browser behavior, XSS can compromise user interactions, expose accessible information, or facilitate account compromise.

2\. Cross-Site Request Forgery (CSRF)

CSRF occurs when an attacker induces an authenticated user's browser to submit an unintended request to an application.

It is particularly relevant when applications rely on automatically attached authentication credentials without adequate request-origin or anti-CSRF protections.

3\. Clickjacking

Clickjacking involves manipulating interface presentation so that users unintentionally interact with hidden or misleading elements.

It can expose sensitive application functionality to unintended interactions.

4\. Cross-Site WebSocket Hijacking (CSWSH)

CSWSH occurs when a WebSocket connection relies on browser credentials without adequately validating the requesting origin.

It can potentially allow an attacker-controlled website to establish an unauthorized authenticated WebSocket connection.

5\. DOM Clobbering

DOM Clobbering involves manipulating HTML elements and browser DOM behavior to interfere with application variables or security-sensitive logic.

6\. Dangling Markup Injection

Dangling Markup Injection exploits incomplete or improperly handled HTML markup to influence browser parsing and potentially expose information.

7\. PostMessage Vulnerabilities

Applications frequently use the browser's postMessage API for communication between windows and frames. Insufficient origin validation or unsafe message processing can create security weaknesses.

8\. Tabnabbing

Tabnabbing involves manipulating an originating browser tab through an opened page, potentially allowing misleading navigation or phishing scenarios.

9\. XS-Leaks

Cross-Site Leaks exploit browser behavior and observable side effects to infer information about another origin or a user's authenticated state.

Professional testing considerations

Review browser-side JavaScript, DOM manipulation, HTML rendering, iframe usage, cross-origin communication, cookie configurations, and security headers.

#### Part 3: Server-Side Vulnerabilities

Server-side vulnerabilities affect application processing, backend execution, file access, network communication, and server resource handling.

They can have significant consequences because server-side components frequently operate with access to sensitive internal resources.

1\. Server-Side Request Forgery (SSRF)

SSRF occurs when an application makes server-side requests using attacker-influenced destinations or parameters.

Potential impacts include unauthorized access to internal services, cloud metadata exposure, and sensitive information disclosure.

Important subtypes include:

\- Blind SSRF.

- Reflected SSRF.

- Stored SSRF.

- Out-of-Band SSRF.

2\. XML External Entity (XXE)

XXE occurs when an XML parser processes external entities without appropriate security restrictions.

Potential consequences include local file disclosure, server-side requests, and denial of service.

3\. Remote Code Execution (RCE)

RCE occurs when an attacker can execute unauthorized code on a remote system.

It represents a potentially critical security impact, although actual severity depends on execution privileges, system exposure, and exploitability.

4\. Local File Inclusion (LFI)

LFI occurs when an application improperly includes or processes local files based on user-controlled input.

It may expose sensitive files and, under certain conditions, contribute to code execution.

5\. Remote File Inclusion (RFI)

RFI occurs when an application improperly includes external files, potentially allowing unauthorized remote content or code execution.

6\. Path Traversal

Path Traversal allows an attacker to manipulate file paths to access resources outside the intended directory.

It can expose configuration files, credentials, source code, and other sensitive information.

7\. Insecure Deserialization

Insecure Deserialization occurs when an application processes untrusted serialized data without sufficient validation.

Depending on the serialization mechanism and application design, exploitation may result in privilege escalation, data manipulation, or code execution.

8\. HTTP Request Smuggling

HTTP Request Smuggling exploits inconsistent HTTP request interpretation between intermediary systems and backend servers.

It can potentially cause request desynchronization, unauthorized request manipulation, and access-control bypasses.

9\. HTTP Response Splitting

HTTP Response Splitting occurs when untrusted input influences HTTP response headers in a way that allows unintended response manipulation.

10\. File Access Vulnerabilities

Arbitrary File Read, Arbitrary File Write, and insecure file processing can expose sensitive information or allow unauthorized modification of application resources.

Professional testing considerations

Investigate server-side input processing, XML parsers, template engines, file operations, URL-fetching functionality, serialization mechanisms, and intermediary HTTP infrastructure.

#### Part 4: Authentication Vulnerabilities

Authentication vulnerabilities affect how applications establish, verify, and maintain user identities.

Authentication is a fundamental security boundary. Weaknesses can allow unauthorized users to access accounts or impersonate legitimate users.

1\. Authentication Bypass

Authentication Bypass occurs when an application allows access to protected functionality without correctly verifying user identity.

2\. Account Takeover (ATO)

Account Takeover occurs when an attacker gains unauthorized control over another user's account.

Possible contributing vulnerabilities include weak password recovery, authentication bypass, session compromise, and account-linking flaws.

3\. Broken Authentication

Broken Authentication describes weaknesses in identity verification and authentication implementation.

4\. Session Hijacking

Session Hijacking occurs when an attacker obtains or abuses another user's authenticated session.

5\. Session Fixation

Session Fixation occurs when an application fails to properly replace or invalidate session identifiers during authentication transitions.

6\. JWT Vulnerabilities

JSON Web Token implementations can contain weaknesses involving signature verification, algorithm handling, key management, or claim validation.

Important vulnerability types include:

\- JWT Algorithm Confusion.

- JWT Signature Bypass.

- JWT Key Confusion.

- JWT Claims Manipulation.

- Weak JWT Secret.

- Improper JWT Expiration Validation.

7\. OAuth Vulnerabilities

OAuth implementations can suffer from insecure redirect handling, inadequate state validation, authorization-code exposure, and account-linking weaknesses.

8\. SAML Vulnerabilities

SAML implementations can contain weaknesses involving assertion validation, signature verification, audience restrictions, and authentication processing.

9\. MFA and OTP Bypass

Weaknesses in Multi-Factor Authentication or One-Time Password verification can allow attackers to bypass additional authentication controls.

10\. Password Reset Vulnerabilities

Password reset functionality can expose accounts through predictable tokens, weak verification, improper token expiration, or insecure recovery workflows.

11\. Enumeration and Brute Force

Other relevant weaknesses include Username Enumeration, Email Enumeration, Account Enumeration, Password Spraying, Password Brute Force, and weak account-lockout mechanisms.

Professional testing considerations

Evaluate registration, login, logout, password recovery, email verification, MFA, session expiration, OAuth integration, and account linking.

#### Part 5: Authorization and Access Control Vulnerabilities

Authorization determines what an authenticated user is permitted to access or modify.

Unlike authentication, which establishes identity, authorization controls permissions.

Broken access control is particularly important in bug bounty hunting because it can expose sensitive information belonging to other users or allow unauthorized operations.

1\. Insecure Direct Object Reference (IDOR)

IDOR occurs when an application exposes direct references to objects without adequately verifying whether the requesting user has permission to access them.

For example, a user may access another user's invoice, profile, document, or transaction.

2\. Broken Object Level Authorization (BOLA)

BOLA occurs when an API fails to enforce authorization at the object level.

It is especially relevant to applications that expose user-controlled object identifiers.

3\. Broken Function Level Authorization (BFLA)

BFLA occurs when users can access application functions or operations beyond their assigned permissions.

4\. Broken Object Property Level Authorization (BOPLA)

BOPLA occurs when an application improperly controls access to individual object properties.

This can expose sensitive fields or allow unauthorized modification of protected attributes.

5\. Privilege Escalation

Privilege Escalation occurs when a user obtains permissions beyond their authorized role.

Important categories include:

\- Horizontal Privilege Escalation.

- Vertical Privilege Escalation.

6\. Mass Assignment

Mass Assignment occurs when applications automatically bind user-controlled input to internal object properties without adequate restrictions.

It can potentially allow unauthorized modification of roles, permissions, account status, or other sensitive fields.

7\. Forced Browsing

Forced Browsing involves accessing application resources or functionality through direct requests without following the intended navigation or authorization workflow.

8\. Multi-Tenant Isolation Failure

Multi-Tenant Isolation Failure occurs when an application improperly separates the data or resources of different customers or organizations.

9\. Cross-Tenant Data Exposure

Cross-Tenant Data Exposure occurs when one tenant can access information belonging to another tenant.

Professional testing considerations

Test authorization boundaries using accounts with different roles and permissions. Examine object ownership, administrative functionality, API endpoints, tenant identifiers, and sensitive operations.

#### Part 6: API Vulnerabilities

APIs connect frontend applications, backend services, mobile applications, cloud systems, and third-party integrations.

Modern applications frequently expose extensive REST, GraphQL, and other API interfaces.

API security deserves dedicated attention because API endpoints may expose functionality and data that are not directly visible through the user interface.

1\. REST API Vulnerabilities

REST APIs can suffer from authentication bypass, authorization failures, excessive data exposure, insecure input handling, and business logic weaknesses.

2\. GraphQL Vulnerabilities

GraphQL introduces specific attack surfaces involving queries, mutations, schemas, resolvers, and authorization logic.

Important vulnerability types include:

\- GraphQL Introspection Abuse.

- GraphQL Authorization Bypass.

- GraphQL IDOR.

- GraphQL Batching Abuse.

- GraphQL Denial of Service.

- Excessive Data Exposure.

3\. SOAP Vulnerabilities

SOAP-based services can contain XML parsing weaknesses, authentication failures, and insecure message processing.

4\. API Authentication Bypass

Occurs when API requests can access protected functionality without adequate identity verification.

5\. API Authorization Bypass

Occurs when APIs fail to enforce user permissions or resource ownership.

6\. API Mass Assignment

Occurs when APIs allow unauthorized modification of internal object properties.

7\. API Rate Limit Bypass

Occurs when API usage restrictions can be circumvented, potentially enabling automated abuse.

8\. API Data Exposure

Occurs when API responses disclose sensitive information that users are not authorized to receive.

9\. API Schema and Documentation Exposure

Exposed API schemas and documentation can reveal application functionality, internal endpoints, and implementation details.

Exposure alone is not necessarily a vulnerability; its security impact must be established.

Professional testing considerations

Map API endpoints, methods, parameters, authentication mechanisms, response structures, user roles, and object relationships.

Pay particular attention to BOLA, BFLA, BOPLA, authentication bypass, excessive data exposure, and business logic flaws.

#### Part 7: File Handling Vulnerabilities

File handling functionality is a common attack surface in web applications.

Applications frequently allow users to upload documents, images, archives, profile pictures, and other files. They may also provide download, conversion, preview, and processing functionality.

Improper file validation and processing can create serious security weaknesses.

1\. Unrestricted File Upload

Occurs when an application accepts files without sufficiently validating their type, content, or intended use.

2\. File Extension Validation Bypass

Occurs when file validation relies on insufficient filename or extension checks.

3\. MIME Type Confusion

Occurs when applications incorrectly trust or interpret file content types.

4\. Arbitrary File Upload

Occurs when users can upload files to unintended locations or in ways that violate application security restrictions.

5\. Arbitrary File Read

Allows unauthorized reading of files outside the intended access boundaries.

6\. Arbitrary File Write

Allows unauthorized modification or creation of files.

7\. File Download Vulnerabilities

Improper download authorization or path handling can expose sensitive documents and internal resources.

8\. Archive Extraction Vulnerabilities

Archive extraction can introduce path traversal weaknesses, including Zip Slip.

9\. SVG XXE

SVG processing can expose XML-related vulnerabilities when external entities are improperly handled.

10\. Image Processing Vulnerabilities

Image conversion, thumbnail generation, metadata processing, and document preview functionality can introduce security weaknesses.

11\. File Metadata Injection

Improper handling of file metadata can create injection or information disclosure risks.

Professional testing considerations

Review upload validation, file storage locations, access permissions, filename handling, MIME validation, file conversion, archive extraction, and download authorization.

#### Part 8: Business Logic Vulnerabilities

Business logic vulnerabilities occur when an application implements its intended business processes incorrectly or fails to enforce important business rules.

Unlike traditional technical vulnerabilities, these weaknesses frequently require an understanding of how the application is supposed to operate.

They can be difficult to detect using automated scanners because they depend on application-specific workflows.

1\. Payment Manipulation

Occurs when users can manipulate payment-related operations or bypass intended payment controls.

2\. Price Manipulation

Occurs when an application improperly trusts user-controlled pricing information.

3\. Coupon Abuse

Occurs when discount mechanisms can be exploited beyond their intended restrictions.

4\. Referral Abuse

Occurs when referral systems fail to enforce eligibility, attribution, or usage restrictions.

5\. Subscription Bypass

Occurs when users can access subscription-restricted functionality without the required entitlement.

6\. Inventory Manipulation

Occurs when application logic allows unauthorized modification of inventory or availability information.

7\. Transaction Manipulation

Occurs when transaction workflows fail to enforce the correct business rules.

8\. Workflow Bypass

Occurs when users can skip required steps or access later stages of a business process without completing necessary conditions.

9\. Race Conditions

Race Conditions occur when concurrent operations interfere with one another, potentially causing duplicate transactions, unauthorized state changes, or financial losses.

A related concept is Time-of-Check to Time-of-Use (TOCTOU), where the state of a resource changes between verification and use.

10\. Account Recovery Abuse

Occurs when account recovery mechanisms fail to enforce the intended identity verification and security requirements.

11\. Multi-Step Process Bypass

Occurs when applications fail to enforce dependencies between steps in a workflow.

Professional testing considerations

Understand the intended business process before testing. Examine transaction states, payment verification, discounts, subscription entitlements, account operations, inventory controls, and concurrent requests.

The key is to identify what the application permits compared with what its business rules are supposed to permit.

#### Part 9: Information Disclosure

Information disclosure vulnerabilities occur when applications expose sensitive information to unauthorized users.

The exposed information may include personal data, credentials, internal configuration, source code, infrastructure details, or confidential business information.

1\. Sensitive Data Exposure

Occurs when applications expose confidential information without appropriate access restrictions.

2\. Source Code Disclosure

Occurs when application source code becomes accessible through exposed repositories, backup files, or misconfigured servers.

3\. Directory Listing

Occurs when web servers expose directory contents to visitors.

4\. Backup File Exposure

Occurs when backup archives, database dumps, or previous application versions are publicly accessible.

5\. Configuration Disclosure

Occurs when application configuration files expose internal implementation details or sensitive settings.

6\. Debug Information Disclosure

Occurs when debugging functionality reveals internal paths, stack traces, environment details, or application state.

7\. API Key and Secret Exposure

Occurs when credentials or sensitive tokens are exposed through application files, frontend resources, repositories, or API responses.

8\. Hardcoded Credentials

Occurs when usernames, passwords, or other authentication secrets are embedded in application code or configuration.

9\. Password Hash Disclosure

Occurs when password hashes become accessible to unauthorized users.

10\. Personally Identifiable Information (PII) Disclosure

Occurs when applications expose personal information such as addresses, contact details, or identity-related records.

11\. Cloud Metadata Exposure

Occurs when sensitive cloud instance metadata becomes accessible through an unintended request path.

12\. Error-Based Information Leakage

Occurs when application errors disclose information about internal processing, databases, frameworks, or infrastructure.

Professional testing considerations

Review HTTP responses, JavaScript files, source repositories, backup files, error messages, API responses, cloud resources, and publicly accessible application directories.

Information disclosure should be evaluated according to sensitivity, accessibility, and demonstrated impact.

#### Part 10: Web Infrastructure Vulnerabilities

Web infrastructure vulnerabilities affect the systems and configurations responsible for delivering, routing, caching, and protecting web applications.

These weaknesses can occur in DNS, reverse proxies, CDNs, web servers, TLS configurations, and intermediary infrastructure.

1\. Subdomain Takeover

Occurs when a subdomain points to an external service that is no longer controlled by the intended organization, allowing an attacker to claim the associated resource under qualifying conditions.

2\. DNS Misconfiguration

Occurs when DNS records or configurations introduce unintended exposure or security weaknesses.

3\. Dangling DNS Records

Occurs when DNS records reference resources that no longer exist or are no longer controlled.

4\. Host Header Injection

Occurs when applications improperly trust user-controlled HTTP Host information.

5\. Open Redirect

Occurs when applications allow users to influence navigation to external destinations without adequate validation.

6\. CORS Misconfiguration

Cross-Origin Resource Sharing misconfigurations can allow unauthorized origins to access sensitive resources under certain browser and credential conditions.

7\. Content Security Policy (CSP) Misconfiguration

Weak CSP policies may reduce browser-side protection against certain attacks, including XSS.

8\. HTTP Method and Verb Tampering

Occurs when applications or infrastructure enforce inconsistent security restrictions across HTTP methods.

9\. TLS/SSL Misconfiguration

Weak protocol configurations, insecure cipher suites, and certificate validation problems can undermine secure communication.

10\. Security Header Misconfiguration

Improper HTTP security headers can weaken browser security protections.

11\. Cache Poisoning

Web Cache Poisoning occurs when attacker-influenced input affects cached responses that are subsequently delivered to other users.

12\. Web Cache Deception

Web Cache Deception involves manipulating URL interpretation and caching behavior to cause sensitive application responses to be stored inappropriately.

13\. DNS Rebinding

DNS Rebinding exploits changes in DNS resolution to create unexpected interactions between browser-origin policies and network resources.

Professional testing considerations

Investigate DNS records, reverse proxies, CDN behavior, cache keys, HTTP headers, TLS configurations, subdomain ownership, and intermediary request handling.

#### Part 11: Rate Limiting and Resource Abuse

Rate limiting and resource management protect applications against excessive requests, automated abuse, and resource exhaustion.

Weaknesses in these controls can enable account attacks, financial abuse, and service disruption.

1\. Rate Limit Bypass

Occurs when an attacker can circumvent restrictions on the number or frequency of requests.

2\. CAPTCHA Bypass

Occurs when CAPTCHA mechanisms fail to adequately distinguish legitimate interactions from automated abuse.

3\. Account Lockout Bypass

Occurs when authentication protection mechanisms fail to enforce intended account restrictions.

4\. Brute Force Protection Bypass

Occurs when applications inadequately restrict repeated authentication attempts.

5\. Denial of Service (DoS)

Occurs when an application becomes unavailable or degraded because of malicious or excessive resource consumption.

6\. Application-Level DoS

Targets expensive application functionality, processing operations, or backend services.

7\. Resource Exhaustion

Occurs when requests consume excessive CPU, memory, storage, database connections, or other resources.

8\. Regular Expression Denial of Service (ReDoS)

Occurs when specially crafted input triggers computationally expensive regular expression processing.

9\. GraphQL Batching Abuse

Occurs when API batching functionality enables excessive operations or resource consumption.

10\. Email and SMS Abuse

Includes Email Bombing and SMS Bombing, where application functionality can be abused to generate excessive communications.

Professional testing considerations

Evaluate request limits, authentication restrictions, expensive operations, account creation, password recovery, search functionality, API batching, and resource-intensive processing.

Testing must remain within program restrictions and avoid disrupting production services.

#### Part 12: Client-Side and Browser Vulnerabilities

Client-side vulnerabilities affect browser-executed code, DOM manipulation, local storage, frontend frameworks, and communication between browser contexts.

Modern web applications rely heavily on JavaScript, making frontend security an important part of professional bug bounty hunting.

1\. Prototype Pollution

Prototype Pollution occurs when attacker-controlled input modifies JavaScript object prototypes, potentially affecting application behavior or security-sensitive operations.

2\. Client-Side Path Traversal

Occurs when frontend functionality allows user-controlled paths to access unintended resources.

3\. Client-Side Information Disclosure

Occurs when sensitive information is exposed through browser-side application logic or resources.

4\. Insecure postMessage Handling

Occurs when applications process cross-window messages without adequate origin validation or message validation.

5\. Web Storage Exposure

Sensitive information may be exposed through insecure use of browser storage mechanisms.

Relevant storage locations include:

\- Local Storage.

- Session Storage.

- IndexedDB.

- Browser Cache.

6\. WebRTC IP Leakage

WebRTC configurations or implementation behavior may expose network information under certain circumstances.

7\. Cross-Origin Information Leakage

Occurs when browser behavior or application design allows unintended information disclosure across origins.

8\. Browser Security Policy Bypass

Weaknesses in browser security policy implementation can undermine intended protections.

Professional testing considerations

Review frontend JavaScript, browser storage, DOM manipulation, postMessage handlers, source maps, frontend frameworks, and cross-origin communication.

#### Part 13: Cloud and Deployment Vulnerabilities

Modern applications increasingly depend on cloud infrastructure, containers, orchestration platforms, and automated deployment pipelines.

Misconfigurations in these environments can expose application data, credentials, internal services, and administrative functionality.

1\. Cloud Storage Misconfiguration

Occurs when cloud storage resources are configured with inappropriate access permissions.

2\. Amazon S3 Bucket Exposure

Occurs when Amazon S3 resources unintentionally expose files or permit unauthorized operations.

3\. Azure Blob Storage Exposure

Occurs when Azure storage containers expose data through inappropriate access settings.

4\. Google Cloud Storage Exposure

Occurs when Google Cloud Storage resources allow unintended public or cross-account access.

5\. Cloud Metadata Exposure

Occurs when cloud instance metadata becomes accessible through unintended application or network paths.

6\. CI/CD Pipeline Exposure

Occurs when continuous integration and deployment systems expose credentials, source code, build artifacts, or privileged functionality.

7\. Container Misconfiguration

Occurs when container environments use insecure privileges, exposed interfaces, or inappropriate filesystem and network permissions.

8\. Kubernetes Exposure

Occurs when Kubernetes dashboards, APIs, secrets, or management interfaces become accessible without adequate protection.

9\. Exposed Administrative Interfaces

Occurs when administrative panels or management services are unintentionally exposed.

10\. Exposed Development Environments

Occurs when staging, testing, or development systems become accessible outside their intended boundaries.

11\. Exposed Database Services

Occurs when databases are accessible through unintended network paths or insufficient authentication controls.

Professional testing considerations

Identify cloud providers, storage services, public endpoints, deployment infrastructure, exposed secrets, administrative interfaces, and containerized services.

Only test cloud resources and infrastructure explicitly included in the program scope.

#### Part 14: Cryptographic Vulnerabilities

Cryptography protects authentication credentials, communication channels, sensitive data, and application integrity.

Improper cryptographic implementation can undermine these protections even when an application uses established cryptographic algorithms.

1\. Weak Encryption

Occurs when applications rely on outdated or inadequate encryption mechanisms.

2\. Improper Cryptographic Implementation

Occurs when cryptographic algorithms or protocols are implemented incorrectly.

3\. Predictable Randomness

Occurs when security-sensitive tokens or values are generated using predictable random number sources.

4\. Weak Token Generation

Occurs when authentication, recovery, or verification tokens lack sufficient unpredictability.

5\. Cryptographic Key Exposure

Occurs when private keys or other sensitive cryptographic material become accessible to unauthorized users.

6\. JWT Algorithm Confusion

Occurs when token verification incorrectly handles algorithm selection or token-signature requirements.

7\. JWT Key Confusion

Occurs when an application incorrectly interprets or uses cryptographic keys during JWT verification.

8\. JWT Signature Bypass

Occurs when token verification fails to enforce the intended signature validation requirements.

9\. Weak Password Hashing

Occurs when applications use inadequate password hashing mechanisms or configurations.

10\. Certificate Validation Bypass

Occurs when applications fail to properly validate certificates or establish trusted communication channels.

Professional testing considerations

Review password storage, token generation, cryptographic key management, JWT validation, TLS configurations, certificate validation, and sensitive data encryption.

#### Part 15: WebSocket and Real-Time Communication

WebSockets enable persistent, bidirectional communication between browsers and servers.

They are widely used in chat applications, collaboration platforms, financial interfaces, notifications, and real-time dashboards.

Because WebSocket connections maintain ongoing communication, security weaknesses can affect both connection establishment and subsequent message processing.

1\. WebSocket Authentication Bypass

Occurs when WebSocket connections can be established without adequate authentication.

2\. WebSocket Authorization Bypass

Occurs when users can perform operations beyond their authorized permissions through WebSocket messages.

3\. WebSocket IDOR

Occurs when WebSocket messages allow users to access another user's objects or information.

4\. Cross-Site WebSocket Hijacking

Occurs when browser-based WebSocket connections fail to enforce appropriate origin validation.

5\. WebSocket Message Injection

Occurs when untrusted messages are processed without adequate validation.

6\. WebSocket Data Exposure

Occurs when sensitive information is transmitted to unauthorized users or connections.

7\. WebSocket Origin Validation Bypass

Occurs when servers fail to enforce appropriate origin restrictions during connection establishment.

Professional testing considerations

Examine connection authentication, origin validation, message authorization, user isolation, sensitive event subscriptions, and real-time data transmission.

#### Part 16: Advanced and Chained Vulnerabilities

Advanced bug bounty findings frequently involve combinations of multiple weaknesses.

A vulnerability that appears limited in isolation may produce significant security consequences when combined with another vulnerability.

Professional hunters should therefore understand both individual vulnerability classes and their potential relationships.

1\. SQL Injection to Remote Code Execution

Certain SQL Injection vulnerabilities may lead to code execution when database privileges, configuration, and available functionality permit it.

2\. XXE to SSRF

External entity processing may cause an XML parser to initiate unintended server-side requests.

3\. XXE to File Disclosure

Improper XML entity processing may expose local files accessible to the application process.

4\. SSRF to Cloud Credential Exposure

SSRF may provide access to cloud metadata or other internal resources containing sensitive credentials, depending on environmental protections.

5\. SSRF to Remote Code Execution

In certain environments, SSRF may interact with vulnerable internal services or administrative interfaces and contribute to code execution.

6\. LFI to RCE

Local File Inclusion may become more serious when combined with additional weaknesses that allow executable content to enter an included file.

7\. Path Traversal to RCE

Path Traversal may contribute to code execution when unauthorized file placement or modification intersects with executable application resources.

8\. XSS to Account Compromise

XSS may enable unauthorized actions or information access within a victim's browser context. The actual impact depends on application controls and browser protections.

9\. IDOR to Sensitive Data Exposure

An IDOR vulnerability may expose confidential information belonging to other users or organizations.

10\. Authentication Bypass to Account Takeover

An authentication weakness may allow unauthorized access to existing accounts.

11\. Race Condition to Financial Impact

A race condition in payment, transaction, or inventory processing may result in unauthorized financial or business outcomes.

12\. Prototype Pollution to RCE

Certain server-side prototype pollution vulnerabilities may influence application execution and potentially lead to code execution.

13\. Misconfiguration to Privilege Escalation

An exposed administrative interface, insecure cloud configuration, or improperly protected internal service may contribute to unauthorized privilege acquisition.

Professional testing considerations

Identify the root cause of each weakness, establish whether the vulnerabilities can realistically be combined, and demonstrate the resulting security impact without exceeding the program's authorization.

A vulnerability chain should not be reported as a critical finding merely because a theoretical combination is possible. Each link must be supported by reproducible evidence.

#### Conclusion

Professional bug bounty hunting requires a systematic understanding of web application security.

The sixteen categories presented in this article provide a broad framework for identifying vulnerabilities across modern application environments.

Injection vulnerabilities focus on unsafe interpretation of user-controlled input. Cross-site vulnerabilities examine browser security boundaries. Server-side vulnerabilities investigate backend processing and execution. Authentication and authorization vulnerabilities evaluate identity verification and access control. API vulnerabilities examine service interfaces and data access. File handling vulnerabilities investigate upload, storage, processing, and download functionality.

Business logic vulnerabilities focus on application workflows and business rules. Information disclosure examines unintended exposure of sensitive information. Web infrastructure vulnerabilities investigate DNS, HTTP, caching, and security configurations. Rate limiting and resource abuse examine application resilience. Client-side vulnerabilities investigate frontend execution and browser behavior. Cloud and deployment vulnerabilities examine infrastructure security. Cryptographic vulnerabilities evaluate the implementation of security mechanisms. WebSocket vulnerabilities examine real-time communication. Finally, advanced vulnerability chains demonstrate how multiple weaknesses can combine to produce greater security impact.

However, memorizing vulnerability names is not sufficient to become a professional bug bounty hunter.

The real skill is understanding how applications function, identifying trust boundaries, recognizing security assumptions, and systematically testing whether those assumptions can be violated.

A practical approach is to maintain a vulnerability checklist, map every discovered endpoint to relevant vulnerability categories, test application functionality systematically, validate findings, and document reproducible security impacts.

Not every vulnerability is equally valuable. Professional bug bounty hunting prioritizes meaningful security consequences such as unauthorized access, account compromise, sensitive data exposure, privilege escalation, and financial impact.

Ultimately, successful bug bounty hunting is not about finding the largest number of technical weaknesses. It is about discovering genuine security failures, demonstrating their impact, and communicating them through clear, responsible, and technically accurate reports.

The vulnerability categories in this framework provide a foundation for that process.

(This story was written with the assistance of an AI writing program.)

#### #BugBounty #BugBountyHunting #CyberSecurity #WebSecurity #ApplicationSecurity #AppSec #EthicalHacking #PenetrationTesting #WebPenetrationTesting #VulnerabilityAssessment #VulnerabilityResearch #SecurityResearch #OWASP #OWASPTop10 #API Security #APISecurity #CloudSecurity #SQLInjection #XSS #SSRF #XXE #IDOR #RCE #Authentication #BrokenAccessControl #BusinessLogicVulnerabilities #InformationDisclosure #ResponsibleDisclosure #HackerOne #Bugcrowd #Intigriti #Infosec #RedTeam #SecurityTesting #CyberSecurityResearch

[Professional Bug Bounty Hunting: Bug Types](https://medium.com/techaion/professional-bug-bounty-hunting-bug-types-8e3b1dd5bfd3) was originally published in [TechAion](https://medium.com/techaion) on Medium, where people are continuing the conversation by highlighting and responding to this story.
