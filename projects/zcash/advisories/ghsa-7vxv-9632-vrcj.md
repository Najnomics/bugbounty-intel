# GHSA-7vxv-9632-vrcj: Unbounded address strings cause quadratic-time Base58 decoding in the lightwalletd gRPC server and address RPCs

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-7vxv-9632-vrcj |
| CVE | none assigned |
| Severity | medium (CVSS 5.3) |
| CWE | n/a |
| Published | 2026-12-16T11:48:58Z |
| Updated | 2026-12-16T11:48:58Z |
| Affected | zebra-rpc <=6.4.1 |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-7vxv-9632-vrcj |

## Description (verbatim)

# Unbounded address strings cause quadratic-time Base58 decoding in the lightwalletd gRPC server and address RPCs

| Field | Content |
|---|---|
| Severity | Medium (5.3). |
| CVSS 3.1 | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L` (5.3, Medium) |
| CWE | CWE-407: Inefficient Algorithmic Complexity; CWE-400: Uncontrolled Resource Consumption |
| Affected versions | Unauthenticated gRPC path: `zebrad` 6.4.0 to 6.4.1. Authenticated JSON-RPC path: `zebrad` 1.0.0 and later. |
| Patched versions | TBD |
| Reporter credit | OSS-Fuzz (Google), `rpc_handler_fuzz` harness |

## Am I affected

You are affected by the unauthenticated path if all of these are true:

- You run `zebrad` 6.4.0 or 6.4.1.
- `[rpc] lightwalletd_listen_addr` is set in your `zebrad.toml`. It is unset by default.
- Clients you do not fully control can reach that port, including through a reverse proxy.

You are affected by the authenticated path if all of these are true:

- You run `zebrad` 1.0.0 or later.
- `[rpc] listen_addr` is set. It is unset by default.
- A client with RPC credentials (or any client, if you disabled `enable_cookie_auth`) can send `validateaddress`, `z_validateaddress`, `getaddressbalance`, `getaddresstxids` or `getaddressutxos`.

If neither RPC listener is enabled, you are not affected.

## Summary

A single request carrying a long address string can occupy one of the node's async worker threads for tens of minutes. Enough concurrent requests can occupy all of them.

On `zebrad` 6.4.x with the lightwalletd gRPC listener enabled, no authentication is required. That listener is designed to accept untrusted light-client traffic. The node recovers once the requests stop. There is no consensus, funds or memory-safety impact.

## Details

`zebra_chain::transparent::Address::from_str` and `zcash_address::ZcashAddress::from_str` both fall back to Base58Check decoding with no bound on input length. The Base58 decoder in `bs58` 0.5.1 is quadratic in input length: for each input character it multiplies the whole accumulated output by 58. The checksum is only verified after the full decode.

A string of valid Base58 characters is never rejected early. For example, `"9".repeat(N)` works. The resulting costs:

- A 318,965-character input takes about 23 seconds to reject (release build, one core).
- At the 4 MiB gRPC message limit, the extrapolated cost is on the order of an hour per message.

The parse runs synchronously inside async handlers on the node's shared multi-threaded tokio runtime (`zebrad/src/components/tokio.rs:40`). This has two consequences:

- Each such request blocks a runtime worker thread until the decode finishes.
- Client disconnection or cancellation does not interrupt the decode, because there is no await point inside it.

Affected entry points, pinned to `v6.4.1`:

- **lightwalletd gRPC server (no authentication):** the relevant handlers are in `zebra-rpc/src/lightwalletd/methods.rs`.
  - `GetTaddressTxids` (L257) and `GetTaddressTransactions` (L268) reach `get_address_tx_ids` via `taddress_transactions_stream` (L810, L840).
  - `GetTaddressBalance` (L279) and `GetAddressUtxos` / `GetAddressUtxosStream` (L546, L555) reach `get_address_balance` and `get_address_utxos`.
  - `GetTaddressBalanceStream` (L290) parses each streamed address directly in `collect_streamed_addresses` (L919). A single stream can carry up to 10,000 messages (`MAX_REQUEST_ADDRESSES`, L44). Each message is bounded only by tonic's default 4 MiB decoding limit.
  - The server allows 20 concurrent streams per connection (`zebra-rpc/src/lightwalletd/server.rs:24`).
- **JSON-RPC (authenticated by default):**
  - `validateaddress` calls `validate_address` (`zebra-rpc/src/methods/types/validate_address.rs:48`).
  - `z_validateaddress` calls `z_validate_address` (`zebra-rpc/src/methods/types/z_validate_address.rs:85`).
  - `getaddressbalance`, `getaddresstxids` and `getaddressutxos` call `valid_addresses()` (`zebra-rpc/src/methods.rs:3946`, called at L1428, L2428, L2474).
  - The request body limit is about 4 MB (`zebra-rpc/src/server.rs:132`).
- **Shared sink:** all of the above reach one of two parsers.
  - `zebra-chain/src/transparent/address.rs:137` calls `bs58::decode(s).with_check(None).into_vec()`.
  - `zcash_address` 0.13.0 `ZcashAddress::from_str` trims the input, fails the Bech32/Bech32m attempts quickly, then calls `bs58::decode`.

## Impact

An attacker who can reach an affected listener can hold node worker threads busy for as long as they keep sending oversized address strings. Doing this concurrently across enough streams or requests degrades or stalls unrelated node work that shares the runtime, including peer handling, block sync and other RPCs.

Scope limitations:

- The unauthenticated path exists only on 6.4.x, and only when the non-default, experimental lightwalletd listener is enabled.
- The JSON-RPC path requires RPC credentials under the default configuration.
- The effect is transient: it ends when requests stop, or on restart. Nothing is persisted.
- There is no consensus divergence, no funds or value-accounting impact, no memory corruption and no information disclosure.

## Patches

TBD.

The recommended fix bounds the Base58 attempt, not the address:

- Reject strings longer than 64 characters in `transparent::Address::from_str` before decoding. The longest valid transparent (Base58Check) or TEX address is 46 characters.
- In `validateaddress`, trim, then treat inputs longer than 64 characters as invalid.
- In `z_validateaddress`, trim, then send inputs longer than 128 characters only to the linear-time Unified Address decoder. The longest Base58 address (Sprout) is 95 characters.

This preserves the results zcashd returned for every valid input, including whitespace-padded addresses and Unified Addresses up to the ZIP 316 maximum.

## Workarounds

- Unset `lightwalletd_listen_addr` until you upgrade, or restrict its port to clients you trust.
- If it must stay public, have your reverse proxy cap gRPC request message size for the address-bearing `CompactTxStreamer` methods. A few KiB is far above any valid request of that kind. Do not apply this cap to `SendTransaction`, which legitimately carries large transactions.
- Keep the JSON-RPC port on loopback with cookie authentication enabled (the default). Operators exposing JSON-RPC to other services should reject address parameters longer than 128 characters at the proxy.

## Credit

Discovered by OSS-Fuzz (Google) via the `rpc_handler_fuzz` harness.

## References

- CWE-407: https://cwe.mitre.org/data/definitions/407.html
- CWE-400: https://cwe.mitre.org/data/definitions/400.html
- ZIP 316 (Unified Addresses; maximum encoding length): https://zips.z.cash/zip-0316
- https://github.com/ZcashFoundation/zebra/blob/v6.4.1/zebra-chain/src/transparent/address.rs#L135-L138
- https://github.com/ZcashFoundation/zebra/blob/v6.4.1/zebra-rpc/src/lightwalletd/methods.rs#L904-L926
- https://github.com/ZcashFoundation/zebra/blob/v6.4.1/zebra-rpc/src/methods/types/validate_address.rs#L48
- https://github.com/ZcashFoundation/zebra/blob/v6.4.1/zebra-rpc/src/methods/types/z_validate_address.rs#L85
- https://github.com/ZcashFoundation/zebra/blob/v6.4.1/zebra-rpc/src/methods.rs#L3946-L3960

