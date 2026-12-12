# Two P2 Stored XSS Bugs in the Same App — One Hiding in a Form, One Hiding in a Dependency

- **Source URL:** https://yahya-hcini.medium.com/two-p2-stored-xss-bugs-in-the-same-app-one-hiding-in-a-form-one-hiding-in-a-dependency-be7b62ebbeeb
- **Fetched from:** https://yahya-hcini.medium.com/feed
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15046 (id 15046)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How I found two separate P2 Stored XSS vulnerabilities on the same target — one in a custom form builder, the other in a vulnerable PDF.js dependency.*

### 1. Introduction

I wasn’t looking for anything specific that day.

The target was a workforce management platform featuring checklists, forms, onboarding packs, document uploads, and other HR-related functionality.

What caught my attention wasn’t a particular feature. It was the application’s role structure:

- **User**
- **Admin**
- **Owner**

Whenever I encounter this kind of hierarchy, I ask myself one question:

*Can content created by a lower-privileged user eventually be rendered in the browser of a higher-privileged user?*

If the answer is yes, that’s usually a good place to start looking.

In this case, the answer was yes. Twice.

### 2. Responsible Disclosure

Both vulnerabilities were reported through the platform’s Vulnerability Disclosure Program (VDP) on Bugcrowd.

To protect the affected organization, its name, domain, and identifying information have been redacted throughout this writeup.

### 3. Finding #1 — Stored XSS in the Custom Form Builder

### 3.1 Understanding the functionality

The platform allows administrators to create forms for checklists, workflows, and employee onboarding.

One available field type is **Open Ended**, which provides a simple text input.

The interesting part was how this content was handled:

1. An Admin creates a form and enters a question.
2. The form is saved.
3. An Owner can later open the same form to review or edit it.

This created a potential trust-boundary issue:

**Content created by an Admin was eventually displayed to an Owner.**

### 3.2 Testing the input

I inserted an HTML-based XSS test payload into the Question field:

\<img src=x onerror="alert(document.domain)">

After saving the form, I opened it normally.

Nothing happened.

The application displayed the input as plain text, suggesting that this particular rendering context handled the content safely.

Instead of stopping there, I tried another interaction: **Edit**.

### 3.3 The unexpected behavior

When the Owner opened the form in edit mode, the same previously saved input was interpreted as HTML.

The event handler executed.

This confirmed that the application handled the same user-controlled content differently depending on the rendering context.

- Normal view: input rendered as text.
- Edit view: input interpreted as HTML.

The issue was not the input itself, but the inconsistent output encoding between the two views.

### 3.4 Attack scenario and impact

The attack chain was straightforward:

1. An Admin creates a form containing the malicious input.
2. The application stores the question.
3. An Owner opens the form in edit mode.
4. The browser executes the injected JavaScript in the application’s origin.

This creates a privilege-boundary vulnerability: a lower-privileged user can introduce content that executes in a higher-privileged user’s browser.

Depending on the application’s session protections and available functionality, this could potentially lead to unauthorized actions performed with the victim’s privileges.

**Severity: P2**

### 4. Finding #2 — Stored XSS Through a Vulnerable PDF.js Dependency

### 4.1 Investigating the document viewer

The platform also included a Documents module.

Users could upload documents into packs, including onboarding paperwork and documents intended to be completed or signed by other users.

Uploaded PDFs were displayed through an embedded PDF viewer.

Before testing the viewer, I checked its bundled dependency version.

The application was using:

**PDF.js 2.14.305**

This caught my attention because the version was affected by **CVE-2024–4367**.

### 4.2 Identifying the vulnerable dependency

CVE-2024–4367 affects PDF.js through insufficient validation of a font-related property during PDF rendering.

Under the affected conditions, a specially crafted PDF can trigger JavaScript execution in the origin of the page displaying the document.

This makes the issue particularly interesting: the impact is not necessarily limited to the PDF viewer itself.

### 4.3 Proof of Concept

To validate the issue, I used a minimal proof of concept:

alert(document.domain)

I embedded the test into a PDF and uploaded it through:

**Documents → Create a Pack → Add Document → Document to Complete or Sign**

After opening the document in the viewer, the JavaScript executed and displayed the application’s domain.

This confirmed that the PDF content could trigger JavaScript execution in the application’s origin.

### 4.4 Finding additional attack surfaces

After confirming the vulnerability in one location, I investigated whether the same PDF viewer was reused elsewhere.

I identified three affected entry points:

FeatureVulnerable functionalityDocumentsPDF preview inside document packsOnboardingPDF preview inside onboarding packsProfile → DocumentsFill in the document

The same vulnerable component was reused across these features.

This meant the vulnerability was not restricted to one upload workflow.

**One vulnerable dependency, multiple attack surfaces.**

### 4.5 Security impact

JavaScript execution in the application’s origin can expose authenticated functionality to malicious document content.

Depending on the application’s security controls, potential consequences include:

- Unauthorized actions through the victim’s authenticated session.
- Access to information available to the victim.
- Manipulation of application functionality.
- Potential privilege abuse if an administrator or owner opens the malicious document.

Because uploaded documents can remain available inside document packs, the attack could affect users who open the document later.

**Severity: P2**

### 5. Remediation and an Important Correction

There is one correction worth documenting.

In my original report, I recommended upgrading PDF.js to version **3.11.174**.

That recommendation was incorrect.

The actual fix for CVE-2024–4367 was introduced in **PDF.js 4.2.67**.

For environments that cannot upgrade immediately, the documented mitigation is:

isEvalSupported: false

The important lesson here is simple:

**Always verify the fixed version against the original security advisory rather than relying only on changelog summaries.**

### 6. Key Takeaways

These two findings reinforced several important testing principles.

### 6.1 Test role boundaries, not just inputs

An input that appears harmless when viewed by its creator may become dangerous when displayed to another role.

Always investigate who creates content and who eventually consumes it.

### 6.2 Test different rendering contexts

A field can be safely rendered in one view and unsafely rendered in another.

Don’t stop testing after the first harmless response. Check edit modes, previews, exports, and other places where the same data is displayed.

### 6.3 Check dependencies early

Identifying the PDF.js version immediately exposed a known vulnerability without requiring complicated testing.

Dependency fingerprinting can be a valuable part of application security assessments.

### 6.4 Follow shared components across the application

Finding a vulnerable library in one feature should lead to investigating every other feature that uses it.

The initial discovery may represent only one entry point into a much larger attack surface.

### 6.5 Document mistakes and corrections

The incorrect fixed-version recommendation in my original report was a reminder that technical accuracy matters just as much as vulnerability discovery.

A good report should document not only what was found, but also what was learned during the process.

### 7. Final Thoughts

Neither finding required sophisticated tooling, complex fuzzing, or an elaborate exploitation chain.

Both started with simple questions:

- Who creates this content?
- Who eventually views it?
- How does the application render it?
- Is the same component reused elsewhere?

The first vulnerability exposed a weakness in the application’s role-based content handling.

The second demonstrated how a vulnerable third-party dependency could affect multiple features across the platform.

**Sometimes, the most valuable discoveries come from following data across trust boundaries rather than looking for complicated payloads.**

Happy hacking! 🚀
