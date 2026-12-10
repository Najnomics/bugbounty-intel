# How a Shopping Filter Led to a $4,000 Bug Bounty

- **Source URL:** https://medium.com/@salahezzat120/how-a-shopping-filter-led-to-a-4-000-bug-bounty-9b29a2a3c7e0?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@salahezzat120
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15009 (id 15009)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How a price slider on a storefront became unauthenticated remote code execution — and what I check after the patch ships.*

There is a file on almost every storefront that nobody requests.

It is not in the sitemap. It is not linked from the homepage. No scanner in the default toolset looks for it. But it answers the only question that matters at the start of an n-day hunt:

**Exactly which version of this plugin is running?**

On a PrestaShop site, that file is /modules/\<plugin>/config.xml. It is shipped with every module, it is served over HTTP, and it returns the installed version in plain XML. No authentication. No rate limit. No trace.

I pulled it for every module directory I had found. One came back three minor versions behind, sitting squarely inside the affected range of a published deserialization advisory.

That was the lead.

It took another two weeks, a source review, a cache-poisoning trick, and one very stubborn detail about NUL bytes to turn it into remote code execution. This is the full story.

#### 1. Version match is a lead, not a finding

The fastest way to get a report closed is to send this:

*“Your site runs version X, which is vulnerable to CVE-YYYY-XXXXX.”*

Every triager on every program has closed that report a hundred times. Running a vulnerable version means the vulnerable code **exists** on disk. It does not mean the vulnerable code is **reachable**.

Most of the time it is not. The module is installed but disabled. The controller is not routed. The feature needs a setting that is off. The affected file is dead code.

So before I wrote anything down, I had three questions:

1. Is the vulnerable version confirmed **by the host itself**?
2. Is the vulnerable code path reachable on **this** installation?
3. Is there a usable gadget chain in the code that is **actually loaded**?

If any answer is no, there is no finding yet.

#### 2. Confirm the version from the host, not from a scanner

The manifest is authoritative because it is the file the application itself reads:

GET /modules/ps\_facetedsearch/config.xml HTTP/2

Host: \<redacted>


\<name>ps\_facetedsearch\</name>

\<version>\<!\[CDATA\[3.8.0\]\]>\</version>

Affected range: **3.0.0 through 4.0.3**. Fixed in **4.0.4**.

Installed: **3.8.0**.

That is the first box ticked. Now the hard part.

#### 3. Find the feature that reaches the sink

The module is **faceted search** — the layered navigation that lets a shopper filter a category by price, weight, brand, and so on.

The target had a clearance category with a live price slider:

data-slider-id="80951"

data-slider-label="Prix"

data-slider-min="15"

data-slider-max="220"

data-slider-unit="€"

The front-end JavaScript builds a URL from that slider. It looks like this:

/category-name?q=Prix-€-20-30

A normal shopper never types that URL. They drag the slider, and the script writes it. Which is exactly why it is worth testing: it is a parameter that reaches the server, but it is not in any wordlist.

A benign request proves it is processed server-side:

GET /10-enceintes                      -> 200, 18 product cards

GET /10-enceintes?q=Prix-€-20-30 -> 200, 6 product cards

data-slider-values=\["20","30"\]

The product count changed. The server applied the filter. The slider value is now inside the server’s filter state.

Second box ticked — without sending a single payload.

#### 4. Read the source: where the value goes

The module is open source, so I read the exact code the server was executing.

The filter state is serialized, hashed, and cached:

// src/Product/SearchProvider.php

$filterHash = md5(sprintf('%d-%d-%d-%d-%d-%s',

$idShop, $idCurrency, $idLang, $idCategory, $idCountry,

serialize($facetedSearchFilters) // \<-- our slider value is in here

));


$filterBlock = $filterBlockSearch->getFromCache($filterHash);

if (empty($filterBlock)) {

$filterBlock = $filterBlockSearch->getFilterBlock(..., $facetedSearchFilters);

$filterBlockSearch->insertIntoCache($filterHash, $filterBlock);

}

And the cache read:

// src/Filters/Block.php  — getFromCache()

$row = $this->database->getRow(

'SELECT data FROM ' . \_DB\_PREFIX\_ . 'layered\_filter\_block

WHERE hash="' . pSQL($filterHash) . '"'

);


if (!empty($row)) {

return unserialize(current($row)); // raw native unserialize()

}

There it is.

A value that came from the URL is serialized into a database row, read back on a later request, and passed to **native unserialize()** with no permitted-class list.

That is PHP Object Injection.

The mistake people make at this point is assuming object injection equals RCE. It does not. Object injection equals **whatever the loaded classes let you do**. Without a gadget chain, it is a crash at best.

#### 5. Look for a gadget in vendor/

The application ships a logging library in vendor/ — the same one half the PHP ecosystem ships.

It contains a documented chain:

FingersCrossedHandler -> BufferHandler -> StreamHandler

StreamHandler takes a URL and writes to it. Give it this:

php://filter/write=convert.base64-decode/resource=modules/ps\_facetedsearch/shell.php

and the stream wrapper decodes an embedded base64 payload straight into a PHP file inside the webroot.

Injection → arbitrary file write → code execution.

Third box ticked.

#### 6. The two details that make it actually work

This is the part the advisory does not tell you, and the part most write-ups skip.

#### Detail one: the request has to happen twice

The sink is a **cache read**. On the first request, the cache row does not exist, so the application builds the filter block and writes it. The malicious serialized object is now sitting in layered\_filter\_block.

On the **second, identical request**, getFromCache() finds the row and calls unserialize() on it. The gadget fires during shutdown and writes the file.

So the exploit is a request **pair**, not a single request.

And here is the counter-intuitive part: **both requests return HTTP 500.**

That is not a failure. The cache insert happens *before* the code later throws while formatting a non-numeric price. The 500 is the expected shape of a successful poison.

If you test this and walk away because you got a 500, you walk away from the bug.

#### Detail two: the payload must be NUL-free

PHP serializes protected object properties with NUL bytes in the key name:

\0\*\0propertyName

The HTTP layer in front of this application **stripped NUL bytes** from the URL. A textbook serialized object would arrive with its property names mangled and fail to deserialize.

The fix was to emit a serialized object with **no NUL bytes at all** — property names without the protected markers — and verify locally that it round-trips byte-for-byte through the module’s URL parser.

There was a second constraint: the slider value passes through strip\_tags() inside pSQL() on the way into the database. A naïve payload loses its angle brackets and breaks. The value had to be **desynchronized** so that the serialized object survived the escape:

V1 = \<tag sequence>ABCDEFGH      (padding that absorbs strip\_tags)

V2 = ";i:1;\<serialized object> (survives as part of the array)

I validated the full pipeline locally before touching the target:

serialize() -> pSQL() -> MySQL unescape -> unserialize() -> \_\_destruct() -> file write

Only then did I send it.

#### 7. Proof

Two identical requests. Both 500, both with a four-byte body.

Then one plain GET:

GET /modules/ps\_facetedsearch/cc\_shell.php?c=id HTTP/2

Host: \<redacted>


HTTP/2 200

uid=2048(jbl) gid=2048(jbl) groups=2048(jbl)

Unauthenticated. No account. No user interaction. Arbitrary command execution as the user running the web server.

The shell was a single system($\_GET\['c'\]) line, written only to prove execution. I deleted it and purged the two poisoned cache rows immediately, then verified the site was healthy again:

- shell → 404
- category page → 200
- benign price filter → 200, data-slider-values=\["20","30"\]

#### 8. What made the report land

The finding was rated **Critical, CVSS 10.0**, for deserialization of untrusted data (**CWE-502**), and resolved as fixed.

The report did not lead with the CVE. It led with four pieces of evidence:

1. **Version, from the host’s own manifest.** Not from a scanner banner.
2. **The vulnerable sink**, quoted from the source, with the data flow from URL to unserialize().
3. **A gadget present in vendor/**, so object injection has a path to impact.
4. **The feature live and reachable** on the storefront, proven with benign requests and a product-count delta.

Then, separately, the live proof of execution.

That structure answers the only question a triager is asking: *is this real on this asset, and does it matter?*

#### 9. The retest: what I check after the patch

The patch landed as a module upgrade from **3.8.0 to 4.0.4**.

The fix is a one-line change in the same function:

// before

return unserialize(current($row));


// after

return Tools::unSerialize(current($row));

PrestaShop’s Tools::unSerialize() refuses to instantiate objects unless the caller explicitly opts in. That kills the class of payload.

Verification is more than re-reading a version number. I replayed the **exact, byte-identical original exploit URL** and watched what happened:

- both requests returned the same 500 as before
- a **new** poisoned cache row was written — the app still processes the input
- but Tools::unSerialize() returned **false** on it
- the previously written shell’s modification time never changed

The gadget did not fire. No file was written.

Then I tried to break the new gate:

- lowercase o: — PHP rejects it, unserialize() returns false
- O:+8 — rejected
- leading-zero forms like O:08 — PHP accepts them, but the regex still matches the digit run
- whitespace, tab, and NUL variants — rejected
- S: escaped class names, R: references — rejected
- C: (Serializable) payloads — they pass the regex, **but** any object nested inside them still matches, and the codebase had no pure-C: chain with a dangerous sink
- the $object = true opt-in path of Tools::unSerialize() — I checked every call site in core, modules, and overrides; none pass it

No bypass. The fix held.

#### The part nobody checks

**Upgrading a module does not delete files that are already on disk.**

The shell from my original proof-of-concept, and two helper files from the test, were still sitting in the module directory after the vendor shipped the patch. I flagged all of them in the fix-verification thread and asked for a webroot audit.

The vulnerability was fixed. The *compromise artifacts* were a separate cleanup task.

That changed what I look for after a patch:

1. Is the vulnerable version actually gone?
2. Is the sink actually changed — not just version-bumped?
3. Does the original payload still fire? (Replay it byte-for-byte.)
4. Are the files the exploit wrote still there?
5. Are any test artifacts from my own PoC still there?

A patch closes the door. It does not clean the room.

#### 10. What I would tell someone starting today

- **Version manifests are free reconnaissance.** Read /modules/\*/config.xml, composer.json, package.json, CHANGELOG. The application tells you what it runs.
- **A version match is a lead. Reachability is the finding.** Prove the feature is live before you write a word.
- **Read the source of the exact version.** The advisory gives you the class; the source gives you the exploit.
- **A 500 is not always a failure.** Understand where in the request lifecycle the error happens.
- **Object injection needs a gadget.** Check vendor/ before you claim RCE.
- **Validate the whole pipeline locally** before you send anything to production.
- **After the patch, retest and then look for leftovers.** Both are part of the job.

#### Timeline

Recon

Enumerated module manifests with a simple GET

Lead

ps\_facetedsearch 3.8.0, inside the affected range

Reachability

Price slider facet live; benign filter changed product count

Source review

URL value → serialize → cache → raw unserialize()

Gadget

Logging library in vendor/ with a file-write chain

Exploit

Two-request cache poison, NUL-free payload, uid=2048

Report

Critical, CVSS 10.0, CWE-502 — resolved as fixed

Retest

Patch held; residual proof-of-concept files flagged for cleanup

The bug started with a file on the server that answers a simple question.

The severity came from spending two weeks proving the answer mattered.

*Target and vendor names are withheld. The module and CVE referenced here are publicly disclosed.*

*If this was useful, follow for more write-ups on turning version numbers into reachable bugs — and on what to check after the fix ships.*
