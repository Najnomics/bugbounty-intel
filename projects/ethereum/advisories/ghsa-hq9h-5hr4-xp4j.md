# GHSA-hq9h-5hr4-xp4j: JDK 25 C2 bug (JDK-8394840) can make SDIV/SMOD throw, so Besu rejects a valid block and stops following the chain

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-hq9h-5hr4-xp4j |
| CVE | none assigned |
| Severity | high (CVSS 7.5) |
| CWE | CWE-476 |
| Published | 2026-12-17T01:48:02Z |
| Updated | 2026-12-17T01:48:02Z |
| Affected | org.hyperledger.besu:besu >= 26.4.0, < 26.11.2 (patched: 26.11.2); org.hyperledger.besu:evm >= 26.4.0, < 26.11.2 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-hq9h-5hr4-xp4j |

## Description (verbatim)

### Impact

On JDK 25, a single transaction can make Besu reject a valid block. The transaction runs the
`SDIV` or `SMOD` opcode, and Besu then stops following the chain.

`UInt256.signedDiv` and `UInt256.signedMod` read their original operands again after calling
`abs()` and `div`/`mod`. A HotSpot C2 JIT compiler bug ([JDK-8394840](https://bugs.openjdk.org/browse/JDK-8394840))
can lose one of those objects when compiled code falls back to the interpreter (deoptimization).
The method then throws a `NullPointerException` (`"divisor" is null`) instead of returning a
result. The computed quotient is never wrong; the failure is only the exception.

Besu treats the exception as an invalid transaction. It marks the valid block that contains it
invalid, answers `INVALID` to the consensus client, and stays on the parent block while the rest of
the network continues.

- **Who can trigger it:** anyone who can get one transaction into a block. No authentication and
  no special configuration are needed.
- **Default configuration:** affected. Parallel transaction processing retries a failed block, but
  a transaction that triggers the bug on several branches of the division code fails every
  attempt.
- **Which nodes:** Besu running on JDK 25, which the official Docker image ships. EVM v1 and EVM v2
  both call the affected methods.

### Patches and references

Fixed in Besu 26.11.2. Both methods now read the operand signs first and don't use the original
operands after that, so a lost object can no longer be read.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/9985125563357d2bfa6c97a85c6075cb7a72ae44
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2

26.11.2 also starts Besu with `-XX:+UnlockDiagnosticVMOptions -XX:-ReduceAllocationMerges` by
default ([#11995](https://github.com/besu-eth/besu/pull/11995), in [`build.gradle`](https://github.com/besu-eth/besu/blob/26.11.2/build.gradle#L1052-L1053)). 
This turns off the C2 optimization behind JDK-8394840 for the whole JVM. The code fix above covers
`signedDiv` and `signedMod`, but the same JDK bug can surface in other code with the same
shape; the flag covers those paths too. Reports of the same JDK bug in other Besu methods on
26.11.2 or later, run with the default start script or Docker image, are covered by this advisory
and are not separate vulnerabilities. The flag stays on until a JDK release with the fix ships
in the Besu Docker image.

### Workarounds

Upgrade to 26.11.2. If you can't upgrade yet, starting Besu with this JVM option turns off the C2
optimization involved, and the reporter found it prevented the failure in testing:

```
-XX:+UnlockDiagnosticVMOptions -XX:-ReduceAllocationMerges
```

Set it through `BESU_OPTS`.

### References

- OpenJDK bug: https://bugs.openjdk.org/browse/JDK-8394840
- OpenJDK fix (in review): https://github.com/openjdk/jdk/pull/33979

### Credits

Reported by Felipe Selmo (@fselmo) of the Ethereum Foundation STEEL team, found with a differential
fuzzer.

