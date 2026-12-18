# From P4 to P1 — Day 27

- **Source URL:** https://medium.com/@cyb3rD1vvya/from-p4-to-p1-day-27-xml-json-api-parser-vulnerabilities-6505aebdfb8e
- **Fetched from:** https://medium.com/feed/@cyb3rD1vvya
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Series:** From P4 to P1: The Bug Hunter’s Journey

**Day:** 27

**Topic:** XML, JSON & API Parser Vulnerabilities

**Category:** Application Security

### Introduction

APIs are responsible for exchanging data between applications, services, and users.

Most modern applications rely on formats such as JSON and XML to process requests and responses. Although these formats are widely used, the way an application parses and interprets incoming data can introduce unexpected security weaknesses.

Consider a simple API request:

POST /api/profile HTTP/1.1

Host: example.com

Content-Type: application/json

```
{
  "username": "testuser",
  "role": "user"
}
```
What happens if the application receives unexpected data types, duplicate properties, malformed structures, or a different content type?

Does every component interpret the request in the same way?

These questions can uncover weaknesses involving parser inconsistencies, unsafe type handling, and validation bypasses.

Let’s explore how to identify these issues during authorized API security testing.

### 1. Understanding API Parsers

A parser converts incoming data into a structure that an application can understand.

For example, a JSON parser converts:

```
{
  "username": "divya",
  "active": true
}
```
into application-readable values.

Applications commonly process:

- JSON requests.
- XML documents.
- Form URL-encoded data.
- Multipart requests.
- CSV imports.
- SOAP messages.

A security problem can occur when the parser, validation layer, and application logic interpret the same input differently.

### 2. JSON Type Confusion

JSON supports different data types:

- String
- Number
- Boolean
- Object
- Array
- Null

Applications sometimes expect one type but receive another.

For example, the application expects:

```
{
  "quantity": 5
}
```
You can compare this with controlled variations:

```
{
  "quantity": "5"
}
```
```
{
  "quantity": true
}
```
```
{
  "quantity": null
}
```
```
{
  "quantity": []
}
```
Observe:

- Does the application reject unexpected types?
- Does it convert values automatically?
- Does validation behave consistently?
- Does the application store an unexpected value?
- Does the behavior affect business logic?

**Important:** A type conversion or validation error alone is not necessarily a vulnerability. Demonstrate a security-relevant consequence.

### 3. Duplicate JSON Properties

Some JSON implementations or application components handle duplicate object properties differently.

Consider:

```
{
  "role": "user",
  "role": "admin"
}
```
Different parsers or processing layers may retain the first value, retain the last value, or reject the document.

During authorized testing, investigate whether duplicate properties produce inconsistent authorization or validation behavior.

Questions to ask:

- Does the API reject duplicate keys?
- Which value is retained?
- Does a gateway interpret the request differently from the backend?
- Does the behavior affect security-sensitive properties?

Do not assume duplicate keys automatically result in privilege escalation.

### 4. Content-Type Confusion

Content-Type tells the server how the request body should be interpreted.

Common examples include:

Content-Type: application/json

Content-Type: application/xml

Content-Type: application/x-www-form-urlencoded

During API testing, compare how an endpoint responds to supported and unsupported content types.

For example, a JSON request:

POST /api/profile HTTP/1.1

Host: example.com

Content-Type: application/json

```
{
  "display_name": "Test User"
}
```
Compare it with:

POST /api/profile HTTP/1.1

Host: example.com

Content-Type: text/plain

```
{
  "display_name": "Test User"
}
```
Observe whether the server:

- Accepts the request.
- Rejects unsupported media types.
- Applies the correct validation.
- Processes the body through an unexpected parser.

A server accepting multiple content types is not automatically vulnerable. The important question is whether this creates a security control bypass.

### 5. XML Parser Inconsistencies

XML processing introduces additional security considerations.

For example:

\<?xml version="1.0"?>

\<user>

\<username>testuser\</username>

\<active>true\</active>

\</user>

Potential testing areas include:

- Malformed XML handling.
- Unexpected namespaces.
- DTD processing.
- External entity resolution.
- XML schema validation.
- Differences between XML parsers.

External entity resolution can introduce XXE vulnerabilities, which we explored in Day 25.

For this article, focus on parser behavior and validation consistency.

Use harmless XML documents and avoid attempting to access sensitive files or internal services.

### 6. Mass Assignment Through API Parsing

Mass assignment occurs when an application automatically maps request properties to internal object attributes without adequately restricting which properties users can modify.

For example, an API may expect:

```
{
  "display_name": "Test User"
}
```
But the application may also accept unexpected properties:

```
{
  "display_name": "Test User",
  "account_status": "active"
}
```
Investigate whether unexpected properties are:

- Rejected.
- Ignored.
- Accepted but not persisted.
- Persisted without authorization.

A property appearing in the request is not proof of mass assignment.

You must verify that a protected property is actually changed and that the change violates the application’s intended authorization model.

### 7. HTTP Parameter Pollution

HTTP Parameter Pollution (HPP) occurs when multiple parameters with the same name are supplied in a request.

Example:

GET /api/profile?id=101&id=102 HTTP/1.1

Host: example.com

Different components may interpret repeated parameters differently.

One component may use the first value, another may use the last, and another may combine them.

During authorized testing, examine:

- Duplicate query parameters.
- Duplicate form parameters.
- Repeated JSON properties.
- Differences between proxy and backend behavior.

The security impact depends on whether this inconsistency can bypass validation, authorization, or other controls.

### 8. Testing with Burp Suite

Burp Suite Repeater is useful for comparing parser behavior.

A practical workflow:

1. Identify an API endpoint.
2. Capture a legitimate request.
3. Send it to Repeater.
4. Record the normal response.
5. Change one input property at a time.
6. Test expected and unexpected data types.
7. Compare supported Content-Type values.
8. Inspect duplicate parameter behavior.
9. Verify whether unexpected properties are persisted.
10. Document any security-relevant differences.

Avoid changing multiple variables in a single request. Isolated testing makes results easier to interpret.

### 9. Testing with cURL

You can perform basic API parser tests using cURL.

**Normal JSON request:**

curl -i -X POST "https://example.com/api/profile" \

-H "Content-Type: application/json" \

-H "Authorization: Bearer YOUR\_TEST\_TOKEN" \

-d '{"display\_name":"Test User","quantity":5}'

**Unexpected data type:**

curl -i -X POST "https://example.com/api/profile" \

-H "Content-Type: application/json" \

-H "Authorization: Bearer YOUR\_TEST\_TOKEN" \

-d '{"display\_name":"Test User","quantity":"five"}'

**Unsupported content type:**

curl -i -X POST "https://example.com/api/profile" \

-H "Content-Type: text/plain" \

-H "Authorization: Bearer YOUR\_TEST\_TOKEN" \

--data '{"display\_name":"Test User"}'

Use authorized test accounts and endpoints. Compare the responses and verify any changes through the application’s normal interface or API.

### 10. Common False Positives

ObservationWhy it is not enoughAPI accepts different data typesIt may intentionally support type conversionDuplicate JSON keys are acceptedNo security impact may existAPI accepts text/plainThe application may safely process itUnexpected property appears in a requestIt may be ignored by the serverXML parser returns an errorAn error does not establish exploitationDuplicate parameters produce different responsesDifferent behavior alone is not necessarily a security issueAPI returns HTTP 200It does not prove that the intended operation succeeded

Focus on actual application behavior and demonstrable impact.

### 11. Example Vulnerability Report

**Title:** Inconsistent JSON Parsing Allows Authorization Validation Bypass

**Severity:** Depends on the demonstrated impact.

### Description

During the security assessment, the API was found to handle duplicate JSON properties inconsistently across its request-processing components.

A controlled test using an authorized account demonstrated that the validation layer and backend application interpreted a security-sensitive property differently.

This allowed the request to bypass an expected validation control and produce an unauthorized application state change.

### Steps to Reproduce

1. Log in using an authorized test account.
2. Capture the relevant API request using Burp Suite.
3. Send the request to Repeater.
4. Identify the property involved in the validation process.
5. Submit a controlled request containing duplicate properties.
6. Observe how the API processes the request.
7. Verify the resulting application state using the test account.
8. Capture the request and response as evidence.

### Impact

An attacker may be able to bypass application validation if different processing components interpret the same input differently.

The resulting impact depends on the affected property and whether it influences authorization, account state, or another security-sensitive operation.

### Remediation

- Reject duplicate JSON object properties where appropriate.
- Use consistent parsing behavior across application components.
- Validate data types using strict schemas.
- Enforce server-side authorization.
- Reject unsupported Content-Type values.
- Allowlist accepted request properties.
- Normalize input before security-sensitive validation.
- Keep parser libraries updated.
- Add regression tests for parser inconsistencies.

**Reporting reminder:** This is an example report structure. Do not claim an authorization bypass unless you have reproduced and verified the unauthorized state change.

### 12. OWASP and CWE Mapping

Choose mappings based on the actual root cause:

- **OWASP Top 10: A04:2021 — Insecure Design:** Relevant when request-processing design creates inconsistent security enforcement.
- **OWASP Top 10: A08:2021 — Software and Data Integrity Failures:** Relevant when trust in processed data is not adequately protected.
- **CWE-20:** Improper Input Validation.
- **CWE-436:** Interpretation Conflict.
- **CWE-915:** Improperly Controlled Modification of Dynamically-Determined Object Attributes.
- **CWE-444:** Inconsistent Interpretation of HTTP Requests (HTTP Request/Response Smuggling), where the specific conditions apply.

Do not assign every mapping to every parser issue. Select the one that accurately describes the root cause.

### 13. API Parser Testing Checklist

- Identify JSON and XML endpoints.
- Understand expected request schemas.
- Test unexpected JSON data types.
- Check duplicate JSON properties.
- Compare supported Content-Type values.
- Inspect repeated query parameters.
- Review XML parser behavior.
- Check server-side validation.
- Investigate unexpected property persistence.
- Verify authorization independently.
- Compare behavior across application layers.
- Confirm the actual security impact.
- Capture reproducible evidence.
- Prepare a professional report.

### Final Thoughts

API security testing is not only about discovering exposed endpoints or missing authentication.

It is also about understanding how applications interpret the data they receive.

Different parsers, validation layers, and backend components can sometimes disagree about the meaning of the same request. These differences deserve attention when they affect security controls.

Remember:

**The same input should not produce conflicting security decisions across application layers.**

### Tomorrow — Day 28

**Prototype Pollution: Understanding JavaScript Object Manipulation Vulnerabilities**

We’ll explore prototype inheritance, unsafe object merging, common JavaScript attack surfaces, practical testing approaches, and how to distinguish harmless behavior from exploitable vulnerabilities.
