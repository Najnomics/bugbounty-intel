# Bug Bounty Hunting — Complete Guide (Part-95)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-95-81b5e24c7f11?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501122402/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-95-81b5e24c7f11
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8773 (id 8773)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-95)

# Understanding the HTTP ETag (Entity Tag) Header

The HTTP ETag (Entity Tag) response header is a crucial mechanism for efficient caching and preventing concurrent updates (mid-air collisions) of resources on the web. It acts as a unique identifier for a specific version of a resource.

**How ETags Work:**

When a resource changes at a given URL, the server *must* generate a new ETag value. Clients can then use this ETag to determine if their cached version of the resource is still valid. This avoids unnecessary data transfers and saves bandwidth.

**ETag Syntax:**

HTTP

ETag: W/”\<etag\_value>”

ETag: “\<etag\_value>”

- **W/ (Optional):** Indicates a *weak validator* is used. Weak ETags are easier to generate but less precise for comparisons. They signal that while two representations might be semantically the same, they aren’t necessarily byte-for-byte identical. Weak ETags prevent caching of byte range requests. Strong validators (without W/) are ideal for comparisons and allow caching of range requests, but can be computationally expensive to generate.
- **\<etag\_value>:** The actual entity tag. It’s a string of ASCII characters enclosed in double quotes (e.g., “675af34563dc-tr34”). The method for generating this value is not standardized but is often a hash of the content, the last modification timestamp, or a revision number.

**Key Use Cases:**

**Preventing Mid-Air Collisions:** ETags, combined with the If-Match request header, help prevent concurrent updates from overwriting each other. When a user edits a resource (like a wiki page), the server includes the current resource’s ETag in the response. When the user submits their changes, the If-Match header includes this ETag. If the resource has been modified in the meantime (meaning the ETag values don’t match), the server can return a 412 Precondition Failed error, alerting the user to the conflict.

HTTP

// Server Response:

ETag: “33a64df551425fcc55e4d42a148795d9f25f89d4”

// Client Request (with updated content):

If-Match: “33a64df551425fcc55e4d42a148795d9f25f89d4”

**Caching Unchanged Resources:** When a user revisits a URL, the client can include the ETag of its cached version in the If-None-Match request header. If the server’s current ETag matches the client’s, the server responds with a 304 Not Modified status, indicating that the cached version is still valid. This saves bandwidth because the server doesn’t need to resend the entire resource.

HTTP

// Client Request:

If-None-Match: “33a64df551425fcc55e4d42a148795d9f25f89d4”

// Server Response (resource unchanged):

304 Not Modified

**In summary,** the ETag header is a fundamental part of HTTP caching and concurrency control. It allows for efficient resource management and helps ensure data integrity by preventing accidental overwrites. It’s a widely supported and essential feature of modern web development.

# Understanding the HTTP Expect Header

The HTTP Expect request header allows a client to inform the server about certain expectations it has before sending the full request. This is particularly useful for large requests where the client wants to ensure the server is willing and able to process the request before transmitting a potentially large payload.

**The 100-continue Expectation:**

The most common (and currently only defined) use of the Expect header is with the 100-continue directive. This tells the server that the client is about to send a (likely large) message body and wants to receive a 100 Continue interim response before proceeding.

**How it Works:**

**Client Sends Expect Header:** The client includes the Expect: 100-continue header in its request. This signals to the server that the client is waiting for confirmation before sending the request body.

HTTP

PUT /somewhere/fun HTTP/1.1

Host: origin.example.com

Content-Type: video/h264

Content-Length: 1234567890987

Expect: 100-continue

**Server Responds:** The server examines the request headers. If it’s willing and able to process the request (e.g., authentication is valid, sufficient resources are available), it sends a 100 Continue response.

HTTP

HTTP/1.1 100 Continue

**Client Sends Body:** Upon receiving the 100 Continue response, the client sends the actual message body.

HTTP

\[Video data as content for PUT request\]

**Server Processes Request:** The server processes the complete request, including the message body, and sends a final response (e.g., 200 OK, 201 Created, etc.).

**Benefits of Using Expect: 100-continue:**

- **Reduced Bandwidth Waste:** If the server is going to reject the request anyway (e.g., due to authentication failure or insufficient resources), the client avoids sending a large message body unnecessarily.
- **Improved Efficiency:** This can be especially helpful for large file uploads or other data-intensive operations.

**Handling Expectations:**

- **100 Continue:** As described above, this indicates the server is ready for the message body.
- **417 Expectation Failed:** If the server cannot meet the client’s expectation (e.g., it cannot handle the request for some reason), it returns a 417 Expectation Failed error.
- **Other Status Codes:** The server can also respond with other appropriate status codes, such as 4xx for client errors or 2xx if the request can be handled without further processing, even without a 100 Continue.

**Browser Behavior:**

Most common web browsers do *not* send the Expect header by default. However, some command-line tools and other HTTP clients might.

**In summary,** the Expect header, and specifically the 100-continue directive, provides a mechanism for clients to verify that the server is prepared to handle a request before sending a potentially large amount of data. This can improve efficiency and reduce wasted bandwidth, especially in situations involving large message bodies.
