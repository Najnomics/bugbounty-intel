# How a UTF‑7 Quirk Let Me “Break” Email Domain Validation

- **Source URL:** https://medium.com/@marwan20hisham05/how-a-utf-7-quirk-let-me-break-email-domain-validation-5664d2131075?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260505022313/https://medium.com/@marwan20hisham05/how-a-utf-7-quirk-let-me-break-email-domain-validation-5664d2131075
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13477 (id 13477)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# *How a UTF‑7 Quirk Let Me “Break” Email Domain Validation*

I sat there, staring at the registration form.

All I wanted to do was register with `attacker@example.com`, but the lab only accepted `@ginandjuice.shop`.

Classic domain‑based access control. Simple, right? Nah ofcourse then why i created this write-up :).

**The concept of domain-based:**

when you sign up, the backend splits your email at the `@` symbol. If the domain part doesn’t match the trusted one (`In lab -> ginandjuice.shop`), you’re blocked.

But here’s the catch — the application also supports **encoded email local‑parts** (the part before `@`). And the email parser has a *discrepancy*, it decodes the local‑part differently than it checks the domain.

**The hunt for a compatible encoding**

I started probing. Tried `iso-8859-1`, `UTF-8`, even `UTF-16`. Every time, the server rejected my request.

After a dozen attempts, I remembered an old friend – **UTF‑7 with q‑encoding** – a legacy format that modern apps often forget to sanitize.

**The magic payload**

I crafted this:

`=?utf-7?q?attacker&AEA-[unauthorized domain].com&ACA-?=@ginandjuice.shop`
Breakdown:

- `&AEA-` decodes to `@`
- `&ACA-` decodes to a space (which gets ignored)

So to the domain checker, the email looks like `attacker?...@ginandjuice.shop` – valid.

But to the **email delivery system**, the decoded address becomes `attacker@[unauthorized domain].com` – my real mailbox.

**The result**

The confirmation email landed in *my* inbox, not the lab’s. I clicked the link, logged in with the new credentials, and — just to prove the impact — deleted user `carlos`.

Boom. Domain bypass complete with admin privilege.

This isn’t just a lab trick. Real‑world applications sometimes use different parsers for validation vs. action (e.g., one library checks the domain, another decodes the local‑part for sending emails). If those parsers disagree, you have a **business logic vulnerability**.

**What I learned**

- Encoding is not just for fun — it’s an attack surface.
- Always test edge cases like UTF‑7, quoted‑printable, and nested encodings.
- Domain whitelisting is weak if you don’t *normalize* the input first.

**Mitigations :**

- Normalize email addresses *before* validating the domain.
- Reject non‑ASCII or encoded local‑parts unless absolutely needed.
- Use the same parser for validation and delivery.

**Final thought:**

This lab took me from “that’s impossible” to “oh, that’s clever” in under an hour. If you’re learning web security, don’t skip the “weird” encoding labs — they teach you how real bypasses happen.

To read more about this vulnerability, there is a great article by **Gareth Heyes** and a talk by him in **Black Hat** event**.**
