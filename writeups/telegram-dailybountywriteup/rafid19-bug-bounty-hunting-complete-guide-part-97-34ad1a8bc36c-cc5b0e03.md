# Bug Bounty Hunting — Complete Guide (Part-97)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-97-34ad1a8bc36c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250215135314/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-97-34ad1a8bc36c
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8786 (id 8786)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-97)

# Understanding the HTTP Forwarded Header

The HTTP Forwarded request header is used to convey information about the original client request when one or more proxy servers (like load balancers or CDNs) sit between the client and the web server. Without this header, crucial details like the client's IP address, host, and protocol might be lost, as the server would only see the proxy's information.

**Why Forwarded is Necessary:**

Proxies mask the original client's information. For example, if a client connects through a proxy, the server's logs will show the proxy's IP address, not the client's. The Forwarded header solves this by carrying the original client's details, allowing the server to understand the true origin of the request. This is essential for debugging, statistics, and generating location-dependent content.

**Syntax:**

The Forwarded header uses a key=value format, with directives separated by semicolons. Multiple proxies can add their information either by adding a new Forwarded header or appending to the existing one using a comma-separated list.

HTTP

Forwarded: by=\<identifier>;for=\<identifier>;host=\<host>;proto=\<http|https>

**Directives:**

- **by (Optional):** The interface where the request entered the proxy. The \<identifier> can be:
- An obfuscated identifier (e.g., "hidden", "secret"). This is often the default for privacy reasons.
- An IP address (v4 or v6, optionally with a port; IPv6 addresses are enclosed in square brackets).
- "unknown" when the preceding entity is unknown.
- **for (Optional):** The client that initiated the request and any subsequent proxies in the chain. The \<identifier> uses the same format as the by directive.
- **host (Optional):** The Host request header as received by the proxy.
- **proto (Optional):** The protocol used for the request (typically "http" or "https").

**Examples:**

HTTP

Forwarded: for="\_mdn" // Obfuscated identifier

Forwarded: For="\[2001:db8:cafe::17\]:4711" // IPv6 address with port (case-insensitive)

Forwarded: for=192.0.2.60;proto=http;by=203.0.113.43 // Multiple directives
