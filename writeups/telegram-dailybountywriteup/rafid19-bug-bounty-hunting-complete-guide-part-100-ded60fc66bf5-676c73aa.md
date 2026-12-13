# Bug Bounty Hunting — Complete Guide (Part-100)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-100-ded60fc66bf5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502065510/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-100-ded60fc66bf5
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8815 (id 8815)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-100)

# Understanding the HTTP If-Range Header

The HTTP If-Range request header makes a range request conditional. It’s used when a client wants to retrieve a specific portion (or range) of a resource but only if that resource hasn’t been modified since the last time the client accessed it.

**How it Works:**

If-Range allows clients to resume interrupted downloads or fetch parts of a large file efficiently. It checks if the resource has changed before sending a range request. If the resource is the same, the server sends the requested range (a 206 Partial Content response). If the resource has changed, the server sends the *entire* resource (a 200 OK response).

**Syntax:**

HTTP

If-Range: \<day-name>, \<day> \<month> \<year> \<hour>:\<minute>:\<second> GMT // Using Last-Modified

If-Range: \<etag> // Using ETag

**Directives:**

- **\<etag>:** An entity tag uniquely representing the requested resource. It’s a string of ASCII characters in double quotes (e.g., “675af34563dc-tr34”). *Weak ETags (prefixed with W/) must not be used* in If-Range. Only strong ETags are allowed.
- **\<day-name>, \<day>, \<month>, \<year>, \<hour>, \<minute>, \<second>, GMT:** These directives are used when comparing against the Last-Modified header. They represent the date and time of the last modification, formatted according to HTTP date conventions.

**Key Points:**

- **Conditional Range Request:** If-Range makes a Range request conditional. The range is only served if the resource hasn’t changed.
- **Last-Modified or ETag:** If-Range can be used with either the Last-Modified date or an ETag, but *not both* in the same request.
- **Strong ETags Only:** Only strong ETags can be used with If-Range. Weak ETags are not permitted.
- **Resuming Downloads:** The most common use case is resuming interrupted downloads. The client can use If-Range to check if the resource has been updated since the last part was downloaded.

**How it Works in Practice:**

1. **Initial Request:** The client requests a resource and receives it along with either a Last-Modified header or an ETag header.
2. **Interrupted Download:** The download is interrupted.
3. **Resuming Download:** The client sends a new request with a Range header specifying the portion of the resource it still needs. It also includes the If-Range header with the Last-Modified date or ETag it received earlier.
4. **Server Check:** The server compares the If-Range value (either the date or the ETag) with the current version of the resource.
5. **Server Response:**

- **Resource Unchanged:** If the resource is the same, the server sends a 206 Partial Content response containing the requested range.
- **Resource Changed:** If the resource has been modified, the server sends a 200 OK response with the *entire* resource. The client must then restart the download from the beginning.

**Examples:**

HTTP

If-Range: Wed, 21 Oct 2024 07:28:00 GMT // Using Last-Modified

If-Range: “67ab43” // Using ETag

**In summary,** the If-Range header is a valuable tool for efficiently handling range requests, particularly for resuming interrupted downloads. It ensures that the client receives the correct portion of the resource and avoids inconsistencies if the resource has been updated on the server. It uses either the Last-Modified date or a strong ETag to perform this check.

# Understanding the HTTP If-Unmodified-Since Header

The HTTP If-Unmodified-Since request header makes a request conditional based on the resource’s last modification date. The server will only process the request (e.g., send the resource for GET, or accept the resource for POST, PUT, etc.) if the resource on the server has *not* been modified since the date and time specified in the If-Unmodified-Since header. If the resource *has* been modified since then, the server responds with a 412 Precondition Failed error.

**How it Works:**

If-Unmodified-Since is used for optimistic concurrency control. It’s a way for clients to ensure that they’re not overwriting changes made by others when updating a resource. It also has applications with range requests.

**Syntax:**

HTTP

If-Unmodified-Since: \<day-name>, \<day> \<month> \<year> \<hour>:\<minute>:\<second> GMT

**Directives:**

- **\<day-name>:** One of Mon, Tue, Wed, Thu, Fri, Sat, or Sun (case-sensitive).
- **\<day>:** Two-digit day of the month (e.g., “04” or “23”).
- **\<month>:** One of Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec (case-sensitive).
- **\<year>:** Four-digit year (e.g., “2023”).
- **\<hour>:** Two-digit hour (e.g., “09” or “23”).
- **\<minute>:** Two-digit minute (e.g., “00” or “59”).
- **\<second>:** Two-digit second (e.g., “00” or “59”).
- **GMT:** Greenwich Mean Time. HTTP dates are *always* in GMT.

**Use Cases:**

1. **Optimistic Concurrency Control (with POST, PUT, etc.):** Imagine a wiki or collaborative editing environment. A user retrieves a document and starts editing it. While they’re editing, another user makes changes and saves them. If the first user then saves their changes, they’ll overwrite the second user’s work. If-Unmodified-Since prevents this. When the first user retrieves the document, the server sends a Last-Modified header. When the user submits their changes, they include the If-Unmodified-Since header with the value from the Last-Modified header. If the document has been modified in the meantime, the server returns a 412 Precondition Failed error, notifying the user of the conflict.
2. **Range Requests (with Range header):** If-Unmodified-Since can be used with range requests to ensure that the requested fragment comes from an unmodified document. This is useful for resuming downloads or retrieving parts of a file.

**Example:**

HTTP

If-Unmodified-Since: Wed, 21 Oct 2024 07:28:00 GMT

**Server Behavior:**

- **Resource Unchanged:** If the resource has *not* been modified since the specified date, the server processes the request as usual.
- **Resource Modified:** If the resource *has* been modified, the server returns a 412 Precondition Failed error.

**Key Difference from If-Modified-Since:**

If-Unmodified-Since checks if the resource has *not* been modified since the given date, while If-Modified-Since checks if it *has* been modified.

**In summary,** If-Unmodified-Since is a mechanism for conditional requests based on the last modification time of a resource. It’s primarily used for optimistic concurrency control to prevent overwriting changes and can also be used with range requests. It helps maintain data integrity in collaborative environments and ensures consistent retrieval of resource fragments.
