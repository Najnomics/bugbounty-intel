# GHSA-2w4h-mjq7-6gw7 — polkadot-evm/frontier: EVM address(0) impersonation through EnsureAddressTruncated

- **Severity:** critical
- **Published:** 2026-12-03T15:03:04Z
- **URL:** https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7
- **Package(s):** frontier affected <= commit hash f04f155 patched >= commit hash f04f155
- **CVE:** None
- **Source:** GitHub repository security advisory API (fetched 2026-12-12). Verbatim description below. Linked from defendor_eng Telegram (Hydration rekt, $2.23M) — see `writeups/telegram-defendor_eng/hydration-rekt-6a26e008.md`.

---

### Summary

`EnsureAddressTruncated` in `frame/evm/src/lib.rs` accepted any signed origin whose first 20 account bytes equal the EVM address. An ed25519 public key of small order can produce valid signatures without a private key; one with 20 leading zero bytes passes as `address(0)` for `call`, `create`, `create2` and `withdraw`. Solidity treats `address(0)` as "nobody": `Ownable2Step.acceptOwnership()` passes when no transfer is pending, and renounced `Ownable` contracts pass `onlyOwner`.

### Details

1. The pre-fix check (parent `24fcbdb`, `frame/evm/src/lib.rs` lines 809-825):

   ```rust
   RawOrigin::Signed(who)
       if AsRef::<[u8; 32]>::as_ref(&who)[0..20] == address[0..20] => Ok(who)
   ```

   It has no zero-address rejection. In that revision the call sites are `withdraw` (line 302), `call` (326), `create` (406) and `create2` (494); the reporter's line numbers are from its copy.

2. `sp-core` 40.0.0 (`polkadot-sdk` stable2603) verifies ed25519 with `ed25519-zebra` 4.0.3. `VerificationKey::try_from` only decompresses `A`; `verify` checks the cofactored equation `[8][s]B = [8]R + [8][k]A` and does not reject a small-order `A` (the library's own `Default` is the identity). A small-order public key can therefore verify a forged signature.

3. A 32-byte account whose first 20 bytes are zero passes the truncated check for `address(0)`. The reporter names `0x00...0080` as such a small-order key.

### Impact

- `msg.sender == address(0)` in the EVM: `Ownable2Step.acceptOwnership()` when no transfer is pending; `onlyOwner` on contracts whose ownership was renounced; UUPS proxy upgrades; owner-level calls.
- Minting and draining through contracts that trust `address(0)`.
- `withdraw` takes the native balance mapped to `address(0)`.
- The bypass is a signed extrinsic with a small-order key, not a hash preimage.

### Severity

Critical, as user funds are at risk with certain smart contract designs.

### Recommendation

An emergency upgrade is recommended.

### Credits

Thanks to Creditcoin for the issue report.

---

## Harness notes (added)

- **Bug class:** signature-scheme edge case (ed25519 small-order public key → forgeable signatures under cofactored verification without small-order rejection) + truncated address mapping with no zero-address exclusion → impersonation of `address(0)`.
- **Exploit chain in the wild:** Hydration had renounced ownership of its Wormhole price receiver (owner = address(0)); attacker signed an extrinsic from small-order key `0x00…0080`, called `setAuthorizedEmitter(30, attacker)`, then sent a genuinely guardian-signed Wormhole message from their own emitter pricing tokenized SPY at $2B (no price bound) → 19 borrows in 78 s, ~$2.23M out.
- **Checks to automate:** (1) any ed25519 verify path: does it reject small-order / identity `A` (ed25519-zebra `verify` with cofactored equation does not; dalek `verify_strict` does)? (2) any account→address mapping by truncation/prefix: is the all-zero address (and other precompile/system addresses) excluded? (3) on Substrate-EVM chains (Frontier, Moonbeam-style), enumerate contracts whose `owner()` is `address(0)` (renounced) or with `Ownable2Step` and no pending owner — they were reachable; (4) oracle receivers without price deviation bounds.
