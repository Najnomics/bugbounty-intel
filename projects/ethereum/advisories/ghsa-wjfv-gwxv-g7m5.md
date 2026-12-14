# GHSA-wjfv-gwxv-g7m5: Denial of service via decimal rendering of a multi-megabyte typed-transaction chainId

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-wjfv-gwxv-g7m5 |
| CVE | none assigned |
| Severity | medium (CVSS 6.5) |
| CWE | CWE-400, CWE-770 |
| Published | 2026-12-14T00:06:30Z |
| Updated | 2026-12-14T00:06:30Z |
| Affected | org.hyperledger.besu:besu <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-wjfv-gwxv-g7m5 |

## Description (verbatim)

## Details

A type-2 (EIP-1559), type-3 (blob) or type-4 (EIP-7702) transaction carries its chainId as an RLP scalar, and the release reads it with the unbounded RLPInput.readBigIntegerScalar(): `ethereum/core/src/main/java/org/hyperledger/besu/ethereum/core/encoding/EIP1559TransactionDecoder.java:43`, `.../BlobTransactionDecoder.java:73`, `.../CodeDelegationTransactionDecoder.java:45` (26.11.0). On main the same three decoders call `ChainId.readFrom(input)` (EIP1559TransactionDecoder.java:41, BlobTransactionDecoder.java:70, CodeDelegationTransactionDecoder.java:43), whose one-argument branch still ends in `return of(input.readBigIntegerScalar())` (`ethereum/core/src/main/java/org/hyperledger/besu/ethereum/core/ChainId.java:213` in 26.11.0; the merged ChainId refactor PR 11866, 2026-11-11, kept that branch unbounded).

`MainnetTransactionValidator.validate` calls `validateTransactionSignature` before every other check (`.../mainnet/MainnetTransactionValidator.java:92-96`), and on a chain-id mismatch it builds the rejection text eagerly with `String.format("transaction was meant for chain id %s and not this chain id %s", transaction.getChainId().get(), chainId.get())` (26.11.0, `.../MainnetTransactionValidator.java:377-379`; main, lines 380-383). The `%s` conversion calls `BigInteger.toString()`, whose decimal conversion is superlinear in the number's width.

Measured on the unmodified 26.11.0 release tarball (sha256 9e14f6d9bbfd3f1aaf58c47cfb209d596931b40f4bc2790219328b36ffbcd227), one node, Osaka active, JDK 25:

- `engine_newPayloadV4` with one transaction whose chainId is 1 MiB took 3,081-3,392 ms and returned INVALID with a 2,525,482-character validationError; at 2 MiB, 7,675 ms and 5,050,704 characters; at 4 MiB, 22,217-22,357 ms and 10,101,150 characters. The largest transaction an Osaka block admits is a chainId of 8,387,941 bytes (block RLP 8,388,607 of the 8,388,608-byte limit): the call returned HTTP 504 at 30,052 ms, and a cheap engine call queued behind it answered only after the worker freed, 65 s after the call started.
- Engine calls are serialized on one ordered worker (`OrderedExecutionJsonRpcMethod`, `.../methods/OrderedExecutionJsonRpcMethod.java:42-65`): a `engine_newPayloadV4` sent 1.5 s into the 1 MiB call waited 1,946 ms, and one sent 3 s into the 4 MiB call waited 19,946 ms. The main JSON-RPC port was unaffected (concurrent `eth_blockNumber` maxima 7-14 ms).
- `eth_sendRawTransaction` reaches the same validator only up to the transaction pool's per-transaction cap (`--tx-pool-max-tx-bytes`, default 128 KiB, `.../eth/transactions/TransactionPoolConfiguration.java:111`, enforced at `.../TransactionPool.java:524` before the chain-id check). A chainId of 131,021 bytes (transaction 131,072 bytes) took 69-97 ms; 131,022 bytes and above were refused with "Transaction size exceeds the maximum allowed size" in 3-4 ms. The main HTTP port's 10 MiB body limit let a 5,242,000-byte chainId through (10,484,176-byte request) and answered 413 at 10,600,176 bytes.

The same input shape was bounded for the legacy encoding by commit 97702f79eca1 (2026-10-20, in 26.11.0): `FrontierTransactionDecoder.java:72` reads the legacy `v` with `readBigIntegerScalar(33)`, while the typed encodings' chainId was left unbounded. A 120 KiB legacy `v` is therefore refused at decode in 46 ms on 26.11.0 but decoded and validated in 26.9.0. No release carries the typed-transaction bound.

## Proof of Concept

```text
The full pasteable steps (JDK 25, release tarball, genesis, node, Repro.java) are in the first comment on this advisory as one shell script; they were run as written on a fresh Linux machine. Key commands and their output:
$ curl -fsSL https://github.com/besu-eth/besu/releases/download/26.11.0/besu-26.11.0.tar.gz | sha256sum   # 9e14f6d9bbfd3f1aaf58c47cfb209d596931b40f4bc2790219328b36ffbcd227
$ ./besu-26.11.0/bin/besu --genesis-file=genesis.json --network-id=1337 --rpc-http-enabled --rpc-http-port=8545 --rpc-http-api=ETH,ENGINE --engine-rpc-enabled --engine-rpc-port=8551 --engine-jwt-secret=jwt.hex --host-allowlist='*' --engine-host-allowlist='*'
$ javac -cp '/work/besu-26.11.0/lib/*' -d /work Repro.java && java -cp '/work/besu-26.11.0/lib/*:/work' Repro 1048576
# genesis 0x488a1e9e4c2cf716dbe66ab26590bd5ce42495d4552048ec96462d8264f4ac19 gasLimit=30000000
# eth_sendRawTransaction chainId=131021B tx=131072B -> http=200 in 347 ms: Wrong chainId
# eth_sendRawTransaction chainId=1048576B tx=1048627B -> http=200 in 32 ms: Transaction size exceeds the maximum allowed size
# engine_newPayloadV4 chainId=1048576B blockHash=0x3c00fc7348d46d7fe8055c7735f557dfb58555c365d0221e07713b1ef2a28a46 request=2098593B -> http=200 in 3890 ms status=INVALID validationError=2525482 chars
# validationError prefix: Block processing error: transaction invalid transaction was meant for chain id 288955285155081983751
```

## Impact

A block proposer can cause a denial of service on a Besu 26.11.0 node: one type-2/3/4 transaction with a multi-megabyte chainId exhausts the shared block-processing / engine_newPayload worker for seconds to about a minute while the node converts that integer to decimal in order to reject the transaction. Measured on one node: 3.1 s for a 1 MiB chainId, 7.7 s for 2 MiB, 22.2 s for 4 MiB, and about 65 s for the 8,387,941-byte chainId that fills an Osaka block to its 8 MiB RLP limit. Engine calls are serialized on that one worker, so every other engine_newPayload / forkchoiceUpdated waits behind the conversion, the consensus client receives a 504 gateway timeout at 30 s while the worker is still busy, and at a 12-second slot time the node is occupied for several slots by one invalid block. The 65 s figure is inferred from when a queued engine call was next answered; the 1, 2 and 4 MiB figures are direct timings. Two further paths were read from source and not run: a devp2p peer serving a self-consistent header and body during sync, and on a QBFT/IBFT network the round's proposer, whose proposal goes through full block validation on every validator. Through `eth_sendRawTransaction` and transaction gossip the pool's 128 KiB per-transaction cap bounds the cost to under 100 ms per transaction (measured for the RPC path, read for gossip).

## Remediation

Bound the typed-transaction chainId at decode, as the legacy `v` (33 bytes) and the EIP-7702 inner authorization chainId (32 bytes) already are: read it with `readUInt256Scalar()` or `readBigIntegerScalar(32)` in `EIP1559TransactionDecoder.java:43`, `BlobTransactionDecoder.java:73` and `CodeDelegationTransactionDecoder.java:45` of 26.11.0 (at main, pass the bound to `ChainId.readFrom(input, 32)` in the three decoders, or bound the one-argument `ChainId.readFrom` itself), and ship it in a release after 26.11.0.

## Disclosure Notes

No public issue, pull request or advisory names this typed-transaction path. The nearest repository advisory, GHSA-pmrq-5v5f-x6mf, bounds only the per-authorisation inner chainId of an EIP-7702 tuple; PR 11866 (merged 2026-11-11) introduced the ChainId value object but left the one-argument readFrom unbounded. The legacy `v` fix commit 97702f79eca1 carries no published advisory. The 26.11.0 release tarball was measured at sha256 9e14f6d9bbfd3f1aaf58c47cfb209d596931b40f4bc2790219328b36ffbcd227; 26.9.0 at 172b29069837f13436a20bd7c8234aeca67917d8a378e81e2bd4a205c57540ea. Reported privately through GitHub private vulnerability reporting on besu-eth/besu; nothing has been disclosed publicly. Everything measured ran on the unmodified release tarballs of 26.11.0 and 26.9.0 on one machine; the engine payload is a sibling of genesis whose block hash is computed with the node's own header builder, not a mined block.

When you publish this advisory, please request a CVE for it with the Request CVE button on the advisory page. Please credit the report to the GitHub user superbot-helper.

## Patches and references

Fixed in Besu 26.11.2.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/abd3b7069ad2861f18078bda4864d17b7771f166
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2
