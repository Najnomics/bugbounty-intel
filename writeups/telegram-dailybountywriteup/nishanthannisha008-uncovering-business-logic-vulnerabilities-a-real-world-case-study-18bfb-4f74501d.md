# Uncovering Business Logic Vulnerabilities

- **Source URL:** https://medium.com/@nishanthannisha008/uncovering-business-logic-vulnerabilities-a-real-world-case-study-18bfbdae46b3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905221044/https://medium.com/@nishanthannisha008/uncovering-business-logic-vulnerabilities-a-real-world-case-study-18bfbdae46b3
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9828 (id 9828)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Uncovering Business Logic Vulnerabilities: A Real-World Case Study

When I was purchasing a product on a platform (I won’t disclose the name, so let’s just call it “[example.com](http://example.com)”), I suddenly had a thought: *“Why don’t I test this in my own style?”*

Immediately, I set up Burp Suite to capture the website’s requests and responses.

What I did was simple — I modified the price of the product in the request and sent it to the website.

However, it didn’t work — nothing changed on the website. This made me question whether this was an actual security check or just a random idea I had. So, I began researching the scenario. Eventually, I found the answer to my question — yes, this is known as a **Business Logic Vulnerability**.

That’s when I realized I had a name for my research.

### **What is Business Logic Vulnerability ?**

A **Business Logic Vulnerability (BLV)** in web security arises when an application does not properly enforce the intended rules and workflows that govern how users interact with the system. These vulnerabilities are not typically the result of coding bugs or technical flaws like SQL injection or cross-site scripting, but rather stem from flaws in the design or implementation of the application’s logic. Essentially, attackers exploit the application’s features in ways that developers did not anticipate, leading to unauthorized actions or access.

Detecting business logic vulnerabilities is challenging because they often require a deep understanding of the application’s workflow and expected behavior. Automated tools can rarely identify them effectively, so manual testing, threat modeling, and use-case-based analysis are crucial. Developers and testers need to think like users — and abusers — to identify unexpected ways in which legitimate functionality can be turned into an attack vector. Proper validation, consistent enforcement of rules on the server side, and thorough security reviews are key defenses against these subtle yet dangerous vulnerabilities.

**Name of the vulnerability** : Business Logic Errors

**CWE-ID** : CWE-840

**Reference** : [https://cwe.mitre.org/data/definitions/840.html](https://cwe.mitre.org/data/definitions/840.html)


### Example:

A common example of a business logic vulnerability can be found in e-commerce platforms that offer promotional discounts. Suppose an online store provides a 50% discount coupon — `SAVE50`—that is intended to be used only once by each new user on their first purchase. The business rule is straightforward: the coupon should only be applied to the first order placed by a unique customer.

However, due to improper enforcement of this rule on the server side, an attacker can easily exploit the system. The application might only check whether the user account using the coupon is new, without validating other important factors such as device fingerprinting, payment method history, or IP address. As a result, an attacker could repeatedly create multiple fake accounts using different email addresses and apply the same `SAVE50` coupon with each new account. This allows them to gain repeated discounts on their purchases, even though the coupon was meant for one-time use only.

The vulnerability lies in the fact that the application trusts the user’s input and account status without sufficient backend validation. It fails to enforce the business logic that should limit the discount to a single unique user. This kind of flaw isn’t a technical bug in the traditional sense, but a failure to implement and enforce key business rules, which can lead to significant revenue loss and abuse.

Now, let’s dive into the practical experience of the vulnerability found on the website. For reference, I used a PortSwigger lab.

Login as a user with a username and password. The account has a credit balance of 99.47. My task is to purchase the “Lightweight ‘l33t’ Leather Jacket,” but the product costs more than the available account credit.

So, the task begins. Now, we are going to think like a hunter (or hacker).

I added the “Lightweight ‘l33t’ Leather Jacket” to the cart for purchase.

On the cart page, the final amount for the product is “1337.00,” but the store credit is only “99.87.” When I click “Place Order,” it shows the message: “Not enough store credit for this purchase.”

I captured the request for the “**Add to Cart**” function using Burp Suite to understand the flow of the cart and product purchase process.

After that, I used the intercept feature to monitor all incoming and outgoing requests and observe the behavior of the website.

I captured the `/cart` request using the interceptor and manipulated the product price directly within the request.

The manipulated response was reflected in the browser, showing the modified price of the product.

So what’s next? Just place the order and watch the magic happen on the website.

The original price of the product is 1337.00, but I altered it to 0.13. This change was successful due to improper validation on the server side.

### Securing Applications from Business Logic Issues

**Validate Everything on the Server**

- Don’t trust data from the client (like price or quantity). Always check and enforce these values on the server side.

**Enforce Business Rules in Code**

Make sure the backend strictly follows business rules. For example:

- Prices should come from the database.
- Discounts only apply if conditions are met.
- Order totals should be calculated on the server.

**Use Role-Based Access Control**

- Only let authorized users do sensitive actions, like changing prices or applying discounts.

**Monitor for Suspicious Activity**

- Watch out for unusual actions like odd prices or weird requests and use logs to detect possible attacks.
