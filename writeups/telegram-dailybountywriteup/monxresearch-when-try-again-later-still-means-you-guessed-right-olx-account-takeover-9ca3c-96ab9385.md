# When Try Again Later Still Means You Guessed Right

- **Source URL:** https://medium.com/@monxresearch/when-try-again-later-still-means-you-guessed-right-olx-account-takeover-9ca3cb9dbbb4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260616091924/https://medium.com/@monxresearch/when-try-again-later-still-means-you-guessed-right-olx-account-takeover-9ca3cb9dbbb4
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13835 (id 13835)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# When Try Again Later Still Means You Guessed Right: OLX Account Takeover

This case study started with a verification-code flow that looked normal on the surface. After repeated wrong attempts, OLX showed a lockout message that should have ended the attack path. It did not. A rate limit that leaks whether the code was correct is functionally equivalent to no rate limit at all — it just slows the attacker down slightly while still revealing the answer.

The underlying flaw was not the rate limit itself. The rate limit was present. The problem was that the application kept revealing whether each submitted code was correct or incorrect even while the lockout state was active. A rate-limited endpoint that still validates and returns a differential response per guess is not a rate limit — it is a throttled oracle.

## How the Bug Works

OLX uses a four-digit verification code for phone number confirmation during account signup, login verification, and password reset. The lockout behavior is triggered after a configurable number of incorrect attempts. When lockout is active, the page displays a “too many attempts, try again later” banner. The problem is in what the page does not stop doing.

While under lockout, if you submit a wrong code, the page displays both the lockout banner and an invalid-code signal. If you submit the correct code, the page still displays the lockout banner but drops the invalid-code signal. That differential behavior turns the lockout state from an effective rate-limit defense into a transparent oracle: the application is still evaluating every guess and returning a distinct response for correct versus incorrect submissions.

With a four-digit code space of 10,000 combinations and a lockout timer of approximately seven minutes, the full code space fits comfortably within a single lockout window. A Burp Intruder setup with a number-range payload list and a grep match on the word “invalid” is enough to identify the one request where the invalid marker disappears. That request contains the correct code.

## Two Flaws Working Together

The attack requires both flaws to be present simultaneously. The first flaw is the oracle: the application returns differential responses during lockout. The second flaw is code expiry: the verification code remains valid for longer than the lockout period, which means the oracle has time to be useful.

If either flaw were fixed independently, the attack path collapses. A lockout that returns truly uniform responses regardless of code correctness eliminates the signal. A code that expires before the lockout timer ends eliminates the window. OLX had neither protection.

## Why This Is Account Takeover, Not Just a Verification Bypass

The verification flow that contained this bug was not limited to one screen. OLX reused the same code-verification logic across signup, login verification, password reset, and account recovery. That means the oracle is not only useful for bypassing your own account creation step. It is usable for extracting the correct reset code on someone else’s account.

Once the correct reset code is recovered through the oracle, the attacker can submit it on a fresh session outside the lockout window, set a new password, and take over the target account. That is full account takeover, not a minor verification leak.

The impact extended further because OLX did not revoke existing sessions when the account password was changed. An attacker who used this path to gain access could remain logged in to the compromised account even after the legitimate account owner changed the password. That turns account takeover into account takeover with persistence.

## Scope: Middle East Platform Family

The regional OLX properties affected by this behavior shared a common authentication stack. The surrounding evidence from the discovery period points toward a shared platform covering Egypt, Jordan, UAE, Bahrain, Saudi Arabia, Kuwait, Oman, Qatar, and Lebanon. A flaw in the shared verification logic expands scope from one market to a regional platform family. The fact that OLX operated a shared authentication stack across all these properties means a single researcher could confirm the bug’s multi-country reach without needing separate accounts for each market. The vulnerability was not isolated to a single country’s deployment; it was a platform-wide architectural flaw exported to every regional instance.

## Report Outcome

The report was submitted. The security team handling it at the time was not equipped to understand the Burp Intruder-based demonstration, and the disclosure did not produce a timely response or fix. The behavior persisted for roughly two years before disappearing during an OLX platform rebrand.

The lack of a CVE assignment or formal acknowledgment does not change the technical reality of the bug. The oracle behavior, the four-digit code space, the seven-minute lockout window, and the session-persistence failure are all documented and verifiable from the original discovery evidence.

From a defender’s perspective, the correct fix is two independent changes: ensure lockout state returns identical responses for all submission outcomes, removing the oracle entirely; and shorten verification code validity to match or fall below the lockout window duration, removing the exploitation window. The session-revocation gap should also be addressed independently by invalidating all existing sessions when a password change event occurs.
