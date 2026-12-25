# API VULNERABILITIES

- **Source URL:** https://medium.com/@adithyakrishnav001/api-vulnerabilities-9b68a0bd87a8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240903193104/https://medium.com/@adithyakrishnav001/api-vulnerabilities-9b68a0bd87a8
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7157 (id 7157)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# API VULNERABILITIES

Information Disclosure


A site that is using the WordPress API may unknowingly be sharing user information with anyone who navigates to the API path /wp-json/wp/v2/users, which returns all the WordPress usernames.

Eg: GET [https://www.sitename.org/wp-json/wp/v2/users](https://www.sitename.org/wp-json/wp/v2/users)

Error messages when interacting with API may expose sensitive information about resources, users, the API’s architecture, like server or database versions and understanding issues with the application. The following information can also be leveraged in an attack: software

packages, operating system information, system logs, and software bugs.

Broken Object Level Authorization


When an API provider allows an API consumer access to resources they are not authorized to access.

User A sends a GET request to [https://bestgame.com/api/v3/users?id=5501](https://bestgame.com/api/v3/users?id=5501) and receives the response:

{

“id”: “5501”,

“first\_name”: “Vamp”,

“username”: “vamp.cap.6”

}


If an API endpoint does not have object-level access controls, it won’t perform checks to make sure users can only access their own resources. User A will be able to successfully request User B’s resources.

When User A sends a GET request to User B resource at id 5502, https://

bestgame.com/api/v3/users?id=5502

{

“id”: “5502”,

“first\_name”: “Hellboy”,

“username”: “hell-boy-1”

}


By detecting patterns within API paths and parameters, you should be able to predict other potential resources.

GET /api/resource/**1** 

GET /user/account/find?user\_id=**15**

POST /company/account/**Apple**/balance

POST /admin/pwreset/account/**90**

→ In these instances, you can probably guess other potential resources,

like the following, by altering the values:

GET /api/resource/**3**

GET /user/account/find?user\_id=**23**

POST /company/account/**Google**/balance

POST /admin/pwreset/account/**111**

In most cases, Object IDs can be quite complicated to discover due to the complexities, like ID: `249b0f9d3631-439d-a84f-8e9e341453b3`

Broken User Authentication


Refers to any weakness within the API authentication process. Occurs when API provider either doesn’t implement an authentication protection mechanism or implements a mechanism incorrectly.

RESTful APIs are supposed to be stateless. In order to be stateless, the provider shouldn’t need to remember the consumer from one request to another.**APIs often require users to undergo a registration process in to obtain a unique token, and then include the token within each request.** If the token generation process doesn’t rely on a high level of randomness there is a chance we’ll be able to create our own token. Look for weaknesses in API token, token generation process and token handling. We might be **able to detect hardcoded tokens in JavaScript source files** or capture them as we analyze a web application.

If a password reset feature requires you to provide an email address and a four-digit code to reset your password and if the **API allowed you to make as many requests as you wanted**, a four-digit code would require only 10,000 requests to **guess the code** and reset any user’s password.

**API key exposed** in public repositories: A publicly exposed API key is the equivalent of discovering a username and password.

Excessive Data Exposure


Excessive data exposure is when an API endpoint responds with more information than is needed to fulfill a request. **Asking someone(API) for their name and having them respond with their name, date of birth, email address, phone number, and the identification of every other person they know.**

GET /api/v3/account?name=Cloud+Strife

JSON in the response:

{

“id”: “5501”,

“first\_name”: “Cloud”,

“last\_name”: “Strife”,

“privilege”: “user”,

“representative”: \[

“name”: “Don Corneo”,

“id”: “2203”

“email”: “[dcorn@gmail.com](mailto:dcorn@gmail.com)”,

“privilege”: “super-admin”

“admin”: true

“two\_factor\_auth”: false,

}


Requested a single user’s account information, and the provider

responded with information about the person who created my account,

including the administrator’s full name, the admin’s ID number, and

whether the admin had two-factor authentication enabled.

Lack of Resources and Rate Limiting


Too many requests(lack of rate limiting) without enough resources will lead to the provider’s systems crashing and becoming unavailable — *a denial of service (DoS) state.*

When testing an API that have rate limiting, check if that rate limiting works, by sending a barrage of requests to the API. If it works you should

receive response informing you that you’re no longer able to make additional requests, usually in the form of an HTTP 429 status code.

Broken Function Level Authorization


API providers will often have different roles for different types of accounts, such as public users, merchants, partners, administrators, and so on. A BFLA is present if you are able to use the functionality of another privilege level or group. **Consider a vulnerable banking API you might be able to access the information of other accounts, transfer money and actually update the account information.**

An API might not always use administrative endpoints for administrative functions. Instead, these functions could rely on HTTP methods like **GET, POST, PUT,** and **DELETE**. If the provider doesn’t restrict the HTTP methods a consumer can use, **making an unauthorized request with a different method** could reveal a BFLA vulnerability.**The easiest way to discover BFLA is to find administrative API documentation and send requests as an unprivileged user that test admin functions and capabilities.** If access controls are in place, you’ll likely receive an HTTP 401 Unauthorized or 403 Forbidden response. However, if you’re able to make successful requests, you have discovered a BFLA vulnerability.

Mass Assignment


When an API consumer includes **more parameters in their requests than the application intended** and the application adds these parameters to code variables or internal objects. In this situation, **a consumer may be able to edit object properties or escalate privileges.**

Eg: Api's intended parameters are :

{

“User”: “scuttleph1sh”,

“Password”: “GreatPassword123”

}


In the API documentation there is an additional key, “isAdmin”, then the attacker tries to send the request as:

{

“User”: “scuttleph1sh”,

“Password”: “GreatPassword123”,

“isAdmin”: true

}


If the API does not sanitize the request input, it is vulnerable to mass

assignment and the attacker gets admin privileges. **Looking for interesting parameters in the API documentation and intercepting API requests and responses could also reveal parameters worthy of testing.**

Security Misconfigurations


All the mistakes developers could make within the supporting security configurations of an API. Security misconfigurations are weaknesses that include **misconfigured headers**, misconfigured transit encryption, the **use of default accounts**, the acceptance of **unnecessary HTTP methods**, a lack of **input sanitization**, and verbose error messaging.

A lack of input sanitization can allow attackers to upload malicious payloads to the server. Misconfigured headers can result in sensitive information disclosure, downgrade attacks, and cross-site scripting attacks.

HTTP/ 200 OK

— snip — 

X-Powered-By: VulnService 1.11

X-XSS-Protection: 0

X-Response-Time: 566.43


The X-Powered-By header **reveals backend technology**. You could use information like this to **search for exploits published** for that version of software. An **X-XSS-Protection** value of 0 indicates no protections are in place, and a value of 1 indicates that protection is turned on. If the **X-Response-Time** header has a consistent response time for records that do not exist, for example, but increases its response time for certain other records, this could be an indication that those records exist.

HTTP/UserA 404 Not Found

— snip — 

X-Response-Time: 25.5

HTTP/UserB 404 Not Found

— snip — 

X-Response-Time: 25.5

HTTP/UserC 404 Not Found

— snip — 

X-Response-Time: 510.00


Vulnerability scanners such as **Nessus, Qualys, OWASP ZAP,** and **Nikto.** These scanners will automatically check the **web server version information, headers**, **cookies**, **transit encryption configuration**, and **parameters** to see if expected security measures are missing.

Injections


Occurs due to lack of input sanitization. The infrastructure might treat data from the request as code and run it. **Verbose error messaging**, **HTTP response codes**, and **unexpected API behavior** can all be clues that you may have discovered an injection flaw.

Improper Assets Management


When an organization exposes APIs that are either retired or still in development. It can lead to excessive data exposure, information disclosure, mass assignment, improper rate limiting, and API injection. **Old API** versions are more likely to contain vulnerabilities because they are no longer being patched and upgraded. You can discover it by paying close attention to **outdated API documentation**, **changelogs**, version history on **repositories** and also by **fuzzing**, or brute-force requests.

If API documentation is not updated along with the API’s endpoints it could contain **references to portions of the API** that are **no longer supported**. APIs still in development often use paths such as */alpha/, /beta/, /test/, /uat/, and /demo/*. */v1/, /v2/, /v3/,* and so on expose versioning information.

If you know that an API is now using “*apiv3.org/admin”* but part of the API **documentation** refers to “*apiv1.org/admin”*, you could try testing different endpoints to see if ***apiv1*** or ***apiv2*** is still active, changelog may disclose the reasons why v1 was updated or retired.

Business Logic Vulnerabilities


Intended features of an application that attackers can use maliciously.

POST /api/v1/login HTTP 1.1

Host: example.com

— snip — 

UserId=hapihacker&password=arealpassword!&MFA=true


There is a chance that we could bypass multifactor authentication by simply altering the parameter MFA to false.

You can search API documentation for telltale signs like:

“Only use feature X to perform function Y.”

“Do not do X with endpoint Y.”

“Only admins should perform request X.”

These statements may indicate that the API provider is trusting that

you won’t do any of the discouraged actions, as instructed. When you attack

their API, make sure to disobey such requests to test for the presence of

security controls.

Automated scanners will have a difficult time detecting these issues, as the flaws are part of the API’s intended use. **Study the application’s business logic with an adversarial mindset, and try breaking any assumptions that have been made**.

*Reference: “Hacking APIs: Breaking Web Application Programming Interfaces” book by Corey J. Ball.*
