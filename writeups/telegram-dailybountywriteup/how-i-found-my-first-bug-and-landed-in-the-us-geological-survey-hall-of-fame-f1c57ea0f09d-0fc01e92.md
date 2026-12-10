# How I Found my First Bug and Landed in the US Geological Survey Hall of Fame

- **Source URL:** https://zarxhnebula.medium.com/how-i-found-my-first-bug-and-landed-in-the-us-geological-survey-hall-of-fame-f1c57ea0f09d
- **Fetched from:** https://zarxhnebula.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15039 (id 15039)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
woah woah woah

This was my first ever bug by the way

found this bug on the primary scientific research agency of the U.S. Department of the Interior

No crazy zero-day, no reverse-engineered React masterpiece — just me poking around :)

And this is my first ever walkthrough of hunting legacy endpoints, breaking out of HTML attributes, and turning a getcntys.php parameter into a valid Reflected XSS on a .gov domain!!

Sometimes, the most rewarding bugs are hiding in plain sight inside an old-school .php file doing something completely ordinary—like loading a list of counties lol.

While hunting on the **U.S. Geological Survey (USGS)** Vulnerability Disclosure Program via Bugcrowd, I stumbled across a classic Reflected Cross-Site Scripting (XSS) vulnerability on www.pwrc.usgs.gov. It was simple, clean, zero-click, and ultimately earned me a spot in the **USGS Hall of Fame**.

So, Here is the full story…

### 1. The Recon

Modern web apps get all the attention, which means legacy portals on large government and research domains often sit untouched for years.

While enumerating endpoints under the USGS Patuxent Wildlife Research Center (www.pwrc.usgs.gov), I noticed paths belonging to the Bird Banding Laboratory portal (/BBL/Bander\_portal/login/). Among them was a small helper script:

/BBL/Bander\_portal/login/getcntys.php

Endpoints named things like getcntys.php ("get counties") are **goldmines** for basic input-handling checks.

They exist for one simple job: accept a parameter from the frontend, look up matching options, and spit back an HTML snippet—usually a \<select> dropdown menu.

And whenever legacy PHP generates HTML on the fly, one question immediately comes to mind:

**does it sanitize what it reflects??**

### 2. Finding the Reflection

I started probing the endpoint with standard query parameters to see how the server responded.

When I passed a value into the p\_opt parameter, the response returned an HTML \<select> tag and my input was reflected directly inside one of its attributes.

To test whether special characters were properly encoded, I sent a harmless probe containing a double quote ("):

https://www.pwrc.usgs.gov/BBL/Bander\_portal/login/getcntys.php?p\_opt=test"probe

In a secure application, the server converts " into " so the browser treats it as plain text.

Instead, the raw HTML response came back with the double quote completely unencoded. That single unescaped " meant I wasn't trapped inside the attribute value anymore—I could step out of it and write my own attributes directly onto the \<select> tag.

### 3. Crafting a Zero-Click PoC

In many Reflected XSS scenarios, breaking out of an attribute inside a hidden or non-interactive tag requires tricking a user into hovering or clicking somewhere.

An HTML \<select> element, however, is a form control—which means it supports the **autofocus** attribute.

When a browser renders a form element with autofocus, it immediately focuses on that element the moment the page loads. Pair autofocus with an **onfocus** event handler, and your JavaScript runs automatically with **zero user interaction**.

### The Payload

" autofocus onfocus=alert(document.domain) x="

### Proof of Concept Request

GET /BBL/Bander\_portal/login/getcntys.php?p\_opt=%22%20autofocus%20onfocus%3Dalert(document.domain)%20x%3D%22 HTTP/1.1

Host: www.pwrc.usgs.gov

### How the Server Rendered It

\<select name="" autofocus onfocus=alert(document.domain) x="">

\<!-- Dynamically populated county options -->

\</select>

As soon as the URL loaded in the browser, autofocus triggered onfocus, popping an alert box displaying www.pwrc.usgs.gov—proving arbitrary JavaScript execution in the origin's context.

### ***PoC Execution***

### 4. Why It Matters

A classic mistake in beginner bug bounty reports is treating alert(document.cookie) as the finish line rather than the proof of a deeper risk.

Because this Reflected XSS executes in the trusted context of www.pwrc.usgs.gov, an attacker could craft a malicious link and send it to an authenticated portal user or researcher. Once opened, the injected script could:

- **Read or modify page content** within the portal session.
- **Perform unauthorized actions** on behalf of a logged-in user.
- **Harvest sensitive session data or tokens** accessible to the DOM.
- **Abuse user trust** by presenting spoofed login prompts hosted on an official .gov domain.

### 5. Remediation: How to Fix It

Fixing attribute-context Reflected XSS comes down to context-aware output encoding:

1. **Encode user input before rendering:** In PHP, wrap reflected values inside HTML attributes with htmlspecialchars($input, ENT\_QUOTES, 'UTF-8') so quotes and angle brackets are neutralized.
2. **Validate expected parameter formats:** Restrict p\_opt to an allowlist of expected characters or formats before processing it.
3. **Enforce a strong Content Security Policy (CSP):** Restrict inline event handlers and untrusted script execution as a defense-in-depth layer.

### 6. Proof & Disclosure Timeline

Responsible disclosure is what makes Vulnerability Disclosure Programs work. I documented the exact endpoint, reproduction steps, HTML reflection snippet, and remediation guidance, and submitted the report through Bugcrowd under the USGS VDP.

- **Vulnerability Reported:** Submitted via Bugcrowd (USGS Vulnerability Disclosure Program)
- **Triage & Validation:** Confirmed by the security team as a valid Reflected XSS
- **Resolution:** Patched on www.pwrc.usgs.gov (p\_opt output properly sanitized)
- **Recognition:** Added to the official **USGS Hall of Fame**

Bugcrowd submission dashboard confirming the report status as Resolved

Official acknowledgment on the U.S. Geological Survey Vulnerability Disclosure Program Hall of Fame.

Eeeee my first ever hall of fameee im so happyyyy!!!

### Key Takeaways for Hunters

- **Don’t ignore boring endpoints.** Helper scripts like getcntys.php, lookup.php, or search.php often bypass the sanitization applied to main application views.
- **Match your payload to the HTML tag.** Knowing which elements accept autofocus (\<input>, \<select>, \<textarea>, \<button>) turns an ordinary attribute injection into a clean, zero-click PoC.
- **Keep reports clear and actionable.** I guess security teams love concise reproduction steps, exact reflection snippets, and practical fixes — especially on VDPs where clarity speeds up triage and remediation.

\[when the emails of bug acceptance landed in my inbox, I literally couldnt stop staring at them for two days — It really feels amazing!!\]

By ZarxhNebula
