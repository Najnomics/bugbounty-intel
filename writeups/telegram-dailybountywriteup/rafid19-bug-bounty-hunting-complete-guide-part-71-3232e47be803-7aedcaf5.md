# Bug Bounty Hunting — Complete Guide (Part-71)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-71-3232e47be803?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817044650/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-71-3232e47be803
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6969 (id 6969)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-71)

# Requesting Only What You Need: HTTP Range Requests

HTTP Range requests allow clients to request specific portions of a file instead of downloading the entire thing. This is particularly useful for large files or when only part of the content is needed.

For example, video players can use range requests to fetch only the currently playing segment of a video, while download managers can resume interrupted downloads by requesting the remaining data.

Essentially, range requests optimize data transfer and improve user experience by reducing download times and data usage.

# Checking for Range Request Support: Friend or Foe?

Ever wonder why download managers sometimes grey out the “pause” button on certain websites? It all boils down to a feature called HTTP Range Requests.

This feature allows you to download only specific parts of a file, instead of the entire thing. It’s great for things like streaming videos or resuming interrupted downloads.

Luckily, there’s a way to check if a website supports range requests before you start downloading. Look for the Accept-Ranges header in the HTTP response.

- **Accept-Ranges: bytes**: Good news! The website supports range requests, meaning you can pause and resume downloads, or stream videos efficiently.
- **No Accept-Ranges header**: The website might not support range requests. Download managers may disable the pause function in this case.
- **Accept-Ranges: none**: This explicitly tells you the website doesn’t support range requests at all.

**Tip:** Use a tool like cURL to issue a HEAD request and see the response headers.

By understanding this simple concept, you can anticipate download behavior and potentially troubleshoot download issues.

# Dive Deeper into HTTP Range Requests: Downloading Only What You Need

We previously discussed how HTTP Range Requests allow you to download specific portions of a file, rather than the entire thing. Now, let’s explore how to actually use this feature.

**Checking for Support:**

Before attempting a range request, it’s important to verify if the server supports it. Look for the Accept-Ranges header in the HTTP response:

- **Accept-Ranges: bytes**: Good news! You can download specific parts and potentially pause/resume downloads.
- **No Accept-Ranges header**: Range requests might not be supported.
- **Accept-Ranges: none**: This explicitly states the server doesn’t support range requests at all.

**Making Single-Part Requests:**

To download a specific portion of a file, use the Range header in your request. For example, to download the first 1024 bytes of an image:

curl [http://i.imgur.com/z4d4kWk.jpg](http://i.imgur.com/z4d4kWk.jpg) -i -H “Range: bytes=0–1023”

The server will respond with a 206 Partial Content status and the requested data size in the Content-Length header.

**Downloading Multiple Parts:**

You can also request multiple sections of a file simultaneously by including multiple ranges separated by commas in the Range header:

curl [http://www.example.com](http://www.example.com) -i -H “Range: bytes=0–50, 100–150”

The server will respond with a multipart response, where each part contains its own requested data and relevant headers.

**Conditional Range Requests (Resuming Downloads):**

When resuming a download, you want to ensure the downloaded section hasn’t changed since you last stopped. Use the If-Range header along with a validator like Last-Modified or ETag to achieve this. The server will:

- Send the requested part with a 206 Partial Content status if the condition is met.
- Send the entire file with a 200 OK status if the condition isn’t met (indicating a potential modification).

**Understanding these concepts allows you to optimize downloads, improve resource utilization, and potentially troubleshoot download issues.**

**Understanding Partial Request Responses and Chunked Transfer-Encoding**

# Key points to reiterate:

- **Range Requests: Allow clients to request specific portions of a resource, improving efficiency and enabling features like resuming downloads.**
- **Status Codes: 206 Partial Content, 416 Requested Range Not Satisfiable, and 200 OK indicate different outcomes for range requests.**
- **Content-Range Header: Provides information about the requested range and the total resource size.**
- **Multipart Responses: Used for multiple range requests, with each part defined by a boundary.**
- **Conditional Range Requests: Use If-Range header with Last-Modified or ETag to ensure data freshness.**
- **Chunked Transfer-Encoding: Independent of range requests, used for unknown-length responses, sending data in chunks.**

**Comparison of Range Requests and Chunked Transfer-Encoding:**

- **Range Requests: Specific byte ranges requested by the client.**
- **Chunked Transfer-Encoding: Server sends data in chunks without knowing the total size beforehand.**

**Both can be used together to optimize data transfer in various scenarios.**
