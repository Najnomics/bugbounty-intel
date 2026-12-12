# Bug Bounty Hunting — Complete Guide (Part-149)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-149-88eab9754106?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142722/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-149-88eab9754106
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11725 (id 11725)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-149)

The **Prioritypreference for the urgency** and incremental handling of a requested resource, relative to other resources on the same connection.

## 🚀 Key Concepts

The `Priority` header is part of the "Extensible Prioritization Scheme for HTTP" and is intended as a **hint** to the server and any intermediate caching servers, which are ultimately free to adjust the priority based on their own logic (e.g., network congestion or resource importance).

It can be used in both:

1. **Request Header (Client to Server):** To state how important the client thinks the response is.
2. **Response Header (Server to Client/Intermediate Caches):** To hint that the server has chosen to modify the priority for caching servers that are forwarding the response.

## 🛠️ Syntax and Directives

The header uses two main directives: **Urgency (u)** and **Incremental (i)**.

## 1. Urgency (`u=<priority>`)

This specifies the resource’s priority level as an integer.

**Urgency ValueDescription0Highest Urgency** (Most critical resources).**1–6**Varying degrees of priority.**7Lowest Urgency** (Background tasks, non-critical resources).**Default (if absent)3** (Normal priority for documents that own other resources).

Example: *Priority: u=2 (High priority, slightly higher than default).*


## 2. Incremental (`i`)

This boolean directive indicates whether the client can start processing the resource **incrementally** (chunk by chunk) as the response arrives, rather than waiting for the entire resource to load.

- **When present (****i**
**)**: The client can process the resource incrementally. Servers may choose to serve multiple incremental requests concurrently to reduce initial delay.
- **When absent**: The client cannot process the resource incrementally. Servers should send responses one by one in the order requested.

Example: *Priority: u=4, i (Low urgency, but can be processed incrementally).*


## 📝 Example Flow

1. **Client Request for CSS:** The browser requests a CSS file it considers high priority.
2. HTTP

- `GET /style.css HTTP/1.1 Host: example.net Priority: u=2`

1. **Server Response:** The server agrees with the priority and sends the response. It **omits** the `Priority` header in the response, indicating it chose **not to modify** the client's requested priority.
2. HTTP

- `HTTP/1.1 200 OK content-type: text/css`
