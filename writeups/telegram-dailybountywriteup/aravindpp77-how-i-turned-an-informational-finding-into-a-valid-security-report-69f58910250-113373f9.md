# How I Turned an “Informational Finding” Into a valid security report

- **Source URL:** https://medium.com/@aravindpp77/how-i-turned-an-informational-finding-into-a-valid-security-report-69f589102507?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250903132255/https://medium.com/@aravindpp77/how-i-turned-an-informational-finding-into-a-valid-security-report-69f589102507
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10696 (id 10696)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Turned an “Informational Finding” Into a valid security report

As someone just starting out in responsible disclosure, I’ve learned that the line between “informational only” and “real impact” can sometimes be surprisingly thin. This is the story of how I stumbled across what looked like a harmless cloud storage misconfiguration — and how digging a little deeper turned it into a confirmed issue that a major SaaS provider created a remediation work item for.

## The Setup: Testing With Permission

I was testing the login flow of a client’s application (with their approval). During that process, I noticed the login used a third-party hosted identity service. Out of curiosity, I opened the browser’s network tab and began inspecting the JavaScript files loaded during the login.

That’s when I spotted something unusual.

## The Curious Domain

One of the scripts referenced a domain that looked like a content delivery endpoint:

`https://cdn.contents.redacted.com/`
Naturally, I wanted to see what was at the root of that domain. To my surprise, it returned an Amazon S3 bucket listing in XML format.

At first glance, it didn’t look dangerous:

Bucket name

Object keys (filenames & folder paths)

Metadata (timestamps, ETags, sizes)

AWS account identifiers

Direct file downloads were blocked with 403 Access Denied. At this stage, I thought: Okay, maybe this is just an informational issue.

## The “dev” Clue

Looking closer at the domain, I noticed it contained aws-dev in the path:

`https://cdn.content.aws-dev.redacted.com/`
That was an important detail. It suggested this bucket was tied to a development or staging environment, not production.

Why does this matter?

Dev often mirrors prod: Staging systems usually use the same code and integrations, just in a parallel environment.

Weaker controls: Development environments are sometimes less tightly secured, but still expose sensitive business logic.

Recon value: Even without production secrets, an attacker could learn about internal release cadences, SDK usage, and payment provider integrations.

This single string — dev— hinted that I shouldn’t dismiss the finding so quickly.

## Digging Deeper

Instead of stopping there, I checked whether the keys listed in the XML could be appended to the CDN URL.

That’s when things got interesting.

## Example 1 – JSON Payment Config

`https://cdn.content.redacted.com/something/something.json`
This file revealed structured data describing supported payment providers and methods, such as:

PayPal, Stripe, Adyen

Apple Pay, Google Pay, Venmo, Klarna, SEPA, ACH, Bancontact

Applicable countries and currencies

Flags like:

requiresBillingDetails, requiresEmail, requiresPhone


Internal mappings between provider fields and the platform’s data model

## Example 2 – Release Candidate JavaScript

`https://cdn.content.redacted.com/124-rc/something.js`
This file contained JavaScript used for payment flows and referenced third-party SDKs.

## Example 3 – Environment Clues

Folder names such as:

123-rc/

something-fix/

aws-dev/


…hinted at internal release cadences and staging environments.

Even icons like

 `https://cdn.content.redacted.com/icons/visa.svg` were retrievable, showing the bucket was actively serving payment-related assets.

## The Escalation

I reported this responsibly. Initially, the response was that it was “informational only” since no sensitive files were directly exposed.

But after I provided the JSON/JS evidence, the security team:

Reproduced the behavior

Acknowledged the new risk

Created a work item to remediate it

While I didn’t receive a bounty or Hall of Fame mention (since this was handled through a non-rewarding disclosure program), I did get valuable confirmation: my persistence turned what looked like a “non-issue” into a valid finding.

## What I learned from this

- Don’t dismiss “low severity” right away. Bucket listings, verbose error messages, and metadata can sometimes lead to deeper issues.
- Context matters. An exposed file might not contain passwords, but business logic, supported payment methods, or integration details can still be sensitive.
- Watch for environment clues. Strings like dev, staging, or test in a URL may look harmless, but they often lead to real-world impact.
- Impact > Technique. What matters is explaining why the issue could be abused, not just what you saw.
