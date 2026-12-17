# GHSA-mcmq-59xj-4j68: A JSON-RPC request with nested raw-value keys can overflow a thread's stack and crash zebrad

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-mcmq-59xj-4j68 |
| CVE | none assigned |
| Severity | medium (CVSS 5.9) |
| CWE | CWE-674 |
| Published | 2026-12-16T11:06:48Z |
| Updated | 2026-12-16T11:06:49Z |
| Affected | zebra <8.0.0 (patched: 8.0.0) |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-mcmq-59xj-4j68 |

## Description (verbatim)

## Summary

A client that is allowed to call Zebra's JSON-RPC server can crash the node with one request. Zebra parses most request bodies into a generic JSON value before it handles them. The JSON library it uses, `serde_json`, limits how deeply a document can nest, but it started a new limit each time it met a reserved object key and parsed the text stored under it. A request that nests that key many times makes the parser recurse until the thread's stack overflows, and the `zebrad` process aborts.

The request is parsed only after authentication succeeds. A node is exposed to clients it does not trust only if authentication is turned off, or if someone else holds its cookie or password. The JSON-RPC server is off by default, and cookie authentication is on by default when it is enabled.

Fixed in `zebrad` 8.0.0, which uses `serde_json` 1.0.157.

## Details

### Am I affected

You are affected if all of the following hold:

- You run `zebrad` 2.3.0 through 7.3.0.
- The JSON-RPC server is enabled (`rpc.listen_addr` is set). It is off by default.
- A client you do not trust can send requests that pass authentication. That is the case when cookie authentication is off and no user and password are set, and the client can reach the port. It is also the case when a party you do not trust holds the cookie or the password.

Default configurations are not affected. The lightwalletd and indexer listeners do not parse requests this way.

### Root cause

Line references are pinned to v7.3.0.

1. **The server parses the body after the credential check.** The HTTP middleware checks the credentials first and returns an error if they fail ([`zebra-rpc/src/server/http_request_compatibility.rs:480`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server/http_request_compatibility.rs#L480)). With no authentication configured, every request passes ([`:135-142`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server/http_request_compatibility.rs#L135-L142)).

2. **Most bodies are parsed into generic JSON values.** A request that is already in the exact form Zebra forwards is passed on unparsed ([`:222`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server/http_request_compatibility.rs#L222)). Any other body, for example one whose `params` hold an object, is parsed into a request type whose `params` and `id` fields are `serde_json::Value` ([`:230`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server/http_request_compatibility.rs#L230), [`:520`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server/http_request_compatibility.rs#L520), [`:526`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server/http_request_compatibility.rs#L526)). Before 7.3.0 every body was parsed this way.

3. **The body can be large.** The limit is two times the maximum block size plus 1,024 bytes, about 4 MB ([`zebra-rpc/src/server.rs:133`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/src/server.rs#L133)). The crash needs far less.

4. **`serde_json` restarted its depth limit on a reserved key.** Zebra enables the library's `raw_value` feature ([`zebra-rpc/Cargo.toml:55`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebra-rpc/Cargo.toml#L55)). With it, `serde_json` 1.0.149 treats an object whose key is its reserved raw-value token as a holder of JSON text, and parses that text with a new parser (`src/value/de.rs:132-135`). The new parser starts with the full depth limit of 128 (`src/de.rs:63`). The text can hold another such object, so the nested parsers call each other with no overall limit.

5. **The parse runs on a runtime thread with the default stack.** Zebra builds its Tokio runtime without setting a stack size ([`zebrad/src/components/tokio.rs:40`](https://github.com/ZcashFoundation/zebra/blob/v7.3.0/zebrad/src/components/tokio.rs#L40)), so each thread has 2 MiB. When the nesting exceeds it, the thread overflows its stack and the process aborts. A stack overflow cannot be caught or recovered from.

### Patches

`zebrad` 8.0.0 pins `serde_json` 1.0.157 ([#12768](https://github.com/ZcashFoundation/zebra/pull/12768)). That version returns an error when raw-value text itself contains the reserved key, so the parsers can no longer nest. Zebra then forwards the body unchanged and the request fails with an ordinary error response.

If you build `zebrad` from crates.io, use `cargo install --locked zebrad` so the build uses the pinned version.

### Workarounds

Keep authentication on, and do not share the cookie or the password with parties you do not trust. Do not expose the JSON-RPC port to untrusted networks. No setting protects a node from a client that passes authentication.

### Credit

Reported by oss-scanner. The underlying `serde_json` defect was reported to its maintainer separately by Ruben Fiszel.

### Timeline

- 2026-11-26: reported to the Zcash Foundation.
- 2026-12-07: `serde_json` 1.0.157 released with the fix. Zebra updated to it the same day.
- 2026-12-15: `zebrad` 8.0.0 released.

### References

- [RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650.html)
- [serde-rs/json issue 1383](https://github.com/serde-rs/json/issues/1383) and [pull request 1384](https://github.com/serde-rs/json/pull/1384)
- [ZcashFoundation/zebra pull request 12768](https://github.com/ZcashFoundation/zebra/pull/12768)

## Proof of concept

No working request is included here.

The reporter showed one request aborting a Regtest node, and reported that a release build aborts at 75 levels of nesting in a body of about 76 KB.

The Zcash Foundation checked the parse on its own, outside a node, with the request type from 7.3.0 on a thread with a 2 MiB stack. With `serde_json` 1.0.149, a body with 30 levels (17.6 KB) parsed, and a body with 40 levels (27.4 KB) overflowed the stack and aborted the process. With `serde_json` 1.0.157, the same bodies up to 150 levels (267 KB) returned an error.

## Impact

Availability only. One request stops the node, and the request can be repeated each time the node restarts. The defect does not expose data, change the chain state, or let the client call methods it could not already call.

The crash needs a request that passes authentication, so in the default configuration only the node's own operator can cause it.
