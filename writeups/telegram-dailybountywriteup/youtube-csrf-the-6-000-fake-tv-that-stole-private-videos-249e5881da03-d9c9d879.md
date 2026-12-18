# YouTube CSRF

- **Source URL:** https://masimshahzad.medium.com/youtube-csrf-the-6-000-fake-tv-that-stole-private-videos-249e5881da03
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### David Schütz found a missing CSRF check in YouTube’s TV remote-control API that could hand every private video to an attacker

*AI-assisted: drafted with AI help from public sources, then reviewed and edited. This is an analytical case study of a public disclosure, not my own discovery.*

*Cover: AI-generated illustration.*

This YouTube CSRF bug needed one click. David Schütz showed that a malicious web page could make a signed-in victim “cast” their own private and unlisted videos to a TV the attacker had invented, exposing the whole private library. Google rated it P1 and paid $6,000.

***Disclaimer:*** *Educational and defensive use only. David Schütz reported this to the Google Vulnerability Reward Program on 24 July 2020 and published the write-up on 5 April 2021, after the fix. Request parameters and proof-of-concept details are deliberately left out.*

### Vulnerability Overview

- **Type:** Cross-Site Request Forgery on a state-changing remote-control API, leading to private content disclosure
- **CWE (analytical mapping):** CWE-352 (Cross-Site Request Forgery), CWE-863 (Incorrect Authorization)
- **CVE / CVSS:** Not reported
- **Bounty:** $6,000, per the researcher

### How the YouTube CSRF Worked (high level)

It began with a simple question: how does a smart TV nobody signed into play your private video?

The YouTube TV app turned out to be a web app, so Schütz could test it from a desktop. Phones and the desktop site control a TV through an internal “Lounge” API. Pairing gives both the TV and the controller a lounge token. The TV then long-polls for commands.

When an owner plays a private video, the play event the TV receives carries an extra short-lived token for that one video. That token is what lets an unsigned TV play it.

The flaw: the request that tells a TV to play something was authenticated by the user’s cookies and carried no anti-CSRF token. The only secret in it was the lounge token of the target TV, and an attacker can simply create a TV of their own and obtain its token without any pairing.

So a hostile page could make the victim’s browser order “play my private video on this TV”, and the attacker’s fake TV received the per-video token. Video IDs were the last obstacle. Playlists solved it: the same request could play a list, and every channel has an uploads list that shows its owner all private and unlisted items. Its ID follows from the public channel ID, so one page visit could leak the entire private library.

Google triaged it as P3/S4 the same day, raised it to P1/S1 on 29 July and paid on 4 August 2020.

### Business Impact

“Private” protects unreleased launches, internal briefings and personal footage. A cookie-authenticated control channel reduced that promise to one click for any creator, brand or newsroom.

### Fixing the YouTube CSRF Pattern (my own analysis)

YouTube’s fix, per the researcher: the play endpoint now requires an OAuth bearer token, and cookie-only requests are treated as anonymous.

**1. Never let ambient cookies authorize cross-device commands.** Require an explicit token the browser does not attach automatically.

**2. Bind content tokens to a paired device,** not to any screen that asks.

**3. Treat list actions as bulk reads** and authorize them like single items.

// Pseudocode: commands need an explicit bearer token and a paired screen

function handleRemoteCommand(req, auth, pairings, media) {

const user = auth.verifyBearer(req.headers.authorization); // cookies are ignored here

if (!user) return { status: 401 };

const screen = pairings.get(req.body.screenId);

if (!screen || !screen.pairedUsers.has(user.id)) return { status: 403 };

const ids = media.resolve(req.body.target, user); // video or list, owner view

const grants = ids.filter(id => media.isPrivate(id))

.map(id => media.issueToken(id, screen.id, 300)); // per screen, 5 min

return { status: 200, queue: ids, grants };

}

### Key Takeaways

- Any endpoint that acts as the user from a browser needs CSRF protection, even “internal” APIs.
- A secret the attacker can mint for themselves is not a secret.
- Ask how a feature works when nobody is signed in.

### Credit & Sources

Research by **David Schütz**. Primary source: [I Built a TV That Plays All of Your Private YouTube Videos](https://bugs.xdavidhu.me/google/2021/04/05/i-built-a-tv-that-plays-all-of-your-private-youtube-videos/), 5 April 2021. Facts come from that source; analysis and code are original.

Next breakdown: the Instagram button that unmasked users for $15,000. Follow @masimshahzad for daily bug bounty breakdowns.
