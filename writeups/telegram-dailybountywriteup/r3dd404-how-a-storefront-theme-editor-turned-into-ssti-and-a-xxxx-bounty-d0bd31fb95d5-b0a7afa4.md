# How a Storefront Theme Editor Turned Into SSTI and a $XXXX Bounty

- **Source URL:** https://medium.com/@r3dd404/how-a-storefront-theme-editor-turned-into-ssti-and-a-xxxx-bounty-d0bd31fb95d5
- **Fetched from:** https://medium.com/feed/@r3dd404
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15047 (id 15047)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
An e-commerce SaaS platform let every merchant upload their own storefront templates. Those templates were rendered by the platform’s server-side Twig engine, with no sandbox in sight. Any free trial account could get its own template code evaluated on production infrastructure. Reported as Critical, and the report earned a $XXXX bounty. The target stays unnamed and identifying details are changed.

#### Recon — Reading the Templates

I signed up for a free trial and went straight to the settings pages. Most hunters go for the API first. I like to start with whatever the platform lets a customer customize, because customization is where a vendor hands you a piece of their own machinery.

The platform ships default listing templates that merchants can download and edit. I opened one expecting plain HTML with a few placeholders. I got this instead (simplified, function names changed):

```
{% set logo = siteinfo('logo_secure_url') %}
{% if data.media1 %}
  <img src="{{ securemedia(data.media1) }}">
{% endif %}
```
Placeholders don’t come with {% set %}, {% if %} and a \~ concatenation operator. This was **Twig**, a full server-side template engine for PHP, with custom functions wired to live store data.

#### The Key Insight — Who Gets to Write Templates?

Template engines are safe while developers write the templates and users only supply data. They turn dangerous the moment a user gets to write the template itself.

So the question was simple: can a merchant hand the server a template and have it rendered?

The Templates settings page answered it. It listed the complete live storefront template set: product.htm, cart.htm, category.htm, the account pages. These are the files behind the pages real shoppers browse. And any account could:

- Create a new named template set
- Upload files into it, including one named exactly product.htm
- Select that set as the store’s active storefront template

#### A Broken Button Almost Hid the Bug

I created a template set, hit Save, and nothing happened. No error message, no spinner. The console showed why:

ReferenceError: angular is not defined

The legacy settings pages referenced AngularJS but never loaded it. The click handler died before sending anything. The network tab confirmed it: zero requests on click. Saving was broken for every user of that page.

It would have been easy to decide the feature was dead and move on. But a dead button is a client-side problem, and the server endpoint behind it was still there. I found the real form in the DOM and submitted it directly:

// locate the real \<form> behind the dead button, then:

form.requestSubmit();

No security control was bypassed here. The request went to the same endpoint the button was meant to call. This time it arrived.

#### Building the Probe

With saving working, I uploaded my own product.htm into the new template set:

```
<p>MATH-{{ 7*7 }}</p>
<p>CONCAT-{{ 'foo' ~ 'bar' }}</p>
<p>SKU-{{ data.sku }}</p>
<p>SELF-{{ _self }}</p>
```
Each line asks a different question:

- 7\*7: does the server evaluate expressions, or echo my text back?
- 'foo' \~ 'bar': is this really Twig? The \~ operator is engine-specific
- data.sku: can my template reach live backend objects?
- \_self: are Twig's special variables exposed?

I set the template set as active and opened a product page.

#### The Result

MATH-49

CONCAT-foobar

SKU-TEST-001

SELF-product.htm

Four for four. The arithmetic was evaluated on the server. Twig operators ran. The template pulled real product data from the backend. \_self resolved.

#### Why \_self Matters

A properly sandboxed Twig setup only lets a template touch an allowlist of tags, filters and functions. Nothing I sent was refused.

That matters because of what unsandboxed Twig can do. In older Twig releases, \_self hands you the template object and, through it, the engine environment. That is the classic registerUndefinedFilterCallback chain to command execution. Newer releases closed that door, but unsandboxed Twig still has well-documented routes through filters such as map and filter that accept a callable.

I did not check which of those applied here. Finding out means running commands.

#### Where I Stopped

**I did not attempt command execution.** The renderer was production code serving real merchants, and nothing suggested my trial account had its own isolated copy. Evaluated arithmetic, live data access and exposed engine internals already prove unsandboxed SSTI. The last step belongs to the vendor’s engineers, in an environment they control.

I reverted the store to its default template right after the test and confirmed it rendered normally again.

I was also careful about reach. The preview URL I used needed my own logged-in session, and the same URL without cookies returned a 404. My trial store had no domain attached, so I never verified an anonymous shopper hitting the injected template on a live store. I wrote exactly that in the report. For SSTI it changes little, because the attacker is the merchant and the victim is the server. Triage teams still notice when you separate what you proved from what you assumed.

#### Impact Summary

- **Any free trial account** can do this, with no verification and no special role
- **Server-side evaluation** of attacker-written template code inside the platform’s rendering pipeline
- **Live data access** from inside the template
- **Core platform code**: the same renderer builds storefront pages for the platform’s merchants
- **Short path to RCE**: unsandboxed Twig has publicly documented chains to command execution

CVSS as demonstrated: AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:N → 6.4 Medium. With the command execution step: AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H → **9.9 Critical**. I recommended triaging it as Critical.

#### The Fix

- Turn on Twig’s sandbox for merchant templates, with a strict allowlist of tags, filters and functions
- Or give merchants a logic-less template language instead of a full engine
- Render merchant templates in isolated workers that hold no platform secrets and no other tenant’s data
- Keep the engine current, since older versions carry the easiest gadget chains

#### The Bounty

I sent this in one report together with three smaller findings: two stored XSS and one user enumeration. The template injection was the only Critical in it. The program paid **$XXXX** for the report.

No shell and no exploit chain. Four probe lines and a clear report were enough.

#### Key Takeaways for Hunters

**1. Download the defaults.** Any file a platform lets you download and customize shows you what engine runs behind it. Template syntax in a default file is a free fingerprint.

**2. User-editable templates are a code execution surface.** Themes, email templates, invoice layouts, listing descriptions, PDF templates. If a customer can edit it and a server renders it, test it for SSTI.

**3. A broken UI is not a dead feature.** When a button does nothing, open the console and the network tab. If the fault is client-side, the endpoint still exists. Features nobody can reach through the UI are features nobody else has tested.

**4. Probe in layers.** Math proves evaluation. An engine-specific operator names the engine. A data object proves backend access. A special variable shows how much of the engine is exposed. Four lines, four answers.

**5. Stop at proof on shared production.** You don’t need a shell for a Critical to be taken seriously. Show the evaluation, name the documented escalation path, and say why you did not take it.

**6. Report what you didn’t prove.** Stating the limits of your testing costs nothing and buys trust for the next report.

#### Final Thought

This bug started with a downloaded template file and nearly ended at a button that did nothing. No scanner was involved. The settings page looked broken, and broken things get skipped. The pages everyone else gives up on are often the ones still worth reading.

Stay curious, start hacking.

**— R3DD**

**X: @R3DD404**

**Discord: @R3DD404**
