# Bug Bounty Hunting — Complete Guide (Part-99)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-99-a31faa45f6b8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501115845/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-99-a31faa45f6b8
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8804 (id 8804)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-99)

# Understanding the HTTP If-Modified-Since Header

The HTTP If-Modified-Since request header makes a GET or HEAD request conditional. The server will only send the requested resource (with a 200 OK status) if it has been modified *after* the date and time specified in the If-Modified-Since header. If the resource hasn’t been modified since that time, the server responds with a 304 Not Modified status, *without* a body, saving bandwidth. The Last-Modified response header from a previous request (if available) provides the last modification date.

**How it Works:**

If-Modified-Since is a mechanism for browser caching. When a browser has a cached version of a resource, it can use If-Modified-Since to check if the server’s version is newer. If the resource hasn’t changed, the server tells the browser to use its cached copy, avoiding a full download.

**Syntax:**

HTTP

If-Modified-Since: \<day-name>, \<day> \<month> \<year> \<hour>:\<minute>:\<second> GMT

**Directives:**

- **\<day-name>:** One of Mon, Tue, Wed, Thu, Fri, Sat, or Sun (case-sensitive).
- **\<day>:** Two-digit day of the month (e.g., “04” or “23”).
- **\<month>:** One of Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec (case-sensitive).
- **\<year>:** Four-digit year (e.g., “2023”).
- **\<hour>:** Two-digit hour (e.g., “09” or “23”).
- **\<minute>:** Two-digit minute (e.g., “00” or “59”).
- **\<second>:** Two-digit second (e.g., “00” or “59”).
- **GMT:** Greenwich Mean Time. HTTP dates are *always* in GMT.

**Example:**

HTTP

If-Modified-Since: Wed, 21 Oct 2024 07:28:00 GMT

**Key Considerations:**

- **GET and HEAD Only:** If-Modified-Since can only be used with GET and HEAD requests.
- **If-None-Match Precedence:** If both If-Modified-Since and If-None-Match headers are present, If-None-Match takes precedence, *unless* the server doesn’t support If-None-Match. If-None-Match (using ETags) is generally the preferred caching mechanism.
- **Caching:** If-Modified-Since is primarily used for browser caching.
- **Last-Modified:** The server typically provides the Last-Modified response header in previous responses. The client then uses this value in the If-Modified-Since header to check for updates.

**How it Works in Practice:**

1. **Initial Request:** The client requests a resource. The server sends the resource along with a Last-Modified header.
2. **Subsequent Request:** The client requests the same resource again. It includes the If-Modified-Since header, using the value from the Last-Modified header received earlier.
3. **Server Check:** The server compares the If-Modified-Since date with the resource’s actual modification time.
4. **Server Response:**

- **Resource Unchanged:** If the resource hasn’t been modified, the server sends a 304 Not Modified response with no body.
- **Resource Modified:** If the resource has been modified, the server sends the updated resource with a 200 OK status.

**In summary,** If-Modified-Since is a mechanism for conditional GET and HEAD requests, enabling efficient caching by allowing clients to check if a resource has been updated since their last retrieval. It helps reduce bandwidth consumption and improve website performance. However, If-None-Match (using ETags) is generally preferred when available due to its greater accuracy and flexibility.

# Understanding the HTTP If-None-Match Header

The HTTP If-None-Match request header makes a request conditional based on the resource’s ETag. For GET and HEAD requests, the server will only send the requested resource (with a 200 OK status) if the resource’s ETag *does not* match any of the ETags provided in the If-None-Match header. For other methods (like PUT), the request will only be processed if the ETag of the existing resource *does not* match any of the provided values.

**How it Works:**

If-None-Match is primarily used for caching and preventing accidental overwrites. It allows clients to efficiently check if a cached resource is still up-to-date or to ensure that a resource doesn’t already exist before uploading it.

**Syntax:**

HTTP

If-None-Match: “\<etag\_value>”

If-None-Match: “\<etag\_value>”, “\<etag\_value>”, …

If-None-Match: \*

**Directives:**

- **\<etag\_value>:** Entity tags uniquely representing the requested resources. These are strings of ASCII characters enclosed in double quotes (e.g., “675af34563dc-tr34”). While ETags can have a W/ prefix indicating weak validation, If-None-Match *always* uses weak comparison. The W/ prefix is therefore effectively ignored.
- **\*:** The asterisk is a special value. For GET and HEAD, it means “if the resource exists”. For other methods (like PUT), it can be used to check if a resource with the given identity *does not* already exist.

**Use Cases:**

1. **GET and HEAD for Caching:** If-None-Match is commonly used to update a cached entity. The client sends the ETag of its cached version in the If-None-Match header. If the server’s ETag is different (meaning the resource has changed), the server sends the updated resource. If the ETags match, the server sends a 304 Not Modified response, and the client uses its cached version.
2. **PUT to Prevent Overwrites or Ensure Resource Creation:** When used with PUT and the \* value, If-None-Match can ensure that a file is only uploaded if it *doesn’t* already exist. This prevents accidental overwrites and is a solution to a variation of the lost update problem.

**Examples:**

HTTP

If-None-Match: “bfc13a64729c4290ef5b2c2730249c88ca92d82d” // Check against a specific ETag

If-None-Match: W/”67ab43", “54ed21”, “7892dd” // Check against multiple ETags (weak comparison)

If-None-Match: \* // Check if the resource exists (for GET/HEAD) or does not exist (for PUT)

**Server Behavior:**

- **GET and HEAD:** If the condition in If-None-Match fails (ETags match), the server returns 304 Not Modified with relevant cache headers (Cache-Control, Content-Location, Date, ETag, Expires, Vary).
- **Other Methods (e.g., PUT):** If the condition fails, the server returns 412 Precondition Failed.

**Precedence:**

When both If-None-Match and If-Modified-Since are present, If-None-Match takes precedence if the server supports it.

**In summary,** If-None-Match is a powerful tool for conditional requests, enabling efficient caching and preventing data loss due to accidental overwrites. It is the preferred mechanism for handling conditional GET and HEAD requests when ETags are available and can be used with PUT to conditionally create resources.
