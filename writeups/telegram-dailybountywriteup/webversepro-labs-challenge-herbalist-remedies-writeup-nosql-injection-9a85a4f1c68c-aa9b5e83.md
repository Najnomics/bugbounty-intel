# WebVersePro Labs — Challenge

- **Source URL:** https://zor0ark.medium.com/webversepro-labs-challenge-herbalist-remedies-writeup-nosql-injection-9a85a4f1c68c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260519144426/https://zor0ark.medium.com/webversepro-labs-challenge-herbalist-remedies-writeup-nosql-injection-9a85a4f1c68c?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13376 (id 13376)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# WebVersePro Labs — Challenge: Herbalist Remedies Writeup (NoSQL Injection)

**OBJECTIVE**: Bypass the authentication mechanism of a MongoDB-backed web application by exploiting a NoSQL Injection (NoSQLi) vulnerability, hijack the administrator session, and retrieve flag.

**VULNERABILITY**: **NoSQL Authentication Bypass (CWE-943)** — Improper Neutralization of Special Elements in Data Query Logic. The application accepts raw JSON input from the client and passes it directly into a backend database query without type validation, allowing attackers to inject query operators.


### Challenge Scenario

*Herbalist Remedies has been quietly selling single-origin tinctures online for a decade. The login form was written long before anyone on the team had heard the phrase “NoSQL injection.” The admin account still uses a password nobody remembers — not that it matters.*

### Challenge Objective

Herbalist Remedies — an herbal-blend catalog — trusts its login form to compare MongoDB query objects. Slip an operator in and see who else is home.


## Initial Discovery

I started by investigating the web application’s authentication endpoint at `/login`. Using Burp Suite's embedded Chromium browser, I intercepted a standard login attempt. The request body revealed that the application accepts credentials as a JSON object:

Since the challenge explicitly hinted at MongoDB query objects, I knew the backend was likely parsing this JSON directly. In MongoDB, data is queried using BSON (Binary JSON), meaning we can inject MongoDB operators like `$ne` (Not Equal) instead of standard strings.

I modified the intercepted POST request to replace the string values with objects containing the `$ne` operator:

The server responded with a `302 Found` redirecting to `/account` and issued a `connect.sid` cookie, confirming the NoSQL injection successfully bypassed the credential check!

## Hitting a Wall

**Forgetting HTTP is Stateless**

My immediate reaction was to follow the redirection directly in Burp Repeater. However, the server kicked me right back to the `/login` page.

I realized that because I was doing this manually in Repeater, Burp didn’t automatically append the newly generated `connect.sid` cookie to my subsequent `GET /account` request. Without the cookie, the server had no idea I had just authenticated.

**The “First Match” Problem**

Once I manually attached the session cookie to my `GET /account` request, I successfully loaded the dashboard—but I wasn't the admin.

`Cookie: connect.sid=s%3AU6zt7JWkHjBIi9Fpl4VuZz4zkYafWr-W.Fwfk8ey6ED5%2F1ToZP6zXF8Kd57rM%2FOveL6AOsw84iS0`
I’ve added this cookie I get from injecting the first payload, send the request and got authenticated as ‘iris’:

My payload (`"$ne": "nobody"`) essentially told the database: *"Log me into the first account you find where the email and password are not 'nobody'."* MongoDB dutifully returned the very first document in its collection, which belonged to a standard customer named Iris Lyngstad.

To fix this, I updated my payload to exclude Iris:

`{"email": {"$ne": "iris@herbalist.local"}}`

Unfortunately, I hit another wall. The database just moved to the *second* user in the collection: Rowan Alder, another standard customer.

## The Workaround

Instead of playing whack-a-mole with the `$ne` operator, I used the `$nin` (Not In) array operator to exclude all the low-privileged users I had discovered so far.

This forced the database to skip the standard customers. I grabbed the new `connect.sid` cookie from the response, attached it to my `GET /account` request, and successfully accessed the "Root Herbalist" account with `admin` privileges!

To interact with the page and retrieve the flag, I needed this session in my browser. I opened the Developer Tools in Chromium, navigated to the **Application > Cookies** tab, and manually injected the admin’s `connect.sid` value.

After refreshing the page, I was logged in as the admin, allowing me to view the master record and capture the flag.

## My Technical Takeaways

**Why the payload works (Code Vulnerability Analysis)**

Modern web frameworks (like Express.js) often use middleware like `express.json()` to parse incoming requests. When a user sends JSON, the middleware parses it into a JavaScript object.

If the backend uses an ORM/ODM like Mongoose to query MongoDB, the vulnerable code likely looks something like this:

```
// VULNERABLE CODE
app.post('/login', async (req, res) => {
    // req.body is exactly what the user sent
    const { email, password } = req.body; 
    // Mongoose interprets objects directly. 
    // If email is { "$ne": "nobody" }, the query becomes:
    // User.findOne({ email: { $ne: 'nobody' }, password: { $ne: 'nobody' } })
    const user = await User.findOne({ email: email, password: password });
    if (user) {
        req.session.userId = user._id; // Authentication bypassed!
        res.redirect('/account');
    } else {
        res.redirect('/login?err=Invalid+credentials');
    }
});
```
Because the developer assumed `email` and `password` would always be strings, they passed the raw `req.body` properties directly into `Model.findOne()`. MongoDB happily processed the injected `$ne` objects as valid query logic.

**The Vulnerability (Why this happened)**

The root cause is a **lack of input type validation**. The application failed to ensure that the data types provided by the client matched the expected data types (strings) before interacting with the database.

**How would I patch it**

To patch this, we must enforce strict type casting. We can do this by explicitly converting the user input to strings before passing them to the database query. If an attacker sends an object like `{"$ne": ""}`, forcing it to a string will convert it to `"[object Object]"`, which will simply fail to match any legitimate password in the database.

```
// PATCHED CODE
app.post('/login', async (req, res) => {
    // Explicitly cast inputs to strings to neutralize objects
    const email = String(req.body.email); 
    const password = String(req.body.password); 
    // Now, if an object is sent, it searches for the literal string "[object Object]"
    const user = await User.findOne({ email: email, password: password });
    if (user) {
        req.session.userId = user._id;
        res.redirect('/account');
    } else {
        res.redirect('/login?err=Invalid+credentials');
    }
});
```
Alternatively, utilizing validation libraries (like Joi or express-validator) to ensure `req.body.email` and `req.body.password` are strictly strings before the controller logic even executes is a robust defense-in-depth strategy.
