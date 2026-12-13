# Bug Bounty Hunting — Complete Guide (Part-104)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-104-b2c76940b84b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250221191146/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-104-b2c76940b84b
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8851 (id 8851)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-104)

# Understanding the HTTP No-Vary-Search Header

The HTTP No-Vary-Search response header is an experimental feature that provides fine-grained control over how query parameters in a URL affect HTTP cache matching. It allows web developers to specify rules for which query parameters should be considered when determining if a cached response can be reused, even if the URL itself has different parameters.

**How it Works:**

When a resource is requested with query parameters, the browser typically treats each unique combination of parameters as a separate cache entry. No-Vary-Search allows you to override this default behavior. You can specify that certain parameters, or even the order of parameters, should be ignored when checking the cache. This can significantly improve caching efficiency, especially for resources where query parameters are used for client-side logic, analytics tracking, or other purposes that don’t affect the actual content of the response.

**Syntax:**

HTTP

No-Vary-Search: key-order

No-Vary-Search: params

No-Vary-Search: params=(“param1” “param2”)

No-Vary-Search: params, except=(“param1” “param2”)

No-Vary-Search: key-order, params, except=(“param1”)

**Directives:**

- **key-order (Optional):** Indicates that the *order* of query parameters in the URL should be ignored for cache matching. If present, URLs with the same parameters in different orders will be considered equivalent for caching. Other parameters, if present, will still cause separate cache entries.
- **params (Optional):** Can be a boolean or a list of strings:
- **Boolean (params):** If used as a boolean, it means *all* query parameters should be ignored for cache matching. URLs with different parameters will be treated as the same for caching purposes.
- **List of Strings (params=(“param1” “param2”)):** Specifies a list of query parameters that should be ignored for cache matching. Only the listed parameters are ignored; other parameters will still cause separate cache entries.
- **except (Optional):** Used in conjunction with params. Specifies a list of query parameters that should *not* be ignored for cache matching. This allows you to ignore most parameters but keep a few that *do* affect the content. Requires params to be present.

**Examples:**

**Ignoring Parameter Order:**

HTTP

No-Vary-Search: key-order

[https://example.com?a=1&b=2](https://example.com/?a=1&b=2) and [https://example.com?b=2&a=1](https://example.com/?b=2&a=1) will be considered the same for caching.

**Ignoring Specific Parameters:**

HTTP

No-Vary-Search: params=(“utm\_source” “utm\_medium”)

URLs with different utm\_source or utm\_medium parameters (used for analytics tracking) will match the same cache entry.

**Ignoring All Parameters:**

HTTP

No-Vary-Search: params

All query parameters will be ignored for cache matching.

**Ignoring All Parameters Except One:**

HTTP

No-Vary-Search: params, except=(“id”)

All parameters *except* id will be ignored. URLs with different id values will be cached separately.

**Relationship with Speculation Rules API:**

The No-Vary-Search header works well with the Speculation Rules API. It enables browsers to reuse prefetched or prerendered pages even if the URL has different query parameters, as long as those parameters are listed in the No-Vary-Search header. The expects\_no\_vary\_search field in the Speculation Rules API further helps the browser decide whether to wait for a prefetched/prerendered page or initiate a new fetch.

**Important Considerations:**

- **Experimental:** No-Vary-Search is experimental and browser support is still evolving. Don’t rely on it in production without thorough testing.
- **Careful Use with Prerendering:** When using No-Vary-Search with prerendering, be aware that the page might initially be prerendered with different parameters. Ensure that any code that depends on query parameters runs only after prerender activation.
- **Structured Field:** The array of parameters in params and except should be space-separated quoted strings.

**In summary,** the No-Vary-Search header offers a powerful way to control how query parameters influence HTTP caching. It can significantly improve caching performance by allowing the reuse of cached responses even when URLs have varying query parameters for tracking, client-side logic, or other purposes that don’t change the underlying resource content. However, it’s essential to use it carefully, considering its experimental status and potential implications for prerendering.

# Understanding the HTTP Observe-Browsing-Topics Header

The HTTP Observe-Browsing-Topics response header is an *experimental* and *non-standard* feature related to the (also experimental) Topics API. It’s used to signal that the topics of interest inferred from the URL of the *embedding* site (where an ad tech \<iframe> is embedded) should be considered as observed by the user. These observed topics are then used by the browser to calculate the user’s top interest topics for future epochs.

**How it Works (in the context of the Topics API):**

The Topics API aims to provide a privacy-preserving way for websites to access information about a user’s interests. Instead of relying on third-party cookies, the browser infers these topics based on the user’s browsing history. The Observe-Browsing-Topics header plays a role in this process.

When a website (the embedding site) includes an ad tech \<iframe>, the ad tech provider can use the Observe-Browsing-Topics header in its responses. This header tells the browser that the topics inferred from the *embedding site’s* URL should be considered as topics the user has shown interest in. The browser then uses this information, along with other browsing data, to build a profile of the user’s interests.

**Syntax:**

HTTP

Observe-Browsing-Topics: ?1

**Directive:**

- **?1:** This is the only allowed value. It’s a signal to the browser that the topics from the embedding site should be observed.

**Example:**

Imagine a user visits example.com (the embedding site), which has an \<iframe> from adtech.provider.com. When adtech.provider.com serves content to the \<iframe>, its response might include:

HTTP

Observe-Browsing-Topics: ?1

This tells the browser to include the topics derived from example.com in the user’s interest profile.

**Key Considerations:**

- **Experimental and Non-Standard:** This feature is highly experimental and non-standard. It’s not on a standards track and is subject to change or removal. *Do not use it in production*.
- **Limited Browser Support:** Browser support is very limited.
- **Opposition from Browser Vendors:** This feature has faced opposition from some browser vendors, making its future uncertain.
- **Topics API Dependency:** Observe-Browsing-Topics is tightly coupled with the Topics API. It’s only relevant in that context.
- **Privacy Implications:** Like any mechanism that tracks user interests, there are privacy considerations.

**In summary,** the Observe-Browsing-Topics header is a small part of the proposed Topics API. It’s used to signal that the embedding site’s topics should be observed. However, due to its experimental nature, limited support, and vendor opposition, it’s not recommended for production use. The future of the Topics API and related headers like this one is still uncertain.
