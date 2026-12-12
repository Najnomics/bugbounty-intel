# Bug Bounty Hunting — Complete Guide (Part-148)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-148-d5257a470b2d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142839/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-148-d5257a470b2d
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11720 (id 11720)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-148)

The **Preference-Applied****Prefer**

## 🎯 Purpose

The primary role of `Preference-Applied` is to **remove ambiguity** for the client.

- When a client sends a `Prefer` header (e.g., `Prefer: timezone=X, handling=Y`), the server can confirm which requested behaviors it actually applied.
- This header is typically only included when the server’s action might not be immediately obvious or is a custom preference. For example, if the client requested `return=minimal` and the server returns a 204 No Content response, the client can infer that the preference was applied, and the `Preference-Applied` header is often unnecessary.

## 📝 Syntax and Example

## Syntax

The header simply lists the preferences that were successfully applied, using the same syntax as the `Prefer` header.

HTTP

`Preference-Applied: <preference>`
## Example: Confirming Timezone

If a client sends a request preferring a specific timezone:

**Client Request:**

HTTP

`Prefer: timezone=America/Los_Angeles`
The server processes the request, generates the content using the requested timezone, and explicitly confirms its action in the response:

**Server Response:**

HTTP

```
HTTP/1.1 200 OK
Content-Type: application/json
Preference-Applied: timezone=America/Los_Angeles
```
This confirms that the data provided in the response body (e.g., the timestamps) reflects the **America/Los\_Angeles**
