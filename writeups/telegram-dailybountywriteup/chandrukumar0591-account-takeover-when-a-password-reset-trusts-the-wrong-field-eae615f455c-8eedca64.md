# Account Takeover

- **Source URL:** https://medium.com/@chandrukumar0591/account-takeover-when-a-password-reset-trusts-the-wrong-field-eae615f455cd
- **Fetched from:** https://medium.com/feed/@chandrukumar0591
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Dec 5, 2026 · @chandru

### Introduction

The password reset flow is one of the most sensitive parts of any app. It can change a password without the old one, so if it trusts the wrong piece of data, an attacker can reset *someone else’s* password and take over their account.

This write-up looks at one clear example: a reset flow that decides whose password to change based on a value the user can edit, instead of the secret reset token. It is a form of **broken access control** combined with an authentication failure, and it is almost always rated Critical. The goal here is to understand the pattern and how to build a reset flow that avoids it.

### How a reset should work, and where it breaks

A secure password reset relies on one secret: a random token that is sent only to the account owner’s email.

1. The user requests a reset. The server generates a long random token, ties it to that user’s account, and emails it as a link.
2. The user opens the link and sets a new password. The server looks up which account the token belongs to, checks the token is valid and unexpired, and changes the password for **that** account.
3. The token is then invalidated so it cannot be used again.

The key idea: the **token alone** decides whose password changes. Nothing the user types should override it.

The flow breaks when the server also accepts a user identifier in the reset request, such as an email or user ID field, and trusts that instead of the token. Then the token proves someone started a reset, but a separate editable field decides whose password actually changes. Supplying a different account’s identifier points the reset at that account. Related weak patterns include tokens that are predictable, never expire, can be reused, or are leaked back in a response.

### How I test for it (safely, in a lab)

I only test authorized apps or practice labs. Screenshots here are from **PortSwigger’s free Web Security Academy** authentication labs.

My high-level approach:

1. **Use two test accounts I control,** User A and User B.
2. **Run a normal reset for User A** with an intercepting proxy recording traffic, and note every field in the final reset request.
3. **Look for an identity field** in that request beyond the token, such as an email or user ID.
4. **Check whether that field, not the token, decides the account.** I confirm whether the server binds the reset strictly to the token, or whether a separate editable field can redirect it.
5. **Check the supporting controls:** is the token random, single-use and short-lived, and is it ever leaked in a response?

As with my other write-ups, I keep the exact exploitation steps out of a public post. The value is in understanding the pattern and helping teams build the flow correctly.

### Impact, root cause and the fix

**Impact.** An attacker can reset the password of any account without access to its email, then log in as that user. That is full account takeover: email, personal data, saved payment details, and anything the account can do. No interaction from the victim is needed, so it is rated Critical.

**Root cause.** The reset is bound to an editable field instead of the secret token. The server trusts data the user controls to decide whose password changes.

**How to fix it:**

- **Derive the user only from the token.** The server should look up the account from the token and ignore any user ID or email sent in the reset request.
- **Use strong tokens:** long, random, single-use and short-lived.
- **Invalidate the token** immediately after a successful reset.
- **Never return the token** or the target account in a response.
- **Invalidate existing sessions** after a password change, so an attacker who was logged in is kicked out.

The one-line version for developers: *the reset token, and nothing the user can edit, decides whose password changes.*

### A tester’s checklist

- Is the account derived only from the reset token, never from a user-supplied field?
- Is the token long, random, single-use and short-lived?
- Is the token invalidated after a successful reset?
- Does the token or target account ever appear in a response?
- Are existing sessions invalidated after the password changes?

### Closing

Account takeover through password reset usually comes down to one question: what decides whose password changes? If the answer is anything the user can edit, the flow is at risk. Bind it to the token alone, and the bug disappears. The authentication labs on PortSwigger’s Web Security Academy are a safe, free place to study these flows.

*Thanks for reading. I write about web and API security as I learn. Connect with me on LinkedIn: linkedin.com/in/chandru0509.*
