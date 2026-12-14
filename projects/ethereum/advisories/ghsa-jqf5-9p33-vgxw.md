# GHSA-jqf5-9p33-vgxw: Zero-length MODEXP call copies its full input buffer, letting one transaction stall block execution past the Engine API deadline

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-jqf5-9p33-vgxw |
| CVE | none assigned |
| Severity | medium |
| CWE | CWE-400, CWE-405 |
| Published | 2026-12-14T00:03:29Z |
| Updated | 2026-12-14T00:03:29Z |
| Affected | org.hyperledger.besu:besu >= 25.7.0, <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-jqf5-9p33-vgxw |

## Description (verbatim)

### Summary

A `MODEXP` (precompile `0x05`) call with a modulus length of zero makes Besu copy the caller's entire input buffer before returning an empty result. The copy is not bounded by the declared operand lengths, and the call costs only the minimum precompile gas. A contract that calls `MODEXP` in a loop with a large input region can make one transaction take tens of seconds to execute. Every Besu node that imports the block pays this cost. A consensus client paired with Besu can then miss its `engine_newPayload` deadline and lose that slot's validator duties.

The attacker needs only to get a transaction included. No peering, RPC, Engine API access or validator role is required.

### Details

In `BigIntegerModularExponentiationPrecompiledContract.computePrecompile`, an input whose declared base, exponent and modulus lengths are all zero passes the EIP-7823 length bound. It is then routed to the native `besu-native` implementation. That happens either through `useNative` or through the even-base routing that checks `LibArithmetic.ENABLED` directly. The guard that returns an empty result for a zero base and modulus length runs only on the Java route, so the native route never reaches it.

`computeNative` passes `input.toArrayUnsafe()` to the native library. A `CALL`-family operation gives the precompile a view over EVM memory. When that view starts at a non-zero offset, `toArrayUnsafe()` copies the whole view. A contract that `STATICCALL`s `MODEXP` repeatedly with `argsOffset = 1` and `argsSize` of about 2 MiB over zeroed memory reads an all-zero header. It therefore triggers a 2 MiB copy for the minimum gas on every call.

`--Xmodexp-native-enabled=false` does not prevent this. It sets only `useNative`, while the even-base routing checks `LibArithmetic.ENABLED` directly, and a zero-length base counts as even.

### Impact

Denial of service through CPU amplification during block execution. There is no consensus divergence: the block is valid, and Besu computes the correct result.

The reporter ran a devnet with stock configuration. There, one transaction at the 16,777,216 gas per-transaction cap took Besu 40.982 s to execute; geth imported the same block in 22.299 ms. The paired consensus client hit its 8 s `engine_newPayload` deadline and failed the block, so the validator lost that slot's attestation and sync-committee duties. The node recovers on the next slot, but the attacker can include such a transaction again in every block they can get it into.

### Patches and references

Fixed in Besu 26.11.2. The fix returns the empty result for a zero modulus length before any route is chosen, and passes only the 96-byte header plus the declared operands to either implementation.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/f7bddc12b491c5c3bc445c7193a1e13144bac480
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2

### Workarounds

None. Disabling native MODEXP with `--Xmodexp-native-enabled=false` does not close the native route used by this attack.
