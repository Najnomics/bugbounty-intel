# Bug Bounty Hunting — Complete Guide (Part-103)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-103-695beef8d81c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501232416/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-103-695beef8d81c
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8846 (id 8846)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-103)

# Understanding the HTTP Max-Forwards Header

The HTTP Max-Forwards request header is used specifically with the TRACE method. It limits the number of intermediary nodes (typically proxies) that a TRACE request can traverse. This helps prevent infinite loops and allows clients to trace the path of their requests for debugging and diagnostic purposes.

**How it Works:**

The Max-Forwards header contains an integer value. Each time a TRACE request passes through a node (proxy), that node decrements the Max-Forwards value. The request is forwarded to the next node only if the Max-Forwards value is still greater than zero. When the value reaches zero, or the destination server is reached, the request is no longer forwarded. The response, containing the path the request took (often indicated in the Via header), is sent back to the client.

**Purpose:**

The Max-Forwards header is crucial for preventing TRACE requests from getting stuck in loops if there are misconfigurations in the network of proxies. It also helps clients understand the route their requests are taking, which can be useful for troubleshooting network issues.

**Syntax:**

HTTP

Max-Forwards: \<integer>

**Directive:**

- **\<integer>:** A non-negative integer representing the maximum number of hops the TRACE request can take.

**Example:**

HTTP

Max-Forwards: 0 // Do not forward at all, return the request

Max-Forwards: 10 // Allow up to 10 hops

**Key Points:**

- **TRACE Method Only:** Max-Forwards is only relevant for TRACE requests. It has no effect on other HTTP methods.
- **Loop Prevention:** Its primary purpose is to prevent infinite loops in proxy chains.
- **Path Tracing:** It helps clients trace the path of their requests for debugging.
- **No Maximum:** If the Max-Forwards header is not present in a TRACE request, the default behavior is to assume no limit on the number of forwards.
- **Not Implemented in Browsers:** Browsers do not implement the Max-Forwards header and don’t typically send TRACE requests directly. TRACE is generally used by network diagnostic tools.

**How it Works in Practice:**

1. **Client Sends TRACE:** A client sends a TRACE request with a Max-Forwards header (e.g., Max-Forwards: 3).
2. **Proxy Receives Request:** A proxy receives the TRACE request. It decrements the Max-Forwards value.
3. **Forwarding:** If Max-Forwards is still greater than 0, the proxy forwards the TRACE request to the next node.
4. **Destination or Zero:** This process continues until the request reaches its destination server or the Max-Forwards value becomes 0.
5. **Response:** The last node that received the TRACE request constructs a response (typically a 200 OK) containing the request path information (often in the Via header) and sends it back to the client.

**In summary,** the Max-Forwards header is a crucial component of the TRACE method. It prevents looping and provides valuable diagnostic information to clients about the path their requests take through the network. While not directly used by browsers, it’s an important tool for network administrators and developers.

# Understanding the HTTP NEL (Network Error Logging) Header

The HTTP NEL (Network Error Logging) response header is an experimental feature that allows websites to configure the collection and reporting of network errors encountered by users. It provides a way for site owners to gain insights into network connectivity issues affecting their users.

**How it Works:**

The NEL header instructs the browser to monitor network requests made by the user while visiting the site. If any network errors occur (e.g., DNS resolution failures, connection timeouts), the browser logs these errors. These logs can then be sent to a reporting endpoint specified by the website.

**Syntax:**

The NEL header’s value is a JSON object with the following properties:

HTTP

NEL: { “report\_to”: “name\_of\_reporting\_group”, “max\_age”: 12345, “include\_subdomains”: false, “success\_fraction”: 0.0, “failure\_fraction”: 1.0 }

**Properties:**

- **report\_to:** The name of the reporting group to which the network error reports should be sent. This name must match a name defined in a Reporting-Endpoints header.
- **max\_age:** The duration (in seconds) for which the NEL policy should be active. After this time, the browser will stop logging and reporting network errors for the site.
- **include\_subdomains (Optional):** A boolean value indicating whether the NEL policy should apply to subdomains of the current site. Defaults to false.
- **success\_fraction (Optional):** A number between 0.0 and 1.0 representing the fraction of successful network requests for which reports should be generated. This is used for sampling successful requests and is useful for measuring performance. Defaults to 0.0.
- **failure\_fraction (Optional):** A number between 0.0 and 1.0 indicating the fraction of failed network requests for which reports should be generated. Defaults to 1.0, meaning all failed requests will be reported.

**Example:**

HTTP

NEL: { “report\_to”: “my-reports”, “max\_age”: 3600, “include\_subdomains”: true, “failure\_fraction”: 0.5 }

This example configures the browser to:

- Report network errors to the reporting group named “my-reports”.
- Keep the NEL policy active for 1 hour (3600 seconds).
- Include subdomains in the NEL policy.
- Report 50% of failed network requests.

**Reporting Endpoint:**

The Reporting-Endpoints header is used to define the actual endpoint where the network error reports should be sent.

HTTP

Reporting-Endpoints: my-reports=”https://example.com/reports"

**Key Considerations:**

- **Experimental:** NEL is an experimental technology, and its behavior might change in the future. It should not be relied upon in production environments without careful consideration.
- **Browser Compatibility:** Browser support for NEL is limited. Check the compatibility table before using it.
- **Privacy:** Network error reports may contain sensitive information. Care should be taken to protect user privacy when collecting and processing these reports.

**In summary,** the NEL header provides a mechanism for websites to collect and analyze network errors experienced by their users. While still experimental, it offers valuable insights into network connectivity issues and can help improve website reliability. However, it’s crucial to be aware of its experimental nature, limited browser support, and potential privacy implications.
