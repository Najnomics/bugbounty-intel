# ledger-app-bitcoin-commit-e2efbae-bip340-synthetic-nonces

- **Source URL:** https://github.com/LedgerHQ/app-bitcoin/commit/e2efbae98a16e34cc8614f935e075a1622b5ea10
- **Fetched:** 2026-12-12
- **Researcher:** pcaversaccio
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

You signed in with another tab or window. Reload to refresh your session.You signed out in another tab or window. Reload to refresh your session.You switched accounts on another tab or window. Reload to refresh your session.Dismiss alert

{{ message }}

Repository navigation

Commit e2efbae

Browse filesBrowse the repository at this point in the historyBrowse files

Use BIP-340 synthetic nonces for Schnorr signatures

Instead of only relying on the TRNG, pass the randomness from the TRNG
as aux\_rand and use mode CX\_RND\_PROVIDED, which computes the synthetic
nonce as per BIP-340 recommendations.

## 0 commit comments

## Full patch (git format-patch, fetched from github.com/LedgerHQ/app-bitcoin/commit/e2efbae98a16e34cc8614f935e075a1622b5ea10.patch)

```diff
From e2efbae98a16e34cc8614f935e075a1622b5ea10 Mon Sep 17 00:00:00 2001
From: Salvatore Ingala <6681844+bigspider@users.noreply.github.com>
Date: Thu, 8 Oct 2026 14:50:44 +0200
Subject: [PATCH] Use BIP-340 synthetic nonces for Schnorr signatures

Instead of only relying on the TRNG, pass the randomness from the TRNG
as aux_rand and use mode CX_RND_PROVIDED, which computes the synthetic
nonce as per BIP-340 recommendations.
---
 src/handler/sign_psbt/sign_input.c | 11 ++++++++++-
 1 file changed, 10 insertions(+), 1 deletion(-)

diff --git a/src/handler/sign_psbt/sign_input.c b/src/handler/sign_psbt/sign_input.c
index 16f78ecd0..96fd47d7c 100644
--- a/src/handler/sign_psbt/sign_input.c
+++ b/src/handler/sign_psbt/sign_input.c
@@ -173,8 +173,17 @@ bool __attribute__((noinline)) sign_sighash_schnorr_and_yield(dispatcher_context
             break;
         }
 
+        // BIP-340 default signing: the first 32 bytes of sig are the auxiliary randomness, and
+        // with CX_RND_PROVIDED the SDK derives the synthetic nonce
+        // k = hash_BIP0340/nonce((d XOR hash_BIP0340/aux(aux_rand)) || P || m) mod n.
+        // This makes sure nonces are unique per message even in the event of RNG failure.
+        if (cx_get_random_bytes(sig, 32) != CX_OK) {
+            error = true;
+            break;
+        }
+
         err = cx_ecschnorr_sign_no_throw(&private_key,
-                                         CX_ECSCHNORR_BIP0340 | CX_RND_TRNG,
+                                         CX_ECSCHNORR_BIP0340 | CX_RND_PROVIDED,
                                          CX_SHA256,
                                          sighash,
                                          32,
```
