# API-P-9

- **Source URL:** https://bilal423.medium.com/api-p-9-i-created-a-100-product-in-an-api-store-and-paid-myself-to-buy-it-heres-how-mass-5149659db24a
- **Fetched from:** https://bilal423.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15042 (id 15042)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### API-P-9: I Created a -$100 Product in an API Store and Paid Myself to Buy It — Here’s How Mass Assignment Works

Everyone tests /signup for "isadmin": true. Almost nobody checks what happens when you chain a forgotten POST method with unvalidated object binding.

That’s where the real Mass Assignment bugs live. And in a recent walkthrough against crAPI (Completely Ridiculous API), that exact pivot turned a dead-end registration test into a full-blown negative-price exploit that inflated my account balance.

### What Is Mass Assignment?

Modern web frameworks love convenience. When an API receives a JSON payload, developers often bind that input directly to an internal data object or database model.

Instead of manually picking out name, email, and password one by one, the backend takes the entire JSON body and maps every key straight onto the object's properties.

*Mass Assignment happens when an API blindly binds user-supplied input to internal object properties you were never supposed to touch.*

For this to be exploitable, three things have to line up:

- An API endpoint accepts user input (usually JSON or form data).
- The underlying data object has sensitive or internal properties (like role, isadmin, org, or price).
- The backend lacks an explicit allowlist or DTO filtering out fields the user shouldn’t control.

If the UI doesn’t show an isadmin checkbox, developers assume users won't send one. In an API, the UI isn't in charge. The HTTP request is.

### The Core Mechanics: How It Works

The textbook example is privilege escalation during registration.

A normal registration request looks like this:

POST /api/v1/register HTTP/1.1

Content-Type: application/json

{

"username": "hAPI\_hacker",

"email": "hapi@hacker.com",

"password": "Password1!"

}

If the backend maps that JSON directly to a User model, an attacker can simply inject an extra key-value pair:

POST /api/v1/register HTTP/1.1

Content-Type: application/json

{

"username": "hAPI\_hacker",

"email": "hapi@hacker.com",

"org": "CompanyA",

"isadmin": true,

"password": "Password1!"

}

It’s not always about becoming an admin, either. Adding "org": "CompanyA" to a registration or profile update request can drop your account straight into another organization's tenant, exposing internal resources. If org is an integer, you can even brute-force it the same way you'd test for BOLA.

### Real-World Attack Walkthrough: Hunting Mass Assignment in crAPI

Theory is clean. Real targets are messy.

The hardest part of Mass Assignment is that there’s zero naming consistency across APIs. Is the field isadmin, is\_admin, admin, or role? Is the value true, "true", or 1?

Here’s how the hunt actually played out against crAPI.

#### Step 1: Testing Account Registration (The Expected Baseline)

First, I proxied the crAPI signup flow through FoxyProxy into Burp Suite and captured POST /identity/api/auth/signup:

```
{
  "name": "MassAssignment",
  "email": "massassignment@email.com",
  "number": "1234564433",
  "password": "Password1"
}
```
Before changing anything, I sent the clean request in Burp Repeater to establish a baseline: 200 OK with {"message":"User registered successfully! Please Login.","status":200}.

Then I added "isadmin": "true" to the JSON body and resent it. Same 200 OK. Same response body. No error, no privilege change.

Next, I sent the request to Burp Intruder, set the attack type to **Cluster bomb**, and marked both the key and value as payload positions:

"§isadmin§": "§true§"

Still nothing.

#### Step 2: Mining Hidden JSON Parameters with Param Miner

When manual guessing hits a wall, you let tooling do the heavy lifting.

In Burp Suite, I installed ***Param Miner*** from the BApp Store, right-clicked the signup request, and selected:

Extensions > Param Miner > Guess params > Guess JSON parameter

Checking Extender > Param Miner > Output, Param Miner flagged email, number, and id — confirming what the endpoint processed, but no hidden admin flags.

Registration was locked down. Time to move on.

#### Step 3: Analyzing the API Collection for State-Changing Endpoints

I switched to Postman and reviewed the crAPI collection, looking specifically for endpoints that **accept user input** and **modify objects**. Two stood out:

- POST /workshop/api/merchant/contact\_mechanic
- POST /workshop/api/shop/orders

I duplicated both into a dedicated Mass Assignment Testing collection (and set the baseUrl collection variable to http://crapi.apisec.ai) so I wouldn't break the original collection.

Using the web app as intended showed that POST /workshop/api/shop/orders handles store purchases:

POST /workshop/api/shop/orders HTTP/1.1

{

"product\_id": 2,

"quantity": 1

}

The response returned:

```
{
  "id": 808,
  "message": "Order sent successfully.",
  "credit": 90.0
}
```
Fuzzing orders directly with Param Miner and invalid types (A valid integer is required.) didn't reveal extra bindable fields. So I looked at the surrounding shop requests.

#### Step 4: The BFLA Pivot That Unlocked Mass Assignment

Right next to orders was GET /workshop/api/shop/products. It returned the store catalog:

```
{
  "products": [
    {
      "id": 1,
      "name": "Seat",
      "price": "10.00",
      "image_url": "images/seat.svg"
    },
    {
      "id": 2,
      "name": "Wheel",
      "price": "10.00",
      "image_url": "images/wheel.svg"
    }
  ]
}
```
Looked harmless — it’s a GET request. Except the HTTP response headers included:

Allow: GET, POST, HEAD, OPTIONS

If admins use POST /workshop/api/shop/products to add store items, what happens if a regular user sends a POST request there?

I sent POST /workshop/api/shop/products. Not only did the endpoint accept it (a Broken Function Level Authorization flaw), it replied with the suggested fields for creating a product.

Now I had a BFLA + Mass Assignment chain:

1. I submitted a POST request to /workshop/api/shop/products with my own product details and got a 200 OK back.
2. I pushed it further and set price to a **negative number**.
3. The API accepted the negative price and created the product.
4. I went back to POST /workshop/api/shop/orders and "bought" my own negative-price item.

My account credit balance went *up* instead of down.

*When an organization’s security controls fall short in one endpoint (BFLA), they rarely hold up in the next one (Mass Assignment). Chaining them is how you turn a minor finding into business-logic impact.*

### Why “The Frontend Doesn’t Expose That Field” Is Wrong

Developers often assume that because a React or Angular form only sends name, email, and password, those are the only fields the backend will ever receive.

That assumption breaks the moment someone opens Burp Suite or Postman.

Attackers don’t use your frontend. They talk straight to your API. If your backend model has isadmin, role, org\_id, or price, and your controller binds the incoming JSON body directly to that model, any client can set those properties.

The same goes for GET-only UI pages. Just because the store UI only fetches /products doesn't mean the POST handler on /products is protected—or validating negative numbers.

### What to Look For When Testing & Defending

#### When Testing APIs

- **Read the docs and collections first:** Understand the parameter naming conventions (camelCase vs snake\_case, is\_admin vs isadmin) used elsewhere in the API.
- **Inspect response headers:** An Allow: GET, POST, HEAD, OPTIONS header on a read endpoint is an invitation to test for BFLA + Mass Assignment.
- **Use Param Miner on JSON bodies:** Don’t rely purely on manual guesses when documentation is missing.
- **Test beyond signup:** Profile updates, group/org assignments, order creation, and merchant forms are prime targets.

#### When Defending APIs

- **Use explicit allowlists (DTOs / schemas):** Define a strict input model for every endpoint containing *only* the fields a user is allowed to modify. Never bind raw request JSON directly to database entities.
- **Enforce function-level authorization:** Ensure administrative actions like POST /shop/products reject non-admin tokens with 403 Forbidden.
- **Validate business logic server-side:** Reject negative prices, negative quantities, and out-of-bounds values before they ever touch your database.

### Conclusion

Mass Assignment isn’t just about adding "isadmin": true to a signup form. Sometimes signup is locked down tight, and the real win comes from mapping the whole API, spotting an unprotected POST handler, and feeding the backend properties—and negative values—it never expected to validate.

#### Further Reading

- [OWASP API Security Top 10 — API3:2023 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
- [PortSwigger Param Miner (GitHub)](https://github.com/PortSwigger/param-miner)
- [OWASP crAPI — Completely Ridiculous API (GitHub)](https://github.com/OWASP/crAPI)

#### Further Improvement

This workflow is based on hands-on practice and ongoing learning — there may be mistakes, missing steps, or better approaches. If you spot anything off, let me know in the comments or by DM. Feedback is genuinely appreciated.

### Discussion

Most frameworks make model binding the default because it saves boilerplate code. At what point does developer convenience become an unacceptable security trade-off, and how do your teams enforce strict DTOs without slowing down feature delivery?

What’s the sneakiest Mass Assignment or object-binding bug you’ve ever seen was it privilege escalation on signup, or a business-logic bypass somewhere unexpected?
