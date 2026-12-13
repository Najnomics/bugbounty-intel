# Bug Bounty Hunting — Complete Guide (Part-105)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-105-6016b1f36174?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250910235812/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-105-6016b1f36174
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8862 (id 8862)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-105)

## Understanding the HTTP Origin Header

The HTTP Origin request header indicates the origin (scheme, hostname, and port) of the request. It essentially tells the server where the request is coming from. This is crucial for security, particularly for cross-origin requests.

**How it Works:**

The Origin header is automatically added by the browser in most cross-origin requests and some same-origin requests. It helps the server determine whether it should allow the request based on its Cross-Origin Resource Sharing (CORS) policy.

**Syntax:**

HTTP

Origin: null

Origin: \<scheme>://\<hostname>

Origin: \<scheme>://\<hostname>:\<port>

**Directives:**

- **null:** Indicates that the origin is “privacy sensitive” or an opaque origin. This occurs in specific situations (described below).
- **\<scheme>:** The protocol used (e.g., http, https).
- **\<hostname>:** The domain name or IP address of the origin server.
- **\<port> (Optional):** The port number. If omitted, the default port for the scheme is implied (e.g., 80 for http, 443 for https).

**When is Origin sent?**

Browsers include the Origin header in:

1. **Cross-origin requests:** Requests to a different domain, protocol, or port than the page making the request.
2. **Same-origin requests (most of the time):** Requests to the same origin as the page, *except* for GET and HEAD requests. So, POST, PUT, DELETE, OPTIONS, and PATCH requests to the same origin will usually include the Origin header.

**When is Origin *not* sent (or set to null)?**

There are several scenarios where the Origin header might be null:

- **Opaque Origins:** Origins with schemes other than http, https, ftp, ws, wss, or gopher (including blob:, file:, and data: URLs).
- **Cross-origin images/media:** When loading images, videos, or audio from a different origin.
- **Programmatically created documents:** Documents created with createDocument(), from data: URLs, or without a creator browsing context.
- **Cross-origin redirects:** During redirects across different origins.
- **Sandboxed iframes:** \<iframe> elements with a sandbox attribute that does *not* include allow-same-origin.
- **Network errors:** Responses to requests that result in network errors.
- **no-referrer Referrer-Policy:** When the Referrer-Policy is set to no-referrer for non-CORS requests (like simple form posts).

**Key Differences between Origin and Referer:**

- **Origin:** Contains only the scheme, hostname, and port. It does *not* include the path or query string. It can also be null.
- **Referer:** Contains the full URL of the page making the request (including the path and query string). It can be absent but is never null.

**Importance for Security (CORS):**

The Origin header is fundamental to Cross-Origin Resource Sharing (CORS). CORS is a security mechanism that restricts how a web page from one origin can access resources from a different origin. The server uses the Origin header to determine if a cross-origin request should be allowed based on its CORS policy.

**Example:**

A page at [https://example.com](https://example.com) makes a request to [https://api.example.com/data.](https://api.example.com/data.) The Origin header in the request would be:

HTTP

Origin: [https://example.com](https://example.com)

**In summary,** the Origin header is a crucial part of web security, especially in the context of CORS. It identifies the origin of a request, helping servers decide whether to allow cross-origin access to their resources. Understanding when and how the Origin header is sent is essential for web developers building secure web applications.

## Understanding the HTTP Origin-Agent-Cluster Header

The HTTP Origin-Agent-Cluster response header is an *experimental* feature that allows a page to request to be placed in an *origin-keyed agent cluster*. This means the browser is asked to isolate the page’s resources (like its operating system process) from other origins, even if those origins are same-site. This is primarily a performance optimization.

**How it Works:**

Modern browsers use a multi-process architecture where pages from different origins can run in separate processes. This prevents a resource-intensive page from impacting the performance of other pages. However, same-site, cross-origin pages (e.g., [https://apples.example.org](https://apples.example.org) and [https://oranges.example.org)](<https://oranges.example.org)>) often share the same process due to certain DOM APIs that rely on same-site communication. Origin-Agent-Cluster allows a page to request its own isolated process, even if it’s same-site with another origin.

**Syntax:**

HTTP

Origin-Agent-Cluster: \<boolean>

**Directive:**

- **\<boolean>:** ?1 indicates that the page should be placed in an origin-keyed agent cluster. Any other value (including ?0) is ignored.

**Effect and Limitations:**

When a page sets the Origin-Agent-Cluster header with a value of ?1, it *requests* that the browser allocate dedicated resources (ideally a separate process) to that origin. If the browser honors the request, the Window.originAgentCluster property will return true.

**Consequences of Origin-Keyed Agent Clusters:**

A page in an origin-keyed agent cluster will *not* be able to:

- Use Document.domain.
- Send WebAssembly.Module objects to other same-site, cross-origin pages using postMessage().
- Send SharedArrayBuffer or WebAssembly.Memory objects to other same-site, cross-origin pages.

**Important Notes:**

- **Hint, Not a Guarantee:** Origin-Agent-Cluster is a *hint*. The browser is *not required* to honor it. It might choose to implement the isolation using threads instead of separate processes, or it might ignore the request entirely. It’s a request for performance isolation, not a security feature.
- **All or Nothing for an Origin:** The browser ensures that *all* pages from a given origin are either origin-keyed or *none* of them are. If the *first* page from an origin sets the header, *all subsequent* pages from that origin will be origin-keyed, even if they don’t explicitly set the header. The best practice is to set this header consistently for all pages of a given origin or for none of them.
- **Performance Focus:** This header is intended for performance optimization. It helps isolate resource-intensive pages (e.g., games in iframes) to prevent them from affecting the performance of other pages, even if they are same-site.

**Example:**

An iframe embedded in a page from the same site can request its own origin-keyed agent cluster:

HTTP

Origin-Agent-Cluster: ?1 // In the iframe’s response headers

This can prevent a resource-intensive application running in the iframe from impacting the performance of the main page.

**In summary,** the Origin-Agent-Cluster header is an experimental mechanism to request performance isolation for a page. It’s a hint to the browser to allocate dedicated resources to the origin, which can be useful for resource-intensive applications. However, it’s essential to remember that it’s just a hint, not a guarantee, and it should be used consistently across all pages of a given origin. It’s also important to be aware of the restrictions it places on same-site, cross-origin communication.
