# My Autonomous Hunt Harness Found an Origin-Hostname Bypass That Exposed a Non-Public WordPress Site

- **Source URL:** https://medium.com/@redhunter01/my-autonomous-hunt-harness-found-an-origin-hostname-bypass-that-exposed-a-non-public-wordpress-site-10e04d42b8e1
- **Fetched from:** https://web.archive.org/web/20260912165620/https://medium.com/@redhunter01/my-autonomous-hunt-harness-found-an-origin-hostname-bypass-that-exposed-a-non-public-wordpress-site-10e04d42b8e1
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14905 (id 14905)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My Autonomous Hunt Harness Found an Origin-Hostname Bypass That Exposed a Non-Public WordPress Site

While running my autonomous web-security hunting workflow, I discovered an interesting access-control issue involving a WordPress property that was intentionally not publicly accessible.

The public hostname was protected by an edge redirect that sent every request away from the WordPress application.

At first glance, the site appeared properly walled off.

But my hunt harness discovered another hostname pointing directly to the underlying WP Engine infrastructure.

That origin hostname did not enforce the same access-control policy.

The result was:

**Public hostname → forced redirect**

but:

**Origin hostname → raw WordPress application**

From the origin, an unauthenticated visitor could access the WordPress site, its REST API, the CMS user directory, and the administrator login page.

The most interesting part of this finding was not simply discovering a WordPress REST API.

It was recognizing that the **security control existed at the edge but was not enforced at the origin**.

## The Security Model

The intended architecture appeared to be roughly:

```
Internet
                       │
                       ▼
             hotel-deals.marriott.com
                       │
                       ▼
                Edge / CDN layer
                       │
                 301 Redirect
                       │
                       ▼
              www.marriott.com
```
The production hostname did not expose the WordPress application directly.

Requests such as:

`/wp-json/wp/v2/users`
were redirected away from the application.

That creates the appearance that the underlying CMS isn’t publicly reachable.

But the actual infrastructure looked more like:

```
Internet
   │
   ├── hotel-deals.marriott.com
   │          │
   │          ▼
   │      Edge control
   │          │
   │       301 redirect
   │
   └── americasprod.wpenginepowered.com
              │
              ▼
        WordPress origin
              │
              ├── REST API
              ├── /wp-login.php
              └── CMS user data
```
The second path was the problem.

## How My Autonomous Hunt Harness Found It

The discovery process started with external asset and infrastructure mapping.

My autonomous workflow doesn’t only crawl the primary hostname.

It also tries to understand:

- DNS relationships
- historical hostnames
- origin infrastructure
- CDN behavior
- alternate service names
- passive DNS relationships
- differences between public and infrastructure hosts

During that process, historical passive DNS information exposed a WP Engine hostname associated with the property.

The important clue was the installation name:

`americasprod`
The hostname:

`americasprod.wpenginepowered.com`
also returned a WordPress application whose title was:

`Americas Promotions - Marriott Promotional Pages`
That correlation was enough to make the hostname a strong origin candidate.

## The Differential Test

The next step was simple:

**Compare the public hostname against the suspected origin.**

The public hostname behaved as expected.

A request to the WordPress REST API resulted in a redirect:

```
HTTP/1.1 301 Moved Permanently
Location: https://www.marriott.com/default.mi
```
The same type of request was then sent to the origin hostname.

The result was completely different:

```
HTTP/1.1 200 OK
Content-Type: application/json
```
Instead of redirecting, the origin returned the actual WordPress API response.

This was the key observation.

The edge security policy was hostname-dependent.

It protected:

`hotel-deals.marriott.com`
but did not protect:

`americasprod.wpenginepowered.com`
## The REST API Was Public on the Origin

The next question was:

*What does the exposed WordPress application actually reveal?*


The WordPress REST API was reachable without authentication.

The following endpoint returned user objects:

`/wp-json/wp/v2/users?per_page=100`
The response returned:

`HTTP 200`
with approximately:

```
14,888 bytes
22 user objects
```
No authentication was required.

This turned the origin-hostname bypass into an actual information-disclosure issue rather than merely an infrastructure observation.

## Employee Information in the API

The returned WordPress user objects contained more information than expected for an unauthenticated endpoint.

I was able to recover:

- 22 CMS accounts
- 13 corporate email identities
- 9 additional CMS login usernames

Several email addresses were directly present in user fields.

Others could be derived from author slugs that encoded the email identity.

The exposed corporate identities included addresses corresponding to Marriott employees.

The important security issue isn’t that WordPress has users.

It’s that an **intentionally non-public property exposed its internal CMS user directory to unauthenticated Internet users through an origin that bypassed the public hostname’s access-control policy.**

## The Administrator Login Was Also Exposed

The origin wasn’t limited to the REST API.

The WordPress administrator login page was directly reachable:

`/wp-login.php`
The response returned:

`HTTP 200`
and the WordPress login form.

The homepage itself also loaded successfully from the origin and identified the underlying application as:

`Americas Promotions - Marriott Promotional Pages`
So the origin provided a functioning WordPress application rather than a dead or unrelated host.

## Why This Matters

The important chain was:

```
Hidden / non-public WordPress property
             ↓
Public hostname protected by edge redirect
             ↓
Origin hostname discovered
             ↓
Origin bypasses redirect
             ↓
Raw WordPress application exposed
             ↓
Unauthenticated REST API
             ↓
22 CMS accounts enumerated
             ↓
13 corporate identities exposed
             ↓
9 CMS usernames exposed
             ↓
WordPress login directly reachable
```
This creates useful reconnaissance material for an attacker.

The exposed usernames and corporate identities can be used to make targeted social-engineering or credential-attack attempts more convincing.

I did **not** claim that the exposed accounts were compromised.

The proven issue was the unauthorized enumeration and exposure of the origin application.

## The Most Important Finding: Edge Security Isn’t Origin Security

This is the lesson that stood out most during the hunt.

An edge redirect can look like an access-control mechanism:

```
Request
   ↓
Cloudflare
   ↓
301
   ↓
Application hidden
```
But if the origin is directly reachable:

```
Request
   ↓
Origin
   ↓
WordPress
```
the security boundary can be bypassed entirely.

A CDN rule isn’t sufficient protection if an attacker can communicate directly with the backend.

The origin needs its own security boundary.

## Testing Beyond Enumeration

Once the origin was confirmed, I deliberately tested whether the exposure could be escalated further.

The objective was to determine whether the unauthenticated access represented:

`Information disclosure`
or something more serious such as:

`Unauthenticated CMS modification`
Several potentially dangerous endpoints were tested.

The important result was that multiple escalation paths were properly protected.

## What Was Secure

The following tests did **not** provide unauthenticated write or administrative access.

## REST API writes

Unauthenticated requests to create posts returned:

`401 Unauthorized`
Comments were also protected.

## WordPress settings

Access to:

`/wp-json/wp/v2/settings`
required authentication.

## Private content

Draft/private content did not become publicly readable through the tested endpoints.

## XML-RPC

`xmlrpc.php` returned:

`403`
## WP Engine authentication routes

The tested WP Engine sign-on routes did not provide an administrative authentication bypass.

## Self-registration

Self-registration was disabled.

These negative results were important to document.

They prevented the report from overstating the impact.

## What I Did Not Claim

I did not claim:

- WordPress administrator takeover
- Unauthenticated post creation
- Unauthenticated content modification
- XML-RPC exploitation
- Authentication bypass
- Credential compromise
- Access to private WordPress drafts

Those escalation paths were tested and found to be protected.

The vulnerability was the **origin-level access-control bypass combined with unauthenticated exposure of internal CMS identities and the raw WordPress application.**

## Why the Origin Hostname Was the Key

This is a useful lesson for infrastructure hunting.

When a website appears to be protected by:

- Cloudflare
- Akamai
- Fastly
- AWS CloudFront
- reverse proxies
- WAFs
- CDN redirects

don’t automatically assume the backend is protected.

The question should be:

*What happens if I reach the origin without going through the intended hostname?*


The testing methodology becomes:

```
Primary hostname
      ↓
Understand expected behavior
      ↓
Identify infrastructure
      ↓
Find possible origin
      ↓
Compare responses
      ↓
Test access-control parity
```
The critical comparison here was:

```
PUBLIC HOST
301 → redirect
```
```
ORIGIN HOST
200 → WordPress
```
That difference immediately revealed the security boundary failure.

## Autonomous Hunting Workflow

My hunt harness essentially followed this chain:

```
Asset discovery
      ↓
Passive DNS correlation
      ↓
Hostname extraction
      ↓
Origin candidate identification
      ↓
HTTP fingerprinting
      ↓
Application fingerprinting
      ↓
Public-vs-origin differential testing
      ↓
Access-control analysis
      ↓
REST API enumeration
      ↓
CMS identity extraction
      ↓
Admin endpoint verification
      ↓
Safe escalation testing
      ↓
Impact classification
```
The automation was especially useful because it didn’t stop after discovering an alternate hostname.

It continued asking:

*Is this actually the same application?*


Then:

*Does the security behavior match the public hostname?*


Then:

*What becomes accessible if the origin is reachable?*


And finally:

*Can the exposure be escalated?*


That sequence turned an infrastructure clue into a concrete security finding.

## A General Origin-Bypass Methodology

This technique can be applied to many modern web applications.

## Step 1 — Understand the public behavior

Determine what happens when accessing sensitive paths through the intended hostname.

For example:

```
301
403
401
challenge
```
## Step 2 — Identify infrastructure

Look for:

- DNS records
- historical DNS
- certificate transparency
- passive DNS
- cloud hostnames
- CDN headers
- origin naming patterns

## Step 3 — Fingerprint candidate origins

Confirm that the suspected origin actually serves the same application.

Compare:

- page titles
- HTML structure
- application headers
- assets
- cookies
- API responses

## Step 4 — Perform differential testing

Send the same request to both:

```
Public hostname
Origin hostname
```
Then compare the security behavior.

## Step 5 — Look for hidden application surfaces

If the origin responds directly, inspect the application’s exposed interfaces:

```
/api
/wp-json
/graphql
/admin
/login
```
## Step 6 — Test authorization boundaries

Determine whether the origin exposes:

- user information
- configuration
- private content
- administrative interfaces
- write operations

## Step 7 — Stop at safe proof

Don’t unnecessarily modify production data.

A read-only demonstration can often prove the access-control failure completely.

## Remediation

The strongest remediation is to make the origin inaccessible to arbitrary Internet clients.

Possible approaches include:

## 1. Restrict the origin to the CDN

Use an origin access-control mechanism such as:

- IP allowlisting
- authenticated origin pulls
- mTLS
- provider-supported origin authentication

The exact mechanism depends on the infrastructure.

## 2. Enforce the redirect at the origin

The origin should independently enforce the intended behavior.

The security model should not depend exclusively on:

`Host: hotel-deals.marriott.com`
being routed through a specific edge rule.

## 3. Disable unauthenticated WordPress user enumeration

Restrict:

`/wp-json/wp/v2/users`
for unauthenticated clients where the endpoint isn’t required publicly.

## 4. Remove unnecessary identity information

Corporate email addresses and internal CMS usernames should not be exposed through public author metadata if they aren’t required by the application.

## 5. Protect administrative endpoints

Where appropriate, restrict `/wp-login.php` and `/wp-admin` through additional network or authentication controls.

## The Bigger Bug Bounty Lesson

One of the biggest mistakes when testing CDN-protected applications is assuming:

*“The CDN returned a 301, so the application is inaccessible.”*


That’s only true if the origin cannot be reached independently.

The actual security question is:

*Can I reach the backend without satisfying the security controls enforced by the frontend hostname?*


In this case, the answer was yes.

The public hostname was effectively a walled entrance.

But the origin was another entrance that led directly to the application.

## Final Attack Surface Diagram

The finding can be summarized as:

```
INTERNET
                            │
             ┌──────────────┴──────────────┐
             │                             │
             ▼                             ▼
 hotel-deals.marriott.com       americasprod.wpenginepowered.com
             │                             │
             ▼                             ▼
        Edge / CDN                    WP Engine Origin
             │                             │
             ▼                             ▼
       301 Redirect                 HTTP 200 WordPress
             │                             │
             ▼                             ├── REST API
      Marriott Homepage                   ├── 22 CMS users
                                           ├── 13 corporate identities
                                           ├── 9 usernames
                                           └── /wp-login.php
```
The security control protected one branch but not the other.

## Final Takeaway

This finding reinforced one of my favorite principles in bug bounty hunting:

**Never assume the visible security boundary is the real security boundary.**

The public hostname looked properly protected.

The origin told a completely different story.

My autonomous hunt harness connected the dots:

```
Passive DNS
     ↓
Origin discovery
     ↓
Application fingerprinting
     ↓
Public/origin differential
     ↓
Redirect bypass
     ↓
WordPress exposure
     ↓
User enumeration
     ↓
Administrative surface discovery
```
The interesting vulnerability wasn’t simply:

*“WordPress user enumeration.”*


It was:

*An origin-hostname access-control bypass defeated the edge redirect that was keeping an otherwise non-public WordPress property away from the public Internet.*


The user enumeration and exposed administrative login demonstrated the real-world consequences of that bypass.

And just as importantly, testing the potential escalation paths showed that the application still had meaningful authorization controls in several areas.

That’s the mindset I want my autonomous hunting workflow to follow:

**Find the boundary → find another path around it → compare the security controls → prove what actually becomes accessible → stop before unnecessary impact.**
