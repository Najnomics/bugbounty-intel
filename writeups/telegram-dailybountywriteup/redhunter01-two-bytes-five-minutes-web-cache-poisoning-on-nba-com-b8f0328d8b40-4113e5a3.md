# Two Bytes, Five Minutes

- **Source URL:** https://medium.com/@redhunter01/two-bytes-five-minutes-web-cache-poisoning-on-nba-com-b8f0328d8b40
- **Fetched from:** https://medium.com/feed/@redhunter01
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15039 (id 15039)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a Next.js prefetch response became a shared cached response — and what CVE-2023–46298 teaches us about CDN configuration

A normal response from NBA.com’s /news route contained approximately **319 KB of HTML**. During the reported testing, adding one request header changed that response to just two bytes:

`{}`
The security issue became clear in the next request. A separate client requested the same test URL **without the special header** and received the same {} response.

Akamai had stored the prefetch response and was serving it in place of the normal page.

Even more interestingly, the observed response carried:

Cache-Control: max-age=0, no-cache, no-store

Yet subsequent requests received cache hits containing the two-byte body.

This finding illustrates how a framework response, an incomplete distinction between request variants, and the effective CDN caching policy can combine to make normal page content unavailable.

***Evidence and testing scope:*** *This write-up is based on the supplied research notes from December 2–3, 2026, UTC. Poisoning tests used unique query-specific cache entries. The bare production URLs were deliberately not poisoned. The measurements describe the reported testing; no remediation outcome was provided.*

### 1. Finding at a glance

Item Details Host www.nba.com Tested routes https://www.nba.com/news and https://www.nba.com/schedule, using unique query strings Delivery stack Akamai in front of a Next.js application, according to the test notes Reported Akamai property nba-prod, version 559 Trigger x-middleware-prefetch: 1 Vulnerability class Web cache poisoning with availability impact Related CVE [CVE-2023-46298](https://hackerone.com/hacktivity/cve_discovery?id=CVE-2023-46298) Poisoned response HTTP 200 with a two-byte {} body Observed persistence Poisoned response through 270 seconds; normal HTML at the 300-second check

Although the registered asset was described as http://www.nba.com, the supplied reproduction used HTTPS. The observations in this write-up concern those HTTPS requests.

### 2. Understanding the cache mismatch

A shared cache stores responses so that later requests can reuse them. Its **cache key** determines which requests are treated as equivalent. HTTP caching uses the request method and target URI as basic inputs, while mechanisms such as the Vary response header identify additional request characteristics that matter when choosing a response. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html?utm_source=chatgpt.com)

The important relationship is between two decisions:

- **The application’s decision:** Which response should this request receive?
- **The cache’s decision:** Which later requests may reuse that response?

For the tested routes, adding x-middleware-prefetch: 1 changed the application’s response:

Request Response observed on a fresh test entry Ordinary page request Full HTML document Request carrying x-middleware-prefetch: 1 {}

The failure occurred when the cache reused the second response for an ordinary request.

Three conditions were demonstrated together:

1. A client-controlled header changed the response.
2. The changed response entered a shared cache.
3. A separate client, omitting that header, received the stored response.

**The third condition is what turns an unusual response into convincing cache-poisoning evidence.**

Separate clientNext.js originAkamai cacheTest clientSeparate clientNext.js originAkamai cacheTest client#chatgpt-mermaid-\_r\_13s\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,”Segoe UI”,Helvetica,”Apple Color Emoji”,Arial,sans-serif,”Segoe UI Emoji”,”Segoe UI Symbol”;font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r\_13s\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r\_13s\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r\_13s\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r\_13s\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r\_13s\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r\_13s\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r\_13s\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r\_13s\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r\_13s\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r\_13s\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r\_13s\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r\_13s\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r\_13s\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,”Segoe UI”,Helvetica,”Apple Color Emoji”,Arial,sans-serif,”Segoe UI Emoji”,”Segoe UI Symbol”;font-size:16px;}#chatgpt-mermaid-\_r\_13s\_ p{margin:0;}#chatgpt-mermaid-\_r\_13s\_ .actor{stroke:rgb(83, 154, 248);fill:rgb(222, 234, 251);stroke-width:1;}#chatgpt-mermaid-\_r\_13s\_ rect.actor.outer-path\[data-look=”neo”\]{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ rect.note\[data-look=”neo”\]{stroke:rgb(107, 198, 127);fill:rgb(243, 243, 243);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ text.actor>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r\_13s\_ .actor-line{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r\_13s\_ .innerArc{stroke-width:1.5;stroke-dasharray:none;}#chatgpt-mermaid-\_r\_13s\_ .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r\_13s\_ .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r\_13s\_ \[id$=”-arrowhead”\] path{fill:rgb(97, 97, 97);stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r\_13s\_ .sequenceNumber{fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r\_13s\_ \[id$=”-sequencenumber”\]{fill:rgb(97, 97, 97);}#chatgpt-mermaid-\_r\_13s\_ \[id$=”-crosshead”\] path{fill:rgb(97, 97, 97);stroke:rgb(97, 97, 97);}#chatgpt-mermaid-\_r\_13s\_ .messageText{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r\_13s\_ .labelBox{stroke:rgba(0, 0, 0, 0.1);fill:rgb(252, 252, 252);filter:none;}#chatgpt-mermaid-\_r\_13s\_ .labelText,#chatgpt-mermaid-\_r\_13s\_ .labelText>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r\_13s\_ .loopText,#chatgpt-mermaid-\_r\_13s\_ .loopText>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r\_13s\_ .sectionTitle,#chatgpt-mermaid-\_r\_13s\_ .sectionTitle>tspan{fill:rgb(13, 13, 13);stroke:none;}#chatgpt-mermaid-\_r\_13s\_ .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:rgba(0, 0, 0, 0.1);fill:rgba(0, 0, 0, 0.1);}#chatgpt-mermaid-\_r\_13s\_ .note{stroke:rgb(107, 198, 127);fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r\_13s\_ .noteText,#chatgpt-mermaid-\_r\_13s\_ .noteText>tspan{fill:rgb(13, 13, 13);stroke:none;font-weight:normal;}#chatgpt-mermaid-\_r\_13s\_ .activation0{fill:rgb(243, 243, 243);stroke:hsl(0, 0%, 85.2941176471%);}#chatgpt-mermaid-\_r\_13s\_ .activation1{fill:rgb(243, 243, 243);stroke:hsl(0, 0%, 85.2941176471%);}#chatgpt-mermaid-\_r\_13s\_ .activation2{fill:rgb(243, 243, 243);stroke:hsl(0, 0%, 85.2941176471%);}#chatgpt-mermaid-\_r\_13s\_ .actorPopupMenu{position:absolute;}#chatgpt-mermaid-\_r\_13s\_ .actorPopupMenuPanel{position:absolute;fill:rgb(222, 234, 251);box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#chatgpt-mermaid-\_r\_13s\_ .actor-man circle,#chatgpt-mermaid-\_r\_13s\_ line{fill:rgb(222, 234, 251);stroke-width:2px;}#chatgpt-mermaid-\_r\_13s\_ g rect.rect{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r\_13s\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node rect,#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].cluster rect,#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node polygon{stroke:url(#chatgpt-mermaid-\_r\_13s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node path{stroke:url(#chatgpt-mermaid-\_r\_13s\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node circle{stroke:url(#chatgpt-mermaid-\_r\_13s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r\_13s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ \[data-look=”neo”\].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r\_13s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r\_13s\_ :root{ — mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,”Segoe UI”,Helvetica,”Apple Color Emoji”,Arial,sans-serif,”Segoe UI Emoji”,”Segoe UI Symbol”;}Prefetch response is storedGET fresh test URL with prefetch headerForward request on cache miss200 with body {}200 with body {}GET same URL without prefetch headerCached 200 with body {}

This diagram illustrates the mechanism supported by the recorded request sequence. Pinpointing where response headers were added or changed would require origin traces or delivery-configuration access.

### 3. The header that changed the response

The triggering header was:

x-middleware-prefetch: 1

The recorded response had these characteristics:

Characteristic Observed value Status 200 Body {} Body size 2 bytes Middleware marker x-middleware-skip: 1 Cache policy visible in the response max-age=0, no-cache, no-store Content type No Content-Type reported

A normalized excerpt of the relevant fields is:

Status: 200

x-middleware-skip: 1

cache-control: max-age=0, no-cache, no-store

`{}`
An empty JSON object is still a response body. It does not contain the HTML needed to deliver the news or schedule page. The precise HTTP-level impact is therefore **replacement of the expected page with {}**.

The cache-control directives deserve particular attention:

Directive Relevant meaning no-store The response must not be stored or reused by a conforming cache. no-cache A stored response requires validation before reuse. max-age=0 The response has no positive freshness lifetime.

These directives have different purposes; no-cache and no-store are not interchangeable. [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html?utm_source=chatgpt.com)

The lesson is to verify cache behavior directly. A visible no-store header is an instruction; subsequent requests reveal whether the delivery path actually enforced it.

### 4. Isolating the experiment

The poisoning tests used unique URLs shaped like:

/news?cbz=\<unique-test-value>

The supplied debug output showed the cbz value in the cache identity. This supported creating a separate entry for the experiment.

That verification matters. A random query parameter only isolates a cache test if the cache actually distinguishes it. If the parameter is ignored, changing its value does not create a separate entry.

A second, unpoisoned query key served as the control:

Entry Purpose Reported behavior Fresh control key Establish the route’s normal response Full HTML page Fresh poisoning key Exercise the prefetch behavior {}, subsequently reused for ordinary requests

Keeping these keys separate also preserved the intended test sequence. Loading the poisoning key normally beforehand could populate it with HTML and change the experiment.

The control established that the route could return the expected page while the poisoned entry remained broken.

### 5. Reproducing the recorded behavior

The following example preserves the supplied test structure using cache-lab.example as an illustrative hostname for an equivalent authorized test environment. The results described below come from the original research notes.

The Python step assumes curl\_cffi is installed.

### Step 1: Prepare separate control and test URLs

BASE='https://cache-lab.example'

TOKEN="$(python3 -c 'import uuid; print(uuid.uuid4().hex)')"

```
K="${BASE}/news?cbz=${TOKEN}"
CONTROL="${BASE}/news?cbz=${TOKEN}-control"
```
UA='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36'

export K

Exporting K makes the exact URL available to the separate Python process used later.

### Step 2: Establish normal behavior on the control key

curl -sS -A "$UA" \

-D control.headers \

-o control.body \

-w '%{http\_code} %{size\_download}\n' \

"$CONTROL"

The recorded /news control returned:

200 319425

Its content type was text/html.

### Step 3: Send the prefetch request to the fresh test key

The original reproduction sent two requests to the same key:

curl -sS -A "$UA" \

-H 'x-middleware-prefetch: 1' \

-D prefetch-1.headers \

-o prefetch-1.body \

-w '%{http\_code} %{size\_download}\n' \

"$K"

curl -sS -A "$UA" \

-H 'x-middleware-prefetch: 1' \

-D prefetch-2.headers \

-o prefetch-2.body \

-w '%{http\_code} %{size\_download}\n' \

"$K"

Both recorded results were:

200 2

At this stage, the trigger had produced the unusual response. The next request determined whether ordinary clients would inherit it.

### Step 4: Request the same URL from a separate client

import osfrom curl\_cffi import requestssession = requests.Session(impersonate="chrome124")response = session.get(os.environ\["K"\])print(    response.status\_code,    len(response.content),    response.content,)

The recorded output was:

`200 2 b'{}'`
This session did not inherit the poisoning client’s cookies. It did not send x-middleware-prefetch or a debug Pragma.

It used a Chrome-like HTTP fingerprint. That provides evidence from a separate browser-like HTTP client, while the precise visual appearance in an actual browser was not independently documented in the supplied material.

### Step 5: Verify the second route

The same sequence was recorded for /schedule, using a fresh query-specific key.

Subsequent ordinary requests also received {}.

### 6. The evidence supporting the finding

A useful cache-poisoning report needs to establish the trigger, storage, reuse, and duration. The supplied observations covered each part:

Test Reported result What it establishes Normal /news control 200, 319,425 bytes, text/html The expected response was a full page. Requests carrying the trigger 200, two-byte {} The header changed the response. Separate Chrome-impersonating client {} in 3/3 checks The effect crossed client sessions. Headerless curl after poisoning /news {} in 6/6 checks, with TCP\_HIT or TCP\_MEM\_HIT Ordinary requests received the stored result. Requests with browser navigation headers {} in 7/7 checks, without debug Pragma Debug headers were unnecessary for the observed effect. /schedule checks {} in 4/4 checks Both tested routes exhibited the behavior. Persistence measurement {} at 30, 90, 150, 210, and 270 seconds; HTML at 300 seconds Approximately five-minute persistence. TTL metadata x-full-ttl: 300 The reported TTL matched the observed duration. Read-only bare-page requests TCP\_MEM\_HIT or TCP\_REFRESH\_MISS The bare pages also participated in caching.

The Chrome-impersonating checks reportedly reached these edge machines:

a184-150-70-5

a184-150-70-29

a184-150-70-20

The two-request reproduction and the persistence measurement were separate experiments. The persistence notes describe a single poisoning request followed by ordinary observations.

Together, the independent clients, healthy control, cache-hit indicators, and timed recovery provide a stronger explanation than response size alone.

### 7. What the cache key revealed

The reported debug key was:

x-cache-key: S/L/8017/1088585/5m/www.nba.com/news?akamai-transform=9 cid=cbz=\<value>///PMUSER\_REGION\_MAP=international-canada

It showed several useful components:

Component Relevance www.nba.com/news Identified the host and route. cbz=\<value> Supported query-specific test isolation. 5m Was consistent with the reported TTL and persistence. PMUSER\_REGION\_MAP=international-canada Indicated a region-related distinction in the key.

The printed key does not establish that no request header can ever influence caching.

The stronger, behavior-based conclusion is:

***For the tested requests, the prefetch header did not effectively separate the stored response from ordinary page requests.***

Similarly, the region marker does not prove that every visitor throughout Canada shared one poisoned object. The demonstrated audience consists of clients whose requests resolved to the affected cached representation.

Observations across several edge machines support an effect beyond one client, but do not establish the full geographic reach of the cache entry.

### 8. How this relates to CVE-2023–46298

**CVE-2023–46298** describes empty Next.js prefetch responses being cached by a CDN because the responses lacked appropriate cache-control protection. The public advisory identifies 13.4.20-canary.13 as the patched version. [GitHub](https://github.com/advisories/GHSA-c59h-r6p8-q9wc?utm_source=chatgpt.com)

The upstream fix is visible in Next.js commit 20d05958ff853e9c9e42139ffec294336881c648. It adds this value before sending the empty response:

Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate

The change addresses the cacheability of the empty prefetch response. [GitHub](https://github.com/vercel/next.js/commit/20d05958ff853e9c9e42139ffec294336881c648?utm_source=chatgpt.com)

The NBA test notes contain an important distinction: **the observed response already carried no-store, yet subsequent requests received cached copies of {}.**

That supports examining the same prefetch-response behavior together with the deployment’s effective caching policy.

It does not identify the installed Next.js version or establish that the exact upstream patch was present. Response headers can also be modified along the delivery path.

The practical implication is:

*A framework upgrade alone should not be assumed sufficient when the delivery layer continues storing responses designated no-store. The cache policy and the complete request sequence must also be verified.*

The CVE explains the relevant framework behavior. The observed CDN behavior explains why the deployment still requires investigation.

### 9. Root cause: separating observations from configuration assumptions

The confirmed behavioral failure was that a prefetch response entered a shared cache and was reused for ordinary page requests.

The debug notes also included:

AKA\_PM\_CACHEABLE\_OBJECT=true

HCC\_HONOR\_PRIVATE=off

HCC\_HONOR\_MUST\_REVALIDATE=off

These are useful investigation leads. However, Akamai documents separate controls for honoring no-store, private, no-cache, and revalidation directives. Disabling a private or must-revalidate control does not, by itself, explain how no-store was treated. [techdocs.akamai.com](https://techdocs.akamai.com/property-mgr/reference/ga-caching?utm_source=chatgpt.com)

Neither private nor must-revalidate appears in the shorter cache-control value quoted in the supplied evidence.

A technically precise root-cause statement is therefore:

*The effective caching behavior allowed a header-dependent prefetch response to be stored and reused as an ordinary page response. The observed response included no-store, but the exact rule or transformation responsible for permitting storage requires review of the active delivery configuration and origin response path.*

This gives the owner a concrete investigation target while keeping the attribution tied to what was actually observed.

### 10. Impact and demonstrated limits

### Confirmed impact

The tests demonstrated loss of the expected page content on isolated shared-cache entries for /news and /schedule.

Ordinary requests received a two-byte object instead of the normal HTML document. The recorded sequence required no authentication and no victim action beyond requesting the affected URL.

The demonstrated impact was availability. The supplied evidence did not show sensitive-data disclosure, account compromise, or script execution.

### Duration

The poisoned response was still present at 270 seconds. Normal HTML returned at the 300-second check.

Together with x-full-ttl: 300, this supports an approximately five-minute poisoning window in that experiment.

It does not establish that one request every five minutes would guarantee uninterrupted disruption. A request can hit an existing entry without extending its lifetime, and normal traffic can populate an expired entry with HTML.

Repeated successful poisoning could cause recurring or prolonged disruption. A guaranteed maintenance rate was not measured.

### Bare production URLs

The bare /news and /schedule URLs were deliberately not poisoned.

Their observed caching behavior supports concern that the same issue could affect ordinary page requests. However, requests with and without query strings may encounter different effective rules.

The fresh-key tests also demonstrate cache population, rather than immediate replacement of an already-fresh HTML object. Impact on a bare URL would depend on the triggering request reaching an opportunity to populate or refresh the relevant cache entry.

A defensible impact statement is:

*An unauthenticated client could poison isolated shared-cache entries for the tested news and schedule routes, causing subsequent ordinary clients using those entries to receive a two-byte response instead of the page for approximately five minutes. Similar caching behavior on the bare routes suggests potential production-page exposure, subject to their effective rules and a cache-fill opportunity; that impact was not directly exercised.*

### 11. Remediation

### Enforce cache eligibility

Review the effective Akamai configuration for both routes and ensure that responses carrying no-store cannot enter a reusable shared cache.

Akamai provides settings for honoring origin cache instructions. Review overlapping rules and relevant Edge-Control behavior when determining which policy actually applies. [techdocs.akamai.com](https://techdocs.akamai.com/property-mgr/docs/caching-2?utm_source=chatgpt.com)

A narrowly scoped cache bypass for the triggering request, or exclusion of responses carrying the observed x-middleware-skip: 1 marker, is a candidate containment measure to validate against the application.

The objective is to prevent the special prefetch response from entering the ordinary HTML cache.

### Preserve legitimate framework behavior

Avoid indiscriminately stripping every header associated with Next.js.

Official Next.js guidance identifies RSC and router-prefetch headers as part of legitimate client behavior. It also describes response separation through Vary and the \_rsc query parameter for relevant App Router flows. Removing required inputs can break navigation or cause response mismatches. [nextjs.org](https://nextjs.org/docs/app/guides/cdn-caching?utm_source=chatgpt.com)

For the deployed version and routes, determine which inputs should be accepted, rejected, normalized, or handled through a cache bypass.

For legitimately cacheable variants, configure the appropriate distinctions. Adding header values to a cache key does not replace enforcement of no-store.

### Purge after correcting the policy

Once the corrected policy is active, remove potentially poisoned objects for the affected routes and relevant variants.

Purging alone removes the current cached result without correcting the behavior that created it.

### Retest the complete sequence

Check Expected result Ordinary control request Full HTML page Request carrying the prefetch header Behavior matches the mitigation; a non-cacheable special response is not stored Independent ordinary request to the same key Full HTML rather than the prefetch body Repeated ordinary requests Consistent delivery of the correct page Requests after the former TTL window Correct behavior remains Legitimate navigation and prefetching Continue working after header-handling changes

The acceptance criterion is correct behavior for both the initiating request and later ordinary clients.

### 12. Related observations

The original notes described two additional behaviors:

Observation Supported conclusion RSC: 1 produced a cached 307 redirect, and following it reached the normal page No separate harmful impact was demonstrated by that test. Dynamic HTML was cached at a path shaped like /news/\<value>.css The behavior warrants reviewing cache-deception exposure, especially for analogous personalized routes.

The extension-shaped path did not demonstrate sensitive-data disclosure in the supplied tests. It also did not establish which configuration rule caused that caching behavior.

These observations can guide follow-up investigation while keeping the main finding focused on the demonstrated replacement of HTML with {}.

### 13. What other researchers can learn

### Prove reuse from another client

The decisive step is showing that a request without the trigger receives the trigger-dependent response. Preserve that request and response clearly in the evidence.

### Keep a healthy control

A separate control establishes expected behavior and helps distinguish selective poisoning from a general application failure.

### Verify isolation

A cache-busting parameter is useful only when it actually separates cache entries. Check the effective cache identity and the resulting behavior.

### Measure persistence

Record when the poisoned response remains available and when normal behavior returns. Compare those observations with TTL metadata.

### Treat diagnostic headers as clues

Debug output can identify useful leads. Subsequent cache hits establish reuse, while configuration access is needed to identify the exact responsible rule.

### Connect the CVE to the deployed behavior

A relevant CVE helps explain the mechanism. The deployment-specific evidence still needs to show how that mechanism becomes a security issue in the tested environment.

### Keep impact claims proportional to the evidence

An isolated-key demonstration, a bare-page inference, and a region-wide outage are different claims. Making those boundaries explicit strengthens the report.

The central lesson is that **the application and the shared cache must agree on whether a response can be stored and which requests may receive it**. In this case, the reported failure of those decisions turned a two-byte prefetch response into a persistent substitute for normal page content.
