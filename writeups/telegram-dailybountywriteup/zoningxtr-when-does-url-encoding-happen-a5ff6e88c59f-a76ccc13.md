# When Does URL Encoding Happen?

- **Source URL:** https://medium.com/@zoningxtr/when-does-url-encoding-happen-a5ff6e88c59f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250505035220/https://medium.com/@zoningxtr/when-does-url-encoding-happen-a5ff6e88c59f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9503 (id 9503)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 1. User Enters a URL in the Address Bar

- If the user types:

`https://example.com/search?name=John Doe`
- The browser automatically encodes the space:

`https://example.com/search?name=John%20Doe`
# 2. Clicking on a Link (`<a href="">`)

- If the link contains special characters:

`<a href="/profile?bio=I ❤️ cats">Visit</a>`
- The browser encodes it to:

`/profile?bio=I%20%E2%9D%A4%EF%B8%8F%20cats`
# 3. Form Submissions (GET or POST)

- For GET:

`<form method="GET" action="/search">     <input name="query" value="laptop & mouse"> </form>`
- Browser encodes: `query=laptop%20%26%20mouse`
- For POST (with `application/x-www-form-urlencoded`):
- Same encoding applies to the body of the request.

# 4. JavaScript (Client-Side)

- When building URLs dynamically:

``const q = encodeURIComponent("laptop & mouse"); fetch(`/search?q=${q}`);``
# ✅ During the Response (Server Side)

URL encoding is **less common** on the server-side during response, but it still occurs in specific situations:

# 1. Redirects (302, 301, etc.)

- If the server sets a `Location:` header with unsafe characters:

`Location: /home?msg=Welcome back, John!`
- The server must encode it:

`Location: /home?msg=Welcome%20back%2C%20John%21`
# 2. Generating Links in HTML Responses

- If the server returns HTML containing a dynamic link:

`<a href="/profile?name=Jöhn Dœ">Click</a>`
- The backend should encode the parameters before embedding:

`href="/profile?name=J%C3%B6hn%20D%C5%93"`
# 3. APIs Returning Redirect URLs

- If an API returns a JSON response like:

`{   "redirect_url": "https://example.com/next?session=abc+123" }`
- The server must encode the `+` and `=` signs if used as part of data:

`"redirect_url": "https://example.com/next?session=abc%2B123"`
