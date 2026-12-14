# Environment Cross-Trust

- **Source URL:** https://medium.com/@0xpedrop/environment-cross-trust-leveraging-staging-apis-to-buy-for-0-00-cb257e2bb605?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260424212238/https://medium.com/@0xpedrop/environment-cross-trust-leveraging-staging-apis-to-buy-for-0-00-cb257e2bb605
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13373 (id 13373)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Environment Cross-Trust: Leveraging Staging APIs to “Buy” for $0.00

Many bug hunters are afraid to delve into the scope of famous companies, thinking it’s the most complex system they’ve ever seen. Based on my experience, I can say: “Everyone makes mistakes, even large companies.”

Often, the security of an elite application is compromised not by a flaw in its own code, but by a forgotten ‘bridge’ to the development environment.

During my reconnaissance at a confidential company, which I will refer to as “Redacted,” I discovered a silent leak in the requests made in the browser by the main application, opening the doors to the company’s internal catalog.

## Phase 1: The Initial Leak (Recon)

It all started with analyzing the frontend traffic. I noticed that while browsing the main website, the browser was making asynchronous requests to a Shopify development subdomain 

(redacted-dev.myshopify.com).

Upon inspecting the headers, I found the culprit: a valid and exposed X-Shopify-Storefront-Access-Token. Here, the fun was just beginning.

**Staging/Dev Endpoint:**

```
POST /api/2025–01/graphql.json HTTP/2 
Host: redacted-dev.myshopify.com 
X-Shopify-Storefront-Access-Token: token_value 
Content-Type: application/json 
{"query":"{ shop { name } }"}
```
## Phase 2: Introspection and Information Disclosure

With the token in hand, the next step was to test the security of the GraphQL API. Introspection was enabled, which allowed me to map the entire internal schema of the store.

In addition to mapping the types, I ran queries on the catalog and discovered information that should never have been public:

- **Unreleased Products:** Technical details of a specific hardware item, tagged with coming\_soon.
- **Developer Notes:** Internal instructions regarding inventory, citing specific employees (e.g., “REACH OUT TO REDACTED CUSTOMER”).

## Phase 3: Exploiting the Business Logic Flaw (Free Subscription)

This is where the architectural flaw becomes critical. In the development environment, it’s common to find subscriptions and services with debug pricing set to $0.00.

The critical business logic flaw lay in the fact that the production checkout engine relied on cart objects created via the development API.

### The Step-by-Step Guide to Exploration:

1. **Creating the Cart in DEV:** I used the cartCreate mutation on the development endpoint to initialize a cart ID.

`{"query":"mutation { cartCreate(input: {lines: []}) { cart { id checkoutUrl } } }"}`
2\. **Free Item Injection:** I added the redacted Plus subscription to the cart using its development merchandiseId, where the price was $0.00.

`{  "query": "mutation { cartLinesAdd(cartId: \"[MY_CART_ID]\", lines: [{merchandiseId: \"gid://shopify/ProductVariant/id\", quantity: 1}]) { cart { checkoutUrl cost { totalAmount { amount } } } } }"}`
3\. **The Bridge to Production:** The development API generated a checkoutUrl.

When I accessed that URL, the production checkout system took over. Since the total value was $0.00, the system **ignored the need for a payment gateway** (Credit Card or PayPal) and allowed the order to be finalized with just a billing address.

## Workflow

- (CheckoutProposal) You submit the Final Proposal. The server accepts the price of $0.00 and confirms that there are no validation errors.
- (SubmitForCompletion): You give the “Execute” command. The server processes the sale.
- (PollForReceipt): The server delivers the receipt with the order ID (id).

## Impact and Results

The result was the confirmation of order #redacted guaranteeing months of premium service at no cost. This proves that the backend was honoring the debug environment pricing in a production context.

### Lessons for Developers:

- **Environment Isolation:** Production frontends should never point to development instances.
- **Server-Side Validation:** The final price must always be revalidated on the backend against the official production database before checkout is completed.

The report was sent to the HackerOne team, who validated the vulnerability. Ultimately, the report was marked as a duplicate because someone else had submitted it before me.


Getting a ‘Duplicate’ on a critical bug is part of the game. It proves your methodology is aligned with the best in the world. The real prize here wasn’t the bounty, but the deep understanding of how a billion-dollar company’s payment architecture can crumble through a single misplaced token.

I hope you find my content useful.

Keep Hacking 🏴☠️
