# Payment Bypass Guide for Bug Bounty | 69 case studies

- **Source URL:** https://medium.com/@illoyscizceneghposter/payment-bypass-guide-for-bug-bounty-69-case-studies-15379b4f76fa?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241221071836/https://medium.com/@illoyscizceneghposter/payment-bypass-guide-for-bug-bounty-69-case-studies-15379b4f76fa?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8243 (id 8243)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Payment Bypass Guide for Bug Bounty | 69 case studies

I have been reluctant to test access control issues associated with payments and transactions. They often involve third-party services, messy and incoherent endpoints, and require money to test (which you may not get any bounty for). However, I later realized that all these factors make it an excellent target:

- Third-party service integrations are often prone to bugs.
- Messy and incoherent endpoints are difficult to include in test suites, increasing the chances of bugs.
- Functionality behind a paywall reduces competition from other hackers, making it likely less hardened.

Therefore, I dug up 69 access control bugs specifically related to payment bypasses and analyzed them to answer the following questions:

- What are the most commonly used techniques in payment bypass?
- Are there any techniques specific to (or significantly more effective for) hacking payment functionalities compared to other broken access controls?

# Client side enforcement of Server side security

17 out of 69 reports involve this attack method.

Some servers directly trust tampered price tags or discount parameters from the client, as seen in [this report from Zomato](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/1408782). The attacker could pay an arbitrary amount for an order, and the server does not cross-check the amount paid against the amount the order requires. This leads to arbitrary funds being added to their Zomato wallets. Another example is [this report from Upserve](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/361960), where the attacker could add an arbitrary number of sides or modifiers to their restaurant orders, bypassing limits that should be enforced.

Sometimes, the attack doesn’t directly target the quantity or price of the product but instead exploits other order-related properties. For example, [this vulnerability from Reddit](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/1213765) allows attackers to create an order for a lower-priced item, keep the order ID, and then swap the ID for a higher-priced item. Since the server lacks proper validation, the attacker can purchase the higher-priced item at a discounted rate.

A more amusing case occurs when the server enforces access control only through the UI. For example, [in this report from Curve](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/672487), a non-premium account had an upper limit of three retailers eligible for earning “Curve Cash,” and the UI disabled the option after three retailers were added. However, the attacker could simply send the same request again to add more retailers. The reporter even discovered which client-side value to modify to conveniently “re-enable” the UI.

Another example of UI-enforced security involves hiding certain paid functionalities on the client side. In [this report from Logitech](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/1070510), the attacker noticed that a preference request returned the following responses:

```
{"is_active": false, 
"is_pending": false, 
"is_past_due": false, 
"is_canceled": false, 
"is_pro": false, 
.. etc.}
```
And by changing some booleans to true, the javascript enables the premium functionalities for the attacker.

## Attack Advice

- Change every payment, order, or related parameters to see if the server respect them
- Pay attention to see if any request is fetching premium/subscription status from the server, tampering with this value could leads to free access to paid features. Even if they are not paid features, they sometimes unlock new scope for features used in A/B testing.

# Coupon Generation

10 out of 69 reports used this technique. This is a unique attack surface not present in other access controls.

Company events, new account bonuses, or friend-invite functionalities often distribute coupons. Sometimes, attackers may find loopholes in the business logic to exploit these functionalities for “infinite coupons,” effectively bypassing any payment requirements.

For example, [in this report from Starbucks](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/682617), the attacker discovered a subdomain responsible for allocating rewards. By registering an account for free and resetting its password, the system automatically generated a virtual Swiss Starbucks card that could be used to top up.

The “coupon” we refer to here is not strictly limited to the traditional definition of the word. Essentially, any functionality that provides people with free or discounted access can be considered a coupon. For example, [in this report from Automattic](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/951230), the attacker discovered that the gifting endpoint was different from the normal purchase endpoint and did not require a valid credit card on file. They exploited this by setting up two accounts: one account without a valid payment method, which went into deficit by gifting subscriptions to the other account. The second account could then use the gifted subscription without any issues.

Brute-forcing also seems like a popular way to get coupons, seen in [several reports](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/125200)[from Uber](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/125505), and [Starbucks](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/198494). However, most of these reports are older, back in the 2016 \~ 2019 days. Therefore I won’t elaborate too much.

## Attack Advice

- Conduct recon to search for any obscure endpoints involving gifts, coupons, redeeming, collaboration events with other companies (that often results in discounts). Then, play around to see what are the limitations on coupon generation and if a bypass is possible.
- Conduct recon to check for any endpoints involving gifts and coupons that lack rate limits or have weak entropy for the coupon id.

# Numerical Error

10 out of 69 reports used this technique. This is a unique attack surface not present in other access controls.

Any time the set of numbers doesn’t make sense for the specified parameter, but the server accepts it anyway, it opens the door to numerical errors. For example, the “quantity” of iPads should never be negative and should always be an integer.

Several issues arise when servers accept decimal “quantities” for an order and round them internally. For instance, [in this report from Zomato](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/403783), the attacker could purchase a product by submitting a quantity of 0.6, which the server rounded to 1. However, the price was still calculated as 0.6 times the unit price, resulting in a 40% discount on every order. Similarly, [this report from Krisp](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/1446090) highlights a case where the server disagreed on how to round decimal seat numbers in a subscription plan compare to computation of the final price, allowing a small discount.

If not rejected by the server, negative quantities can often result in servers calculating a negative price, thus reducing the actual total price or giving the item for free, as seen in [Upserve — OLO Total price manipulation using negative quantities](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/364843) and [Enter — negative Values for “Buy fee” and “Sell Fee”](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/74147)

Potential issues regarding internal storage of the number also matter. For example, numbers that are too large may cause overflow as seen in [this report from Glovo](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/1562515). Decimals that are too small may cause numerical instability as seen in [this report from bitaccess](https://web.archive.org/web/20241221071836/https://hackerone.com/reports/144526)

## Attack Advice

Have a list of naughty numbers to attempt on sensitive integer fields, such as:

- Numbers on the edge of 32, 16, 8 bit limit
- Decimals
- Numbers very close to zero
- Negative numbers
- Numbers in different representation, such as hex or scientific notation

# Honorable Mentions

## IDOR

10 out of 69 reports used this technique. However, IDORs are so common and probably isn’t worth discussing here. There are approximately as much beginner tutorials talking about IDORs than the atoms in the universe.

## Race Conditions

9 out of 69 reports used this technique. However, there isn’t anything specific to payment functionalities worth discussing. Most of them are related to redeeming coupons (for example, redeeming one coupon 8 times in a short timeframe), I wonder why redeeming coupons is often an asynchronous operation?

# Summary Statistics

Some summary statistics of the Severity rating based on CVSS provided in reports. Issues missing severity are not counted, unless I felt comfortable in assessing it from the published report.
