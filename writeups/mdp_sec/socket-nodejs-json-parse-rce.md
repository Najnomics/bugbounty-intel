# socket-nodejs-json-parse-rce

- **Source URL:** https://socket.dev/blog/nodejs-json-parse-rce
- **Fetched:** 2026-12-18
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Node.js Patches Critical Remote Code Execution Vulnerability in JSON.parse()

The emergency release addresses a V8 memory corruption flaw discovered through AI-assisted research, with exposure extending to routine JSON request processing.

- Sarah Gooding

The Node.js project today [disclosed a critical vulnerability](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability) in `JSON.parse()` that allows unauthenticated remote attackers to crash applications and, under certain conditions, execute arbitrary code on servers. The vulnerability affects previous releases of Node.js 26, the runtime's newest LTS line.

Tracked as [CVE-2026-143945](https://www.cve.org/CVERecord?id=CVE-2026-143945) with a CVSS score of 9.8, the vulnerability originates in V8, the JavaScript engine developed by Google and bundled with Node.js. Security researcher Tyler Nighswander reported the issue in collaboration with Claude and Anthropic Research.

The disclosure comes just eight days after Node.js shipped its December security releases. Developers who updated to Node.js 26.15.0 last week will need to upgrade again.

## Vulnerability Affects Routine JSON Request Processing

[#](#Vulnerability-Affects-Routine-JSON-Request-Processing)

The ubiquity of JSON parsing in server-side JavaScript makes the vulnerability a widespread security concern. Applications don't need to use an obscure API, experimental feature, or vulnerable npm package to be exposed.

Malformed, deeply nested JSON can trigger a use-after-free vulnerability in V8's parser. Although the JavaScript application receives a `SyntaxError`, memory corruption has already occurred beneath the JavaScript execution layer. Conventional exception handling offers no protection.

The bug had already surfaced in a [public GitHub issue](https://github.com/nodejs/node/issues/67287) on November 6, when a developer encountered memory corruption while parsing approximately 380 KB of AI model output. The developer documented unexpected behavior following a caught parsing exception, including fatal process crashes. Node.js contributor Antoine du Hamel closed the issue on December 17, confirming that the new releases address the bug.

The incident also illustrates the risk to applications processing AI-generated structured data, where malformed JSON can occur during ordinary application use, even in the absence of an attacker.

Developers may also be exposed without explicitly calling `JSON.parse()` anywhere in their application code. Express, for example, provides [built-in JSON parsing middleware](https://expressjs.com/en/api.html#express.json) through `express.json()`. Applications routinely delegate parsing to their frameworks before performing application-level schema validation.

The Node.js security team reproduced a working RCE exploit against an official Node.js 26.15.0 binary running a minimal HTTP application. While the demonstrated exploit has specific application and deployment requirements, the project cautions that other exploitation methods may exist. Deployments behind reverse proxies should not assume they are protected.

## Node.js Fast-Tracks Upstream V8 Fix

[#](#Node.js-Fast-Tracks-Upstream-V8-Fix)

The security fix originated upstream in V8 with a [commit](https://github.com/v8/v8/commit/c00d450dc6098c50b94569ec8ae8a5c0ca77cb7f) by Chromium engineer Patrick Thier titled “\[json\] Encapsulate continuation stack in JsonContinuations.”

The change, spanning two files in V8's JSON parser implementation, ensures that internal resources are released in the correct order when parsing terminates prematurely. The original commit message describes the change in terms of internal resource management without identifying its remote code execution implications.

Node.js security contributor Rafael Gonzaga opened a [fast-tracked backport PR](https://github.com/nodejs/node/pull/68338) on December 16, which received approvals from multiple project contributors, including Richard Lau and Matteo Collina.

In an unusual departure from its regular security release schedule, the Node.js project apologized for publishing the fix on a Thursday so close to the holidays. The project typically avoids security releases on Thursdays, Fridays, and near holidays to give teams adequate time to plan and deploy updates.

“This vulnerability is rated critical, so it did not follow our regular security release schedule,” the project said. “We decided that making the fix and this notice available right away was better for users than waiting for a more convenient date.”

## AI Is Compressing the Vulnerability Disclosure Window

[#](#AI-Is-Compressing-the-Vulnerability-Disclosure-Window)

Matteo Collina, a member of the Node.js Technical Steering Committee who supported fast-tracking the V8 fix, [warned on Thursday](https://x.com/matteocollina/status/2133633837162787284) that the gap between AI labs and independent security researchers discovering the same vulnerabilities has narrowed to just 24 hours.

The Node.js disclosure is the second major security development involving JSON processing and AI-assisted vulnerability research in the past week.

On December 10, [Trail of Bits disclosed critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/), a high-performance Python JSON library. Trail of Bits and OpenAI independently identified vulnerabilities in the library and demonstrated arbitrary code execution.

Anthropic Research also collaborated with security researcher Chris Rohlf on an HTTPS and HTTP/2 authorization bypass vulnerability addressed in [last week's Node.js security releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases).

As AI-assisted vulnerability discovery accelerates, maintainers have less time to coordinate fixes across downstream projects before other researchers or attackers independently identify the same vulnerabilities. For widely deployed components such as V8, that window must also accommodate the time it takes downstream projects to backport fixes, ship new releases, and get those releases into production.

## Node.js 26 Users Should Upgrade Immediately

[#](#Node.js-26-Users-Should-Upgrade-Immediately)

- **Node.js 26:** Upgrade to 26.15.1 or later.
- **Node.js 27 alpha:** Upgrade to 27.0.0-alpha.0.4.0 or later.
- **Node.js 24 and 22:** Unaffected by this vulnerability.

Organizations should verify the Node.js versions running in production, rebuild affected container images, and restart services after upgrading. Updating npm dependencies alone will not remediate the vulnerability, as the affected code is compiled into the runtime itself.
