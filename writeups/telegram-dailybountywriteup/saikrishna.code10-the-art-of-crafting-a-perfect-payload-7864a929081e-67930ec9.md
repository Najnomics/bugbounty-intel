# The Art of Crafting a Perfect Payload

- **Source URL:** https://medium.com/@saikrishna.code10/the-art-of-crafting-a-perfect-payload-7864a929081e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250718191553/https://medium.com/@saikrishna.code10/the-art-of-crafting-a-perfect-payload-7864a929081e
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10255 (id 10255)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Art of Crafting a Perfect Payload

*One payload. That’s all it takes to tip the scale from defense to dominance. Ready to master the art?*

# The Mindset: Think Like the Target

Before writing a payload, pause. Ask yourself:

- What OS and architecture is this? Windows? Linux? Something weird?
- Are there defenses in place? AV, EDR, WAF, CSP?
- What kind of app is it — web, desktop, mobile, IoT?
- What’s getting filtered, transformed, or encoded?

This isn’t about tossing random payloads and hoping for the best. Smart recon wins. Know your target like you know your tools.

# Types of Payloads You’ll Actually Use

If you’re testing a web app, you’re probably messing with things like XSS, SQL injection, template injection, or remote command execution. Each of these needs a different kind of payload:

- **XSS**: You’re up against filters, content security policies, and WAFs. You can’t just drop `<script>alert(1)</script>` anymore. It’s all about finding clever ways to sneak your script through—maybe using SVG tags, event handlers, or base64-encoded tricks.
- **SQL Injection**: The syntax matters. A payload that works on MySQL might totally break on MSSQL. You have to know how each DB engine handles quotes, comments, and functions.
- **SSTI (Server-Side Template Injection)**: These are super engine-specific. Jinja2, Twig, and Velocity all have different ways of rendering inputs. You need to test the waters to see what you’re dealing with before dropping in payloads.
- **RCE (Remote Command Execution)**: Once you get to this point, it’s about OS-specific command payloads. Are you dealing with Linux? Use bash one-liners. Is it Windows? Powershell is your friend. Craft accordingly.

# Crafting the Right XSS Payload for the Job

So you’ve found an injection point — but your payload doesn’t fire. That’s not failure; it’s feedback.

Different filters, different rendering contexts, and different browser behaviors call for **different strategies**. Here’s how to adapt.

# Basic payload blocked?

`<script>alert(1)</script> <!-- blocked everywhere -->`
Try SVG-based bypass:

`<svg onload=alert(1)>`
SVGs are valid HTML and can often sneak past naive filters. Bonus: most filters don’t look closely at tag-based event handlers like `onload`.

# Use `eval(atob(...))` for obfuscation:

`<svg onload=eval(atob('YWxlcnQoMSk='))>`
The browser decodes YWxlcnQoMSk=, which becomes alert(1) — making detection harder.

If `onload` or `onerror` gets filtered

Some apps strip event handlers aggressively.

## **Switch to less common triggers:**

`<details open ontoggle=alert(1)>`
or

`<video><source onerror=alert(1)></video>`
These aren’t as popular — which means they’re less likely to be blocked.

# If you’re stuck inside an attribute

If your input lands here:

`<input value="{INJECT_HERE}">`
You can’t just inject a tag. Instead, break out of the attribute.

`" autofocus onfocus=alert(1) x="`
This ends the `value` attribute and adds an event-based payload.

# If your payload shows up in a `<script>` block

Now you’re dealing with JavaScript context — time to break out cleanly.

Example:

`<script>var name = "{INJECT_HERE}";</script>`
**Use:**

`";alert(1);//`
This breaks the string, injects your code, and comments out the rest.

# If you’re inside inline JavaScript (JSON, JS config)

Sometimes your payload gets JSON-encoded or shows up in inline scripts.

**Test with:**

`\u003Cscript\u003Ealert(1)\u003C/script\u003E`
**Or this classic trick:**

`<script>eval(atob('YWxlcnQoMSk='))</script>`
The browser decodes the base64 and runs `alert(1)`.

# JavaScript Prototype Pollution → XSS

If you can’t inject directly, pollute indirectly.

`__proto__[innerHTML] = "<img src=x onerror=alert(1)>"`
If a client-side library later reflects or renders user input based on object properties (e.g., with `.innerHTML`), your payload fires.

# 🕵️ If There’s a WAF or CSP in Place

You’ve crafted the perfect payload — but nothing happens. That’s often your signal that **security controls are active**, like:

- **WAFs (Web Application Firewalls)** — block known XSS patterns
- **CSP (Content Security Policy)** — restrict inline scripts, external resources, or even JavaScript execution

## 🔓 WAF Bypass Tricks

Let’s get creative.

**String obfuscation:**

`<script>Function('al'+'ert(1)')()</script>`
**Split script tags:**

`<scr<script>ipt>alert(1)</script>`
**Unicode encodings:**

`<script>\u0061lert(1)</script>`
**Base64-decoded JS:**

`<img src=x onerror="eval(atob('YWxlcnQoMSk='))">`
# 🧩 CSP-Bypass Concepts

If there’s a CSP that blocks inline scripts, you’ll need to *inject in places that don’t rely on* *\<script>*

Examples:

- **Hijack a whitelisted domain** (e.g., find a subdomain with XSS that’s allowed in `script-src`)
- **Use** **data:**
 **or** **blob:**
 **URIs** if permitted:

`<iframe src="data:text/html,<script>alert(1)</script>"></iframe>`
# Payloads Are Precision Tools, Not Magic Bullets

Crafting the perfect payload isn’t about memorizing every possible script — it’s about understanding **context**, **filters**, and **defenses**. Whether you’re dealing with reflected XSS, bypassing CSPs, or injecting in obscure vectors, the key is mindset and adaptability.

For an extensive list of real-world-tested XSS payloads, check out the incredible open-source reference:

👉 [PayloadBox XSS Payload List on GitHub](https://github.com/payloadbox/xss-payload-list)

**Credits**: Big thanks to the contributors of [PayloadBox](https://github.com/payloadbox/xss-payload-list) for maintaining this valuable collection. Use it as a reference and springboard for your own payload crafting.
