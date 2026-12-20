# Business Logic Flaw

- **Source URL:** https://medium.com/@0298muneezabadar/business-logic-flaw-price-manipulation-in-buggy-buy-62b050eea93b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251025132342/https://medium.com/@0298muneezabadar/business-logic-flaw-price-manipulation-in-buggy-buy-62b050eea93b
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10380 (id 10380)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Business Logic Flaw: Price Manipulation in buggy buy

Business Logic Flaw occurs when attacker manipulates the logic of an application to achieve the unauthorize action. These flaws take place due tihe weak or missing validation on the backend, allowing attacker to perform unauthorized activities.

To understand Business Logic Flaw more clearly we will perform testing on Buggy Bug.

Buggy Buy is a purposely vulnerable e-commerce platform that simulates real-world scenarios for security testing.

*Requirements:*

- Buggy Buy: [https://vulnerable-web-application-jecw.vercel.app/login](https://vulnerable-web-application-jecw.vercel.app/login)
- Burp Suite.

**Step # 1: Choose Item**

- Navigate to Product page.
- Choose a Product.
- Add the product to the cart.

**Step # 2: Checkout**

- Go to the cart.
- Click proceed to checkout.

**Step # 3: Shipping**

- Fill out the shipping details.
- Then continue to confirm order.

**Step # 4: Start Burp Suite and Enable Intercept**

- Open Burp Suite and go to the Proxy tab.
- Make sure Intercept is ON.
- Click Place Order.
- You’ll see the captured request on Burp Suit.

**Step # 5: Price Manipulation**

- In a request, replace totalPrice value.

- Forward the request.

The price has been successfully manipulated !

**Impact**

- Unauthorized access or privileges
- Financial loss
- Data integrity issues
- Trust damage

**Mitigation**

- Enforce strict server-side validation of all business rules.
- Use proper authorization checks for each action.
- Monitor and log suspicious flows or anomalies.

**Conclusion:**

A business logic flaw in the Buggy Buy app makes it possible to manipulate prices at checkout. An attacker can buy goods at a lower price by using Burp Suite to intercept and change the totalPrice parameter. This problem arises because pricing data is not properly validated on the server side; instead, user-submitted numbers are used. Financial loss, inconsistent data, and harm to one’s reputation might result from its use. Strict control over crucial parameters and prompt backend validation are necessary to stop this kind of misuse.

This post is for educational purposes only. All testing was performed in a legal, controlled environment.


**WEB APPLICATION PENETRATION TESTING:**
