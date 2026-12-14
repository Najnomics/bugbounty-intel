# Bypassing a Payment Gateway Through Smali-Level Dead Code Discovery

- **Source URL:** https://medium.com/@abdullah44040/bypassing-a-payment-gateway-through-smali-level-dead-code-discovery-77f9a2e4da52?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260705153119/https://medium.com/@abdullah44040/bypassing-a-payment-gateway-through-smali-level-dead-code-discovery-77f9a2e4da52
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13362 (id 13362)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bypassing a Payment Gateway Through Smali-Level Dead Code Discovery

*How static analysis of an unused code path led to a full payment bypass in a production mobile application.*

During a recent engagement with a mobile application that handled financial transactions, I identified a critical business logic vulnerability that allowed complete circumvention of the payment gateway. The attack chain combined **SSL pinning bypass**, **man-in-the-middle (MITM) traffic analysis**, and **static reverse engineering** of the application’s Dalvik bytecode — ultimately uncovering a dormant payment type that the server-side accepted without processing any actual charge.

The application name and endpoints are redacted. The vulnerability has been responsibly disclosed.

## Defeating the Transport Layer

The application enforced **certificate pinning** — a technique where the app validates the server’s TLS certificate against a pre-embedded fingerprint, rejecting any connection that doesn’t match. This effectively prevents proxy-based interception even on a device where a custom CA certificate has been installed.

I used **Frida**, a dynamic binary instrumentation framework, to hook into the app’s runtime and neutralize the pinning logic. Frida injects a JavaScript engine into the target process, allowing you to intercept and modify function behavior on the fly. In this case, the hooks targeted `X509TrustManager` validation callbacks and OkHttp's `CertificatePinner`, forcing them to accept any certificate — including my Burp Suite proxy's.

`frida -U -f com.target.app -l pinning_bypass.js --no-pause`
With pinning defeated, all HTTPS traffic between the app and its backend was now visible and modifiable through **Burp Suite**.

## Analyzing the Payment Transaction

I walked through the standard purchase flow while monitoring the proxied traffic. At the point of payment, the app issued a `POST` request carrying a JSON payload:

```
{
  "order_id": "ORD-84729",
  "amount": 149.99,
  "currency": "QAR",
  "payment_gateway": "card",
  "card_token": "tok_1MzR5e2eZvKYlo2C..."
}
```
The `payment_gateway` parameter indicated a **server-side routing mechanism** — the backend was using this client-supplied value to determine *which payment processor* to invoke. This is an immediate red flag: allowing the client to dictate the processing path of a financial transaction introduces **business logic attack surface**.

## Parameter Tampering — Hitting a Wall

My first approach was direct parameter manipulation via Burp’s Repeater. I substituted `payment_gateway` with a range of plausible and implausible values — `"wallet"`, `"apple_pay"`, `"paypal"`, `"test"`, `"free"`, empty strings. Every attempt returned either a `400` or `422`, indicating server-side validation against an **allowlist** — a predefined set of accepted values.

Blind fuzzing was ineffective. The server knew exactly which values it would accept, and I was guessing. To move forward, I needed to extract that allowlist from the application itself.

## Static Analysis: Smali Disassembly

I pulled the APK from the device and decompiled it using **apktool**, which outputs the application’s compiled code as **smali** — the human-readable representation of Dalvik bytecode (the instruction set that runs on Android’s virtual machine).

`apktool d target.apk -o target_smali`
I also ran the APK through **jadx** for a higher-level Java decompilation as a cross-reference, but smali was the authoritative source — jadx can occasionally misrepresent control flow in obfuscated or edge-case code paths.

Targeted grepping for `payment_gateway` references led me to the class responsible for payment routing. The smali revealed a **conditional dispatch structure** — essentially a switch statement — that compared the gateway string against known values:

```
const-string v2, "card"
invoke-virtual {v1, v2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
...
const-string v2, "stc_pay"
invoke-virtual {v1, v2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
...
const-string v2, "null"
invoke-virtual {v1, v2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z
```
The third comparison was the vulnerability. The string `"null"` — not a null reference, but the literal four-character string — was a valid case in the dispatch logic. Tracing the execution path for that branch showed it invoked `markOrderComplete()` directly, **bypassing the entire payment processing pipeline**. No tokenization, no charge, no gateway verification. Just order fulfillment.

This is what’s known as a **dead code path** — logic that exists in the compiled binary but was never intended to be reachable by end users. Almost certainly a developer convenience for testing purchases without hitting a live payment processor, left in the production build.

## Exploitation

The bypass was trivial once the valid value was known. I intercepted the payment request in Burp, replaced `"card"` with `"null"`, stripped the now-unnecessary `card_token` field, and forwarded:

```
{
  "order_id": "ORD-84729",
  "amount": 149.99,
  "currency": "QAR",
  "payment_gateway": "null"
}
```
**200 OK — order completed. Zero charge.**

The server accepted `"null"` as a legitimate gateway type, routed the transaction through the no-op path, and marked the order as fulfilled. Full payment bypass, reproducible on any order.

## Root Cause Analysis

Two architectural failures converged here:

**Insufficient server-side transaction integrity.** The backend delegated payment routing to a client-supplied parameter without independent verification. Order completion should never depend on the client’s claim of how payment was processed. The correct architecture involves **server-to-server confirmation** — the backend contacts the payment processor directly to verify that funds were captured before fulfilling the order, regardless of what the client sends.

**Residual debug logic in production.** The `"null"` gateway type served no legitimate production purpose. Its presence in the shipped binary represents a failure in the **secure SDLC** (Software Development Lifecycle) — specifically, the absence of build-time stripping of test code or feature-flag gating that would prevent debug paths from being reachable in release builds.

## Methodology Takeaway

This finding reinforces a principle I keep coming back to: **when dynamic testing stalls, pivot to static analysis.** Traffic interception and parameter fuzzing are powerful, but they’re bounded by what you can guess. The application’s own codebase contains the answers — the valid values, the hidden paths, the logic the developers assumed would never be reached. Smali-level analysis is tedious but definitive, and for Android targets, it remains one of the most reliable ways to surface business logic vulnerabilities that automated scanners will never catch.

The most dangerous code in any application is the code nobody remembers writing.

**Tools Referenced:** Frida · Burp Suite · apktool · jadx · adb
