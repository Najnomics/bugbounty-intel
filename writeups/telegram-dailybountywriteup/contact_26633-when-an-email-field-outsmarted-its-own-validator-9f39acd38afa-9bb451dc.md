# When an Email Field Outsmarted Its Own Validator

- **Source URL:** https://medium.com/@contact_26633/when-an-email-field-outsmarted-its-own-validator-9f39acd38afa?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251105125201/https://medium.com/@contact_26633/when-an-email-field-outsmarted-its-own-validator-9f39acd38afa
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11382 (id 11382)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# When an Email Field Outsmarted Its Own Validator

Sometimes the smallest things reveal the biggest assumptions — like an email input box.

Most developers think validating an email is easy — just use a regex or a library, right?

But the official email specs (RFC 5321 and 5322) are far more flexible than most validators assume. That difference can lead to bypasses, logic bugs, or confusing user behavior.

Let’s walk through a real example, see *why* it happens, and look at how to test and fix it properly.

## **Step 1 — Re-creating the setup**

Here’s roughly what the front-end validator looked like — a simplified version in JavaScript:

```
// Typical naive validator
const emailRegex = /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/;
```
Pretty common, right?

Now let’s run a few tests.

```
["a@alpha.test",
 "\"a\"@alpha.test",
 "john doe@beta.test",
 "\"john doe\"@beta.test"]
 .forEach(addr => console.log(addr, emailRegex.test(addr)));
```
**Output:**

```
a@alpha.test             → true
"a"@alpha.test           → false
john doe@beta.test       → false
"john doe"@beta.test     → false
```
The simple regex fails on both quoted examples — yet all four addresses are *syntactically valid* under the RFC.

So a stricter or smarter validator might allow `"john doe"@beta.test` but reject the unquoted version.

That mismatch alone can create surprises.

## Step 2 — Seeing the RFC in action

Here’s a Python snippet using the built-in `email.utils` and `validate_email` (if installed) to show what’s actually valid:

`from email_validator import validate_email, EmailNotValidError````
for addr in ['a@alpha.test', '"john doe"@beta.test']:
    try:
        valid = validate_email(addr)
        print(addr, " normalized to", valid.email)
    except EmailNotValidError as e:
        print(addr, "❌", e)
```
Output:

```
a@alpha.test normalized to a@alpha.test
"john doe"@beta.test normalized to "john doe"@beta.test
```
So yes — quoted local parts *are legal*.

Most regex-based validators simply ignore this because they only allow a subset of RFC-compliant formats.

## Step 3 — Why it matters

When the front end and the backend don’t share the same idea of “valid,” you can get:

- **Logic gaps:** A client may block an address that the API would accept (or vice versa).
- **Normalization issues:** `"user"@example.test` and `user@example.test` might end up as two separate records.
- **Injection risk:** If any part of that local string is concatenated unsafely into queries or logs, weird characters can cause trouble.

Even if the quoted form isn’t directly exploitable, it’s a perfect example of *where assumptions break down*.

## Step 4 — Fixing it properly

For developers, the goal isn’t to allow every exotic format — it’s to be **consistent** and **explicit**.

### Use a real parser

`from email_validator import validate_email````
def is_valid_email(addr):
    try:
        validate_email(addr)
        return True
    except:
        return False
```
### Canonicalize before storing

`normalized = validate_email(addr).email.lower()`
### Define your business rules

If your system doesn’t want to support quoted local parts, reject them *intentionally* with a clear rule, not by accident.

### Validate server-side

JavaScript checks are for UX. Always re-validate on the backend before database queries or password resets.

## Step 5 — For security testers

If you’re testing input validation:

1. Try RFC-compliant edge cases:

- `"name with space"@domain.test`
- `user+tag@domain.test`
- `user@[127.0.0.1]`

2\. Compare what the front end accepts vs what the backend actually processes.

3\. Look for normalization or case-sensitivity issues

4\. Report inconsistencies clearly — these are the foundation of bypasses.

## Conclusion

The moral here isn’t “quote your payloads” — it’s **understand your validators**.

Most email regexes on the web implement *subset validation*, not *RFC validation*.

That’s fine, as long as every component in your system uses the *same rules*.

So next time you audit a login, signup, or password-reset flow, remember:

even something as simple as an email address can surprise you.
