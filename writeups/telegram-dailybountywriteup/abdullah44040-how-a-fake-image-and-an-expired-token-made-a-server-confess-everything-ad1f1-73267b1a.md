# How a Fake Image and an Expired Token Made a Server Confess Everything

- **Source URL:** https://medium.com/@abdullah44040/how-a-fake-image-and-an-expired-token-made-a-server-confess-everything-ad1f169b1f70?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260423205526/https://medium.com/@abdullah44040/how-a-fake-image-and-an-expired-token-made-a-server-confess-everything-ad1f169b1f70
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13364 (id 13364)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How a Fake Image and an Expired Token Made a Server Confess Everything

During a recent assessment of a mobile application’s backend API, I triggered a **verbose error response** from a profile image upload endpoint that disclosed far more than it should have. The finding required no exploit chain, no injection, no tooling beyond **Burp Suite** and patience. Just two intentionally malformed inputs sent in the same request

## The Endpoint

The application allowed authenticated users to update their profile picture via a standard `PUT` endpoint. The request required two things: a valid **Bearer token** in the `Authorization` header, and the **image binary** in a `multipart/form-data` payload.

```
PUT /api/v1/user/profile/avatar
Authorization: Bearer <session_token>
Content-Type: multipart/form-data; boundary=----FormBoundary
```
------FormBoundary

Content-Disposition: form-data; name="photo"; filename="avatar.jpg"

Content-Type: image/jpeg\<binary JPEG data>

------FormBoundary--

Two distinct input surfaces. Two distinct validation layers. I wanted to see what happened when both layers failed simultaneously.

## Testing Each Failure in Isolation

## Valid Token, Fake Image

I replaced the JPEG binary with a plain text string — `not_a_real_image` — while keeping the `Content-Type: image/jpeg` header intact. The server responded cleanly:

```
{
  "error": "Invalid image format",
  "code": "VALIDATION_ERROR"
}
```
`422 Unprocessable Entity`. Proper input validation — the backend was checking magic bytes rather than trusting the declared content type. Nothing leaked.

## Expired Token, Valid Image

I let my session token expire naturally (waited out its TTL) and resent the request with a legitimate JPEG. Clean rejection:

```
{
  "error": "Token expired",
  "code": "AUTH_EXPIRED"
}
```
`401 Unauthorized`. The auth middleware caught the expired token and rejected the request before it ever reached the upload controller. Standard behavior.

Both failure cases handled correctly in isolation.

## The Compound Failure

I combined both conditions: the **expired token** and the **fake image data** in the same request. The expected response was either the `401` or the `422` — whichever validation layer executed first.

Instead: **500 Internal Server Error**

And not a generic 500. The application returned a full **Symfony-style exception page** — the kind you see in Laravel/Lumen debug mode — with a complete stack trace, internal file paths, and critically, **hardcoded secrets passed as function arguments**.

The error page rendered in the browser with the signature red *“Whoops, looks like something went wrong”* header, followed by a `GuzzleHttp\Exception\ClientException` trace that told the full story of what happened server-side.

## What the Stack Trace Revealed

Reading the trace top-to-bottom, the execution flow was clear:

**1.** The `ValidToken` middleware at `ValidToken.php line 22` received the request and passed it through to the controller despite the expired token — suggesting it either deferred validation to a downstream service or had a permissive pass-through for certain routes.

**2.** `ProfileController->uploadAvatar()` at line 619 invoked `BackendApiController->validateSession()` — a separate internal method that attempted to validate the session against an external backend service.

**3.** The `BackendApiController` at line 220 made an outbound `POST` request via GuzzleHttp to an **internal authentication API** at `https://[REDACTED]/internal/v1/auth/validate`. This is a server-to-server call used to verify a client's session before processing sensitive operations.

**4.** The auth service rejected the session — it was expired — and returned a `400 Bad Request` with `"error":"SessionExpired"`. This is the point where the application should have caught the Guzzle exception, returned a clean `401` to the client, and moved on.

Instead, the **unhandled ClientException propagated up the entire call stack** and hit the global exception handler, which was configured in **debug mode** — rendering the full trace to the client.

## The Critical Disclosure

The stack trace exposed Guzzle’s `Client->request()` call with its full argument list. Embedded in the arguments, in plaintext, were:

**The Admin API Secret Key** — the `X-SecretKey` header value, which is the **admin-level credential** used for server-to-server API calls to the backend authentication service. This key grants access to privileged server endpoints that can read and write user data, modify account states, grant entitlements, and execute administrative operations — effectively full control over the application's backend.

**The Session Token** — the full session string that was being validated, including the embedded application identifier.

**Internal filesystem paths** — every frame in the trace revealed the deployment path (`/home/deploy/api.[domain].com/`), the application's controller structure (`BackendApiController`, `ProfileController`), the middleware chain (`ValidToken`), and the framework version (Laravel Lumen).

**Application architecture** — the trace made it clear that this was a **Lumen microservice** acting as a proxy between the mobile client and a privileged backend API, with the client’s session token being forwarded for server-side validation using admin credentials. The entire authentication architecture was laid bare in a single response.

## Why This Happened

The root cause was a **missing exception handler** around the Guzzle HTTP call in `BackendApiController->validateSession()`. When the method made the outbound POST to the auth service and received a `400` response, Guzzle threw a `ClientException`. The method had no `try/catch` around this call, so the exception propagated up through the controller, through the Lumen routing pipeline, and ultimately to the **Whoops error handler** — which was left in debug mode in production.

The compound input condition (expired token + invalid image) was necessary to reach this code path because of the order of operations: the middleware passed the request through, the controller began processing the upload, and as part of that processing it attempted to validate the session — only then discovering the token was invalid. In the normal expired-token scenario (valid image), the validation likely succeeded through a different path or was caught earlier.

## Impact

The disclosed **Admin API Secret Key** (`X-SecretKey`) is the most critical finding. With this key, an attacker could directly call any privileged server API endpoint — user data retrieval, account modification, entitlement grants, administrative actions — without any further authentication. This represents **full administrative access** to the application's backend services.

## Takeaway

Test compound failures. Every security assessment tests invalid tokens and invalid uploads individually — and both will return clean, well-handled errors. The vulnerability only surfaces when multiple validation layers fail simultaneously, because that’s the state nobody wrote exception handling for. Build a **failure matrix** across every input surface and observe what happens when the application has to handle two problems at once. The error handling for edge cases is almost always where the application starts revealing its internals.
