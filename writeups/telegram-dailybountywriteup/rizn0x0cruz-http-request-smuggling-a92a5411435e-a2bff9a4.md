# http request smuggling a92a5411435e

- **Source URL:** https://medium.com/@rizn0x0cruz/http-request-smuggling-a92a5411435e?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@rizn0x0cruz
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 8607)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
The idea is to cause a de-sync at the back-end of the server that downgrades HTTP/2 requests to HTTP/1.1 on the way, either via proxy servers or load-balancers. This can be cause due to many differences on how both version 2 and version 1.1 of HTTP operates.

### — De Sync via Content-Length

- Every decent browser always adds content-length header in HTTP/x requests in case a downgrade occurs at the back-end. But doesn’t performs check using content-length header, so request smuggling becomes a vulnerability that threatens chaining.
- Based on the proxies used (mainly because of the :authority pseudo-header), the Host header is added first. Based on other implementations it might be added after all the headers are added.

- This can be exploited due to HTTP/2 not performing checks via content-length header, which if downgraded to HTTP/1.1 will make the content-length header be used to map the size of the content body and treat whatever comes after it as a new request.
- In this case, HELLO is treated as a POST request without a body. Now if another user posts a request, it will get concatenated .

### — De Sync via Transfer-Encoding

- transfer-encoding is another header that is not needed by HTTP/2 but can be added in case a downgrade occurs.
- The value chunked of this header is one value that can trigger a request smuggle.
- Since the value chunked implies that the incoming request will be in chunks, we are able to leverage the concept where the length of the incoming chunk is stated right at the top.
- To be more specific, adding a value 0 as length marks the end of chunks, whatever that comes after it will be treated as a new request.
- The same way we exploited HRS.CL(HTTP Request Smuggling — Content Length) , we can add a request that gets concatenated with whatever comes next.

### — De Sync via CRLF (Carriage Return Line Feed)

- Here Carriage Return (\r) and Line Feed (\n) are used by HTTP/1.1 as a delimiter between headers which can be used to forcibly trigger HRS.CL or HRS.TE
- This is because \r\n this particular sequence doesn’t mean anything to HTTP/2 since binary information doesn’t gets translated in version 2 but this same sequence if found in a downgraded HTTP/1.1 request means that anything that comes after it should be treated as a header of the same request.
- Here , if we use a custom header Foo: and value bar\r\nContent-Length: 0\r\n\r\nGET /other HTTP/1.1\r\nX: x , it will pass by the browser without raising any exception and after getting translated will trigger HRS.CL

### Custodio’s Bug Bounty $6500 — \[Extremely Critical\]

Custodio found a HTTP Request Smuggle bug chained with session hijacking worth $6500 (dayummmmmn)

- The attack itself was done using Transfer-Encoding: chunked and then placing a 0 in the body, representing the end of chunks and therefore making anything that comes after that 0 as a new request.
- The body of the request holding the poison or basically a GET request to a domain held by the simulated attacker and a custom header X:X to null the request header of the request next in line.
- After another request is made to the site, it gets concatenated where GET /path/to/something HTTP/1.1 gets nullified by the X:X header as a custom header, merging rest of the headers with poison.
- Therefore, the attacker gains hold of the session cookie and now is able to use it to enter the session meant for the victim.

**References:**
