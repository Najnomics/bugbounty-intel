# A Duplicate That Still Taught Me Something — Token Leakage to Ad Trackers

- **Source URL:** https://medium.com/@buddhbhargav1105/a-duplicate-that-still-taught-me-something-token-leakage-to-ad-trackers-9e80d0c77052
- **Fetched from:** https://medium.com/feed/@buddhbhargav1105
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15053 (id 15053)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
#### Not every bug bounty report ends in a bounty. Sometimes the real payout is what you learn chasing it, and a decent story to tell afterward. This is one of those.

### 01 The Setup

I was testing a consumer web app — the kind where you book something online and get a confirmation email afterward. That email had the usual “Cancel” and “Modify” buttons, which, when clicked, log you in implicitly via a token baked into the URL. No password, no OTP, just click and you’re in. Great for user experience. Security teams tend to have a different relationship with “great user experience,” and for good reason.

I started proxying everything through Burp out of habit, the way some people check their phone the second they wake up — not because I expected anything, just because that’s the ritual. And rituals pay off sometimes.

FIELD OBSERVATION

Every security researcher has exactly one unbreakable morning routine: coffee, then opening Burp before the brain has fully loaded. In that order. Non-negotiable.

### 02 What I Found

That login-free token wasn’t some short-lived handshake. It was a full JWT, sitting in plain sight in the query string, valid for days. Not fifteen minutes. Days. Enough time to go on a short vacation and come back to a still-valid credential sitting quietly in your browser history, patiently waiting like a houseguest who never got the hint to leave.

And the page that URL landed on was running the standard marketing stack every consumer site seems contractually obligated to install — ad pixels for a couple of major ad networks, firing on page load, dutifully reporting location.href (the full current URL) back home for attribution purposes. Attribution of what, exactly? Normally “user visited page.” In this case, also “here’s a valid multi-day bearer token, enjoy.”

So a token meant to let one specific user cancel or edit one specific booking was being quietly handed to third-party ad infrastructure on every single click. The app wasn’t breached. It just had excellent manners — it told everyone who asked, including machines that only asked because that’s their job.

The app wasn’t breached. It just had excellent manners — it told everyone who asked.

### 03 Proving It Actually Mattered

Finding a token in a tracker’s request body feels good, but “feels good” isn’t a PoC. I needed to show the token alone — no cookies, no session, nothing — was enough to do damage.

So I didn’t reuse the original email link. That would invite the obvious triage response: “well sure, the email link is supposed to work, that’s the feature.” Instead, I went and grabbed the exact copy of the URL sitting inside the captured ad-tracker request, pasted that into a brand-new private browser window with zero cookies, and canceled the booking from there. Different URL instance, same token, zero prior relationship with the account. That’s the difference between “interesting observation” and “here’s your incident.”

I also had a small moment of hope when I noticed the Modify link moved the token into the URL fragment instead of the query string — the part after the #. Fragments aren’t sent to the server, so surely that’s safer, right? I thought maybe the developers had already half-fixed this somewhere else in the app and I’d stumbled onto evidence of a quiet patch.

They had not. The tracker script doesn’t care where in the URL the token lives — it just reads location.href in the browser, fragment included, and ships the whole thing off anyway. The fragment protects you from server logs and Referer headers. It does not protect you from a piece of JavaScript that was never told to be polite.

FIELD OBSERVATION

Putting a secret in the URL fragment to keep it safe is the security equivalent of whispering a password out loud instead of writing it down — technically a different channel, still very much overheard.

### 04 Methodology Notes — The Part Worth Keeping

The specific app doesn’t matter. The pattern does. Here’s what’s reusable from this one, regardless of what you’re testing next:

1. When you find a sensitive action link (password reset, cancel/modify, magic login), don’t just look at the request that delivers it. Watch everything that fires after the page loads. Proxy history, then search for the token string across every request on that page load, not just the first-party ones. Third-party scripts are nosier than you’d expect.
2. Decode any JWT you spot in a URL. A quick decode takes ten seconds. Check exp/iat for the actual lifetime, and look at the permissions/scope claims for blast radius. A token good for cancel + edit + payment access for six days is a very different finding than one that dies in sixty seconds — same bug class, wildly different severity.
3. URL fragments are not a security boundary against client-side leakage. They protect you from the server and from Referer headers crossing origins. They do nothing against any script in the page reading window.location.href — trackers, chat widgets, error loggers, session replay tools, all of them can see it.
4. Always validate with a clean, logged-out session using the leaked copy of the URL specifically, not the original source link. It preempts the laziest possible triage rejection before it’s even typed.

### 05 The Lesson

This one got closed as a duplicate. “Sensitive token leaked via URL to an untrusted third party” is a well-documented, commonly-reported vulnerability category — basically the SQL-injection-in-a-login-form of token handling bugs. If your finding fits a known shape that neatly, on an active program, odds are decent someone already filed it before you did. Mildly annoying. Also, in hindsight, not surprising — if I spotted it in an afternoon of casual Burp-watching, I wasn’t exactly the first person to think “huh, that URL looks busy.”

Still, not wasted time. A few things I took from it:

1. Check the known-issues list first. Before sinking hours into a bug class that’s famous for being common, see if the program has already told you it’s known. It’s the bug bounty equivalent of checking whether someone already asked your question on Stack Overflow before you post it.
2. Write it up properly anyway. Triage will tell you if it’s known — you don’t get to skip the work just because you have a hunch. Hunches are not evidence, and “I had a feeling” has never once appeared in a validated report.
3. Rate it honestly. I called this a P4 in my own notes and said so plainly, caveats included: it needs the victim to have accepted marketing cookies, and the attacker needs access to the tracker’s collected data, not just an internet connection. Dressing up a duplicate as something bigger than it is doesn’t change the outcome. It just makes the next report you send a little less trusted.

Duplicates don’t pay rent. But they’re free reps — and sometimes a funny enough story that the lost bounty stings a little less.
