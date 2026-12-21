# Price Tampering in WooCommerce Checkout API (Flutter App)

- **Source URL:** https://medium.com/@youssefhussein212103168/price-tampering-in-woocommerce-checkout-api-flutter-app-2a73cefbea80?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905092610/https://medium.com/@youssefhussein212103168/price-tampering-in-woocommerce-checkout-api-flutter-app-2a73cefbea80
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9809 (id 9809)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Price Tampering in WooCommerce Checkout API (Flutter App)

## 1. Summary

During the penetration test of the Flutter app’s checkout process (in its **testing environment**), we discovered a **critical price manipulation vulnerability**. An authenticated user can intercept the payment initialization request, modify the `invoiceValue` field (e.g., from **153.4 KD** to **0.1 KD**), and receive a legitimate payment link reflecting the tampered amount. This flaw stems from the backend’s trust in client-supplied data and lack of server-side price validation. Left unaddressed, it would allow attackers to pay arbitrarily low amounts for high-value items.

## 2. Affected Components

- **Mobile Front-End:** Flutter app (testing environment)
- **Backend Platform:** WooCommerce
- **Authentication:** Customer must be logged in
- **HTTP Method:** `POST`

## 3. Technical Details

1. **Client-Generated Payload**
The Flutter app, upon user confirmation, sends a JSON payload to payment gateway containing order details.
2. **Lack of Server-Side Verification**
The backend (WooCommerce ) forwards whatever`price` it receives from the Flutter client directly to the payment gateway without recalculating or cross-checking against the server-side cart data. As a result, an attacker can manipulate this field freely.
3. **Replicable via Proxy Tool**
Using Burp Suite on the test environment, we intercepted the`POST /v2/payment/execute` request. By editing the `pricece` to a minimal amount (0.1 KD) and forwarding the request, the API returned a valid payment link for 0.1 KD instead of 153.4 KD.

## 4. Step-by-Step Exploitation

1. **Add Product to Cart in Flutter App**

- Example: User adds an “iTunes American” card (priced at 153.4 KD)

**2.Proceed to Checkout**

- User taps **“تنفيذ الطلب”** (Place Order).
- The Flutter app composes and submits a JSON request to WooCommerce, which subsequently calls payment gateway.

**3.Select Payment Method**

- On the “طريقة الدفع” screen, user selects Apple Pay (or any supported method).

**4.Intercept Payment Initialization Request**

- With Burp Suite configured on the mobile device emulator, capture the outgoing request to [https://apitest.paymentgateway.com/v2/payment/execute](https://apitest.myfatoorah.com/v2/payment/execute)

**5.Manipulate price**

- Edit the intercepted payload, changing:
- `"invoiceValue": 153.4`
- `"invoiceValue": 0.1`
- Forward the modified request via Burp Repeater.

**6.Receive & Use Tampered Payment Link**

- The MyFatoorah API responds with a JSON object containing `"redirectUrl"` pointing to a payment page with **0.1 KD** due.
- Opening this URL in a browser confirms payment is expected for 0.1 KD instead of 153.4 KD.

**7.Complete Payment in Testing Environment**

- Since this is the staging payment page, the transaction completes at the lower value. A real production integration would charge the attacker only the tampered amount

## 5. Impact Assessment

- **Financial Loss:** Attackers can purchase items worth 153.4 KD (or more) for 0.1 KD, causing direct revenue loss.
- **Trust & Reputation:** End users and stakeholders lose confidence if production suffers the same flaw.
- **Compliance Risks:** Failing to validate prices may violate PCI-DSS requirements for secure payment processing.
- **Ease of Exploit:** Low — only requires a proxy (e.g., Burp Suite) and a valid customer account in the testing environment.

## 6. Root Cause Analysis

- **Client-Side Trust:** The WooCommerce staging integration accepts the `invoiceValue` from the Flutter client without independent verification.
- **No Integrity Protection:** Neither HMAC nor server-side signature was used to protect critical fields like total amount.
- **Missing Server-Side Recalculation:** The backend did not re-calculate totals based on cart data stored in the database or session.

## 7. Recommendations

1. **Recalculate Total on Server**

- Before forwarding to payment\_gateway, have the WooCommerce server re-compute the invoice total from the cart’s contents (unit prices × quantities + taxes/fees). Use that value in `invoiceValue`.
- Discard any client-supplied total.

**2.Enforce Backend Validation**

- Reject any payment initialization if the submitted `invoiceValue` does not exactly match the server-calculated total (HTTP 400 or 403).

**3. Implement Cryptographic Signatures**

- Generate an HMAC signature on the order ID and server-calculated amount.
- Include the signature in the payload sent to payment\_gateway.
- Upon return/callback, verify the signature to ensure the request was not tampered with.

**4.Server-to-Server Confirmation**

- After payment completion, cross-check the paid amount returned by payment\_gateway against the server’s expected total.
- If they mismatch, flag the order as fraudulent and halt fulfillment.

## 8. Severity & Risk

Factor Assessment CVSS 3.1 Score (Est.) 9.8 — Critical Authentication Required ✔ (Valid customer account in staging) User Interaction None (attacker automates via proxy tools) Exploit Complexity Low Financial Impact High (loss = legitimate price — tampered price) Remediation Difficulty Medium (requires server-side changes and signing)

Because exploitation is trivial and financial repercussions are immediate, the issue is classified as **critical**.

## 9. Credits

**Contact:** \[www.linkedin.com/in/youssef-hussein-a81704231\]
