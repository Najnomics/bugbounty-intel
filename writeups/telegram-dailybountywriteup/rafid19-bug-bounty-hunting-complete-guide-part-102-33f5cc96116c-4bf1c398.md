# Bug Bounty Hunting — Complete Guide (Part-102)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-102-33f5cc96116c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250220004352/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-102-33f5cc96116c
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8839 (id 8839)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-102)

# Understanding the HTTP Link Header

The HTTP Link header provides a way to express relationships between resources in HTTP headers. It’s functionally equivalent to the HTML \<link> element but allows the server to communicate these relationships *before* the HTML document is even fully received. This can be used to optimize resource loading.

**How it Works:**

The Link header allows the server to hint to the client about related resources, enabling the client to preconnect to servers, preload critical assets, or fetch other metadata.

**Syntax:**

HTTP

Link: \<uri-reference>; param1=value1; param2=”value2"

- **\<uri-reference>:** The URI of the related resource, enclosed in \< and > and percent-encoded.
- **parameters:** Semicolon-separated parameters, equivalent to attributes of the HTML \<link> element. Values can be quoted or unquoted.

**Key Use Cases and Examples:**

**Preconnect:** rel=”preconnect” hints to the browser that it should establish an early connection to the specified origin. This can reduce latency for subsequent requests to that origin.

HTTP

Link: \<https://example.com>; rel=”preconnect”

**Preload:** rel=”preload” tells the browser to fetch a resource as early as possible. This is useful for critical resources like fonts, scripts, or stylesheets that are needed for the initial render of the page. The as parameter specifies the type of resource being preloaded.

HTTP

Link: \</style.css>; rel=preload; as=style

Link: \</script.js>; rel=preload; as=script

Link: \</font.woff2>; rel=preload; as=font; type=”font/woff2"

**Fetch Priority:** The fetchpriority attribute can be used in conjunction with preload to give the browser hints about the relative importance of the fetched resource. Values can be high, low, or auto (the default). Note that browser-specific prioritization and the effect of fetchpriority are subject to change.

HTTP

Link: \</style.css>; rel=preload; as=style; fetchpriority=”high”

**103 Early Hints:** Link headers can be sent with 103 Early Hints responses, allowing the browser to start preconnecting or preloading resources even before the main response is ready. This further optimizes resource loading.

**Pagination:** The Link header can be used to provide pagination information for APIs or other resources that are split across multiple pages.

HTTP

Link: \<https://api.example.com/issues?page=2>; rel=”prev”, \<https://api.example.com/issues?page=4>; rel=”next”

**Other Link Relations:** While the Link header supports many link relations (defined in the IANA registry), most of them don’t have a direct effect when used in HTTP headers. For example, rel=”icon” or rel=”stylesheet” are primarily relevant within HTML.

**Important Considerations:**

- **URI Encoding:** URIs must be percent-encoded.
- **Multiple Links:** Multiple links can be specified, separated by commas.
- **Browser Compatibility:** While preconnect and preload are well-supported, the effectiveness of other link relations in HTTP headers can vary across browsers.
- **Experimental Features:** Some link relation values, like expect, are still experimental and may change.

**In summary,** the Link header is a valuable tool for optimizing resource loading by providing hints to the client about related resources. It’s particularly useful for preconnect and preload, especially when used with 103 Early Hints. While it supports a wide range of link relations, the practical impact of most of them is limited when used in HTTP headers.

# Understanding the HTTP Location Header

The HTTP Location response header is used to redirect a client to a different URL. It’s a crucial part of HTTP redirection and also plays a role in indicating the location of newly created resources.

**How it Works:**

The Location header is only meaningful when included in responses with specific status codes:

- **3xx Redirection Status Codes:** These codes (301, 302, 303, 307, 308) signal that the requested resource has moved or is available at a different location. The Location header provides the URL of this new location.
- **201 Created:** When a new resource is successfully created (often as the result of a POST request), the 201 Created status code is returned. The Location header in this response indicates the URL of the newly created resource.

**Redirection Behavior:**

The HTTP method used for the redirected request depends on the original method and the type of redirection:

- **303 See Other:** Always results in a GET request to the URL specified in the Location header.
- **307 Temporary Redirect and 308 Permanent Redirect:** Use the *same* method as the original request.
- **301 Moved Permanently and 302 Found:** *Should* use the same method, but older user agents might not adhere to this, and may use GET. This is why 307 and 308 were introduced to remove this ambiguity.

**Syntax:**

HTTP

Location: \<url>

**Directive:**

- **\<url>:** The URL to which the client should be redirected. This can be a relative URL (relative to the original request URL) or an absolute URL.

**Examples:**

HTTP

Location: /index.html // Relative URL

Location: [https://www.example.com/new-page](https://www.example.com/new-page) // Absolute URL

**Key Differences between Location and Content-Location:**

It’s important to distinguish between Location and Content-Location.

- **Location:** Indicates the URL to which the client should be *redirected*. It’s associated with the *response* itself.
- **Content-Location:** Indicates the URL of the *resource* that was returned in the response, especially when content negotiation has occurred. It’s associated with the *representation* of the resource.

**Example Scenario (Redirection):**

**Client Request:** The client requests example.com/old-page.

**Server Response:** The server responds with a 301 Moved Permanently status code and a Location header:

HTTP

HTTP/1.1 301 Moved Permanently

Location: [https://www.example.com/new-page](https://www.example.com/new-page)

**Client Redirection:** The client automatically makes a new request to [https://www.example.com/new-page.](https://www.example.com/new-page.)

**Example Scenario (Resource Creation):**

**Client Request:** The client sends a POST request to example.com/resources to create a new resource.

**Server Response:** The server successfully creates the resource and responds with a 201 Created status code and a Location header:

HTTP

HTTP/1.1 201 Created

Location: [https://www.example.com/resources/123](https://www.example.com/resources/123)

**Client Action:** The client can now retrieve the newly created resource by making a GET request to [https://www.example.com/resources/123.](https://www.example.com/resources/123.)

**In summary,** the Location header is essential for HTTP redirection and for indicating the location of newly created resources. It plays a crucial role in web navigation and API design. Understanding the different redirection status codes and how they interact with the Location header is key to building robust web applications.
