# How I found a loophole in Google’s region restrictions — and yes, it’s triaged now.

- **Source URL:** https://mfaizananwar.medium.com/how-i-found-a-loophole-in-googles-region-restrictions-and-yes-it-s-triaged-now-3cd5dc76e15a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905104953/https://mfaizananwar.medium.com/how-i-found-a-loophole-in-googles-region-restrictions-and-yes-it-s-triaged-now-3cd5dc76e15a
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10268 (id 10268)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I found a loophole in Google’s region restrictions — and yes, it’s triaged now.

*A deep dive into bypassing regional restrictions — and why bug hunting keeps tech giants on their toes.*

Hey fellow hackers and curious minds! 👋

I recently stumbled upon something *juicy* while testing Google’s student offer page. No fancy zero-days here — just good old geo-restriction logic gone wrong. Google triaged it as abuse risk, but the exploit chain was too clean not to share. Let’s break it down.

**The Hunt: Spotting the Weakness**


I was poking around on Kali, sniffing out Google’s AI Student Offer page. It’s supposed to be U.S.-only, but I’m outside the U.S., so I got the classic “Offer not available in your country”. That got me thinking: *What if I fake my location?* Time to fire up a VPN and see what breaks.

**The Vulnerability**


Google’s `domain.google.com/join/ai-student` page had two flaws:

1. Geo-restriction bypass able via VPN (common, but not the real issue).
2. Account-based entitlement checks failing — some accounts got the offer *even when they shouldn’t*.

**The Exploit: Step-by-Step Breakdown**


### Step 1 — Start from My Real Location

*Location: Outside the United States*

I began by opening a fresh browser session, logged out of all Google accounts. Accessing the offer page:

`https://domain.google.com/join/ai/student`
### Step 2 — Attempt Access Again (Same Region)

Still without VPN, I tried again just to be sure — same result.

`curl -I https://domain.google.com/join/ai/student`
**Output:** `HTTP/2 403 Forbidden`

### Step 3 — Mask Location with U.S. VPN

Time to switch gears.

`nordvpn connect United_States`
Verified my new IP using:

`curl ipinfo.io`
**Output:**

`"country": "US"`

### Step 4 — Test with Account 1 (US IP Active)

Logged into **Gmail Account 1** after clearing cookies and cache.

`firefox --private-window https://domain.google.com/join/ai/student`
**Result:**

Surprisingly, I still saw the *“Offer not available in your country”* message — even with the VPN active.

### Step 5 — Switch to Test Account 2

1. Signed in with Test Account 1—still blocked. Weird.
2. Switched to Test Account 2, refreshed, and *boom*—the “Get Student Offer” button appeared!
3. Clicked it, completed the OAuth flow, and unlocked Gemini Advance + extra storage. Got a confirmation email, too.
4. **Boom. The “Get Student Offer” button appeared.**

### Step 6 — Activate the Offer

Clicked the button, completed the OAuth process, and got confirmation:

**“You’ve activated Gemini Advanced with extra storage.”**

Then checked the inbox…

**Email subject:** *Your Student Offer is Now Active.*

**Why This Works**


The restriction isn’t **only** based on IP geolocation. It seems there’s some caching or logic failure that:

- Trusts session info from a previous account,
- Or incorrectly resets location checks between multiple accounts in the same browser,
- Or delays re-verifying IP-based access for new sessions.

➡ The key factor: switching between accounts **after** establishing a U.S. VPN session.

**Takeaways for Bug Hunters**


- Don’t assume region logic is just about IP.
- Switch test accounts in the same session — strange things happen.
- Always take screenshots at every step. Visual proof makes your PoC solid.
