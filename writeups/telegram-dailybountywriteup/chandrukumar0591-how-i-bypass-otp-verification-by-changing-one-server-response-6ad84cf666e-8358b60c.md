# How I Bypass OTP Verification by Changing One Server Response

- **Source URL:** https://medium.com/@chandrukumar0591/how-i-bypass-otp-verification-by-changing-one-server-response-6ad84cf666e2
- **Fetched from:** https://medium.com/feed/@chandrukumar0591
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Dec 5, 2026 · @chandru

### Introduction

One-time passwords (OTPs) are meant to prove that someone owns a phone number or email address. Apps use them for login, sign-up and password reset. The security of that check depends entirely on where it is enforced.

This write-up explains a common weakness I look for as a tester: **OTP verification that is trusted on the client side instead of the server**. When an app decides whether the OTP was correct based on what the response says, rather than re-checking it on the server, the protection can fail. It is a form of **broken authentication** and is often rated Critical. My goal here is to explain why it happens and, more importantly, how to build the flow so it can’t.

### How the flow should work, and where it breaks

In a secure OTP flow, the server is the only place that decides whether the code is right:

1. The user requests an OTP. The server generates it, stores it against the user’s session, and sends it to their phone or email.
2. The user submits the code. The server compares it to the stored value, checks it hasn’t expired, and marks the session as verified only on a match.
3. Any later step (resetting the password, logging in) checks that the session was actually verified on the server before continuing.

The flow breaks when step 2 or step 3 is missing on the server and the app leans on the client instead. Common patterns I check for:

- The server returns a simple success: true/false, and the **frontend** decides whether to move to the next screen.
- The next step (for example the password-reset endpoint) never confirms that OTP verification actually passed.
- The real OTP value is sent back inside the response.
- There is no limit on the number of attempts, and no expiry, so codes can be guessed.

In all of these, the check that matters is happening somewhere the user can influence, which is the core mistake.

### How I test for it (safely, in a lab)

I only test this on applications I am authorized to test, or on practice labs. The write-up screenshots below all come from **PortSwigger’s free Web Security Academy** .

My approach at a high level:

1. **Map the flow.** Walk through the OTP feature normally once, with an intercepting proxy (Burp Suite or OWASP ZAP) recording traffic, so I can see each request and response.
2. **Enter a deliberately wrong code** and note exactly how the app responds, and what the app does next on screen.
3. **Ask one question at each step:** “If I were not honest here, what stops me?” I look at whether the server, not the browser, is the thing enforcing the check.
4. **Test the follow-on endpoint directly.** I check whether the step after OTP (such as the reset endpoint) can be reached without a verified session.
5. **Check the supporting controls:** attempt limits, code expiry, and whether the OTP ever appears in a response.

I deliberately keep the exact exploitation steps out of a public post. The point of the write-up is to show understanding and help defenders, not to hand anyone a ready-made attack.

### Impact, root cause and the fix

**Impact.** When OTP verification is enforced on the client, an attacker who never receives the code can still pass the check. Depending on where the OTP sits, this can mean account takeover through password reset, logging in as another user, or confirming an identity that isn’t theirs. No user interaction is needed, and it affects every account, which is why it is usually rated Critical.

**Root cause.** A security decision is trusted in a place the user controls: the browser, the mobile app or the HTTP response. The server treats the client’s word as proof instead of checking for itself.

**How to fix it:**

- **Verify on the server.** Record OTP verification in the server-side session, and have every following step check that flag. Never let the response alone decide what happens next.
- **Make OTPs single-use and short-lived.** Invalidate the code once used and expire it after a few minutes.
- **Limit attempts.** Lock the flow after a small number of wrong codes to stop guessing.
- **Never return the OTP** in any API response.
- **Bind the OTP to the session and user** that requested it, so it can’t be reused elsewhere.

The one-line summary I give developers: *the client can ask, but only the server may decide.*

### A tester’s checklist

When I review any OTP feature, I run through these questions:

- Is the OTP check enforced on the server, not just the frontend?
- Does the step after OTP confirm a verified session before continuing?
- Is the OTP single-use and does it expire quickly?
- Is there a limit on wrong attempts?
- Does the OTP ever appear in an API response?
- Is the OTP tied to the exact user and session that requested it?

If any answer is “no”, the flow deserves a closer look.

### Closing

OTP bypass bugs come from one idea: trusting the client to enforce a check that only the server should. They are easy to prevent once teams make the server the single source of truth. For anyone learning web security, the free labs on PortSwigger’s Web Security Academy are the best place to practice this safely.

*Thanks for reading. I write about web and API security as I learn. Connect with me on LinkedIn: linkedin.com/in/chandru0509.*
