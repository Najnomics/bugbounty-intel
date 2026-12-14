# GHSA-fvwf-7qx3-fwrj: trace_filter has no cap on fromAddress/toAddress, allowing unauthenticated CPU exhaustion

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-fvwf-7qx3-fwrj |
| CVE | none assigned |
| Severity | low |
| CWE | CWE-400 |
| Published | 2026-12-14T00:01:10Z |
| Updated | 2026-12-14T00:01:10Z |
| Affected | org.hyperledger.besu:besu <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-fvwf-7qx3-fwrj |

## Description (verbatim)

## Summary

`trace_filter` accepts unbounded `fromAddress` / `toAddress` lists. `eth_newFilter` and `eth_subscribe` reject more than `--rpc-max-log-filter-addresses` (default 1000) addresses, and #11667 adds the same cap to `eth_getLogs` and GraphQL `logs`, but `trace_filter` has no address cap. Each returned `FlatTrace` is matched against the lists with `List.contains`, i.e. O(addresses) per trace, and the tracing pipeline runs over up to `--rpc-max-trace-filter-range` (default 1000) blocks. A single unauthenticated JSON-RPC request can therefore force O(addresses x traces) address comparisons and occupy a JSON-RPC worker for an unbounded time.

## Affected versions

Verified on `976ca7ea0b` (Besu 26.10.0). `TraceFilter.java` and `TraceFlatTransactionStep.java` are unchanged between `976ca7ea0b` and `origin/main` `63ea3c0c69` (2026-10-21). The missing cap predates the pin.

## Preconditions

- JSON-RPC HTTP or WebSocket is reachable by the attacker.
- The `TRACE` API is enabled. It is not in the default API set (`RpcApis.DEFAULT_RPC_APIS = ETH, NET, WEB3`); the operator must add `TRACE` to `--rpc-http-api`. This lowers severity compared with GHSA-p6f8-q9mp-7mj9, which only needed the default `ETH` namespace.
- Default limits otherwise apply: request body up to 128 MB (`JsonRpcConfiguration.DEFAULT_MAX_REQUEST_CONTENT_LENGTH`), trace range up to 1000 blocks (`--rpc-max-trace-filter-range`).

## Mechanism

1. `TraceJsonRpcMethods.create()` wires `new TraceFilter(..., apiConfiguration.getMaxTraceFilterRange(), ...)` (`TraceJsonRpcMethods.java:78`).
2. `TraceFilter.response()` parses `FilterParameter`, validates the block range and enforces only `maxRange` (`TraceFilter.java:124-134`). There is no address-count check.
3. `FilterParameter` stores `fromAddress` / `toAddress` as plain lists with no cap (`FilterParameter.java:65-75`).
4. `TraceFilter` traces every transaction in the range through the pipeline (`TraceFilter.java:242-278`); `TraceFlatTransactionStep.apply()` then filters each `FlatTrace` with `fromAddress.contains(...)` and `toAddress.contains(...)` (`TraceFlatTransactionStep.java:62-80`). `List.contains` is a linear scan; with both lists set, each trace costs up to O(|fromAddress| + |toAddress|) address comparisons.
5. The lists are deserialized from the request body. At the 128 MB body limit a request can carry about 2.9M addresses (about 43 bytes per JSON address entry; our measured 200k-address body was 9.2 MB).

The work is CPU, not heap: no per-address bloom is allocated, unlike the `LogsQuery` path that caused the OOM in the `eth_getLogs` PoC. The request therefore does not crash the JVM by itself; it can pin a JSON-RPC worker and, through the shared worker pool, delay Engine API and other RPC traffic.

## Impact

- Unauthenticated CPU exhaustion on nodes that enable `TRACE` (common on archive, debug and L2 RPC fleets; not on default public nodes).
- A request with 200k addresses over 1000 blocks performs ~200k x (number of traces) comparisons. On a chain with dense traces this is billions of comparisons; the tracing pipeline runs before filtering, so the node also pays the full tracing cost for every transaction in the range.
- The shared JSON-RPC worker pool is the same resource Engine API calls use. In our `eth_getLogs` PoC, 24 such requests moved Engine RPC p50 from 4.2 ms to 1139 ms and 60/63 slots had no canonical block. That measurement is for `eth_getLogs`, not `trace_filter`; the mechanism here is CPU-only and has not been separately measured.
- No state change, no crash by itself, no consensus divergence.

## Reproduction

Control (healthy node, from `poc/runs/exp-E1-controls.log`): `trace_filter` with 1001 `fromAddress` entries returned HTTP 200 in 53.2 ms, while `eth_newFilter` with the same list returned `-32005 Filter address count exceeds limit`. The cap differential is therefore already observable for 1001 addresses; the scaling run is:

```bash
python3 - <<'PY' > /tmp/trace-filter-200k.json
import json
addrs = ["0x" + f"{i:040x}" for i in range(200000)]
print(json.dumps({"jsonrpc":"2.0","id":1,"method":"trace_filter",
                  "params":[{"fromBlock":"0x1","toBlock":"0x3e8","fromAddress":addrs}]}))
PY
time curl -s -o /dev/null -w '%{http_code} %{time_total}\n' \
  -H 'Content-Type: application/json' --data @/tmp/trace-filter-200k.json \
  http://127.0.0.1:8545
```

Expected: HTTP 200 after a time that grows linearly with the number of addresses and traces (compare 1k, 10k, 50k, 200k). If the worker pool is shared, concurrent `eth_chainId` / Engine calls should slow down during the request.

## Suggested fix

In `TraceFilter.response()`, before starting the pipeline, apply the same cap as `EthNewFilter`:

```java
final int addressCount =
    filterParameter.getFromAddress().size() + filterParameter.getToAddress().size();
if (maxFilterAddresses > 0 && addressCount > maxFilterAddresses) {
  return new JsonRpcErrorResponse(
      requestContext.getRequest().getId(), RpcErrorType.EXCEEDS_RPC_MAX_FILTER_ADDRESSES);
}
```

Pass `apiConfiguration.getMaxFilterAddresses()` into the `TraceFilter` constructor in `TraceJsonRpcMethods`, and reuse `RpcErrorType.EXCEEDS_RPC_MAX_FILTER_ADDRESSES` (`-32005`). Add a test mirroring `EthNewFilterTest`: over-cap list rejected with `-32005` and no block read; exactly-at-cap and `0` (uncapped) still trace.

## Notes

- Not separately measured: the Kurtosis stand was deleted on 2026-10-21 00:17 EEST; the 1001-address control (53 ms, accepted) is measured, the scaling curve is inferred from the code path and the `eth_getLogs` PoC.
- `TRACE` is not default, so the affected population is smaller than for GHSA-p6f8.
- CPU only, no OOM; severity is therefore likely Low/Medium.
- The `eth_getLogs` / GraphQL `logs` part of this family is public in #11667 and is not part of this report.

## Patches and references

Fixed in Besu 26.11.2.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/a6fd9b37923af6c2651ff87bd9e1be839683e919
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2
