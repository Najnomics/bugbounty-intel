# GHSA-qxg3-c2vr-hr22: Unrecoverable IBFT Commit Seals Can Stall Consensus Rounds

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-qxg3-c2vr-hr22 |
| CVE | none assigned |
| Severity | high |
| CWE | n/a |
| Published | 2026-12-14T00:04:46Z |
| Updated | 2026-12-14T00:04:46Z |
| Affected | org.hyperledger.besu:besu <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-qxg3-c2vr-hr22 |

## Description (verbatim)

### Summary
IBFT Commit validation dereferences a failed signature-recovery result. A malicious current validator can send an otherwise well-formed Commit with an unrecoverable commit seal, causing validation to throw and losing the affected consensus round.

### Details
In Besu 26.7.1 at commit `49026aaf059f832a93f964d8d27191de2f0580e9`, `SignedDataValidator.validateCommit` obtains the commit-seal creator through `Util.signatureToAddress` and immediately dereferences the result. An unrecoverable seal yields no recovered address. The normal Commit path reaches this validation through `MessageValidator`; buffered Commit messages are revalidated when the Proposal arrives through `RoundState`.

The validator-membership check is reached on the same path, so the sender must be a current validator. The event multiplexer logs the exception; the recorded effect is loss of the affected round rather than a process crash.

### PoC
Use a four-validator IBFT 2.0 network with one Byzantine current validator. For the control, send the same number of otherwise equivalent Commit messages with recoverable seals from a non-validator key; require clean rejection and normal block cadence.

For the fault case, send an otherwise well-formed Commit carrying an unrecoverable seal for one target height and then for four consecutive rounds. Observe the validation exception, the affected round numbers, and the elapsed time to finalization. The four-round case recorded a recoverable 150-second delay; ordinary progress resumed when the messages stopped.

### Impact
A malicious current validator can cause recoverable finality delays by repeatedly losing consensus rounds. This report does not claim arbitrary-peer reachability, a process crash, a permanent or network-wide halt, a fork, or fund impact.

### Suggested remediation
Treat signature-recovery failure as an invalid Commit before dereferencing the result, and isolate invalid-message failures so they cannot interrupt processing of the rest of the round.

### Patches and references

Fixed in Besu 26.11.2.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/f952f5c862fe2997f0be0d76312dfb1785eacd1e
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2
