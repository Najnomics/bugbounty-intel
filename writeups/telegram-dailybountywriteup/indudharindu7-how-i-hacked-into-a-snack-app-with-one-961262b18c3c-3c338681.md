# How I Hacked Into a Snack App With One \

- **Source URL:** https://medium.com/@indudharindu7/how-i-hacked-into-a-snack-app-with-one-961262b18c3c?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@indudharindu7
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15030 (id 15030)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
One lonely backslash turned a “working as intended” OAuth login into a full account takeover on a big snack-delivery platform. A story about two parsers who refused to agree.

### Okay but what even is MCP?

First, the boring-but-necessary part

MCP stands for **Model Context Protocol**. Think of it as a USB port for AI assistants.

Your AI assistant (Claude, ChatGPT, whatever) is smart but it lives in a box. It can’t see your snack orders or your saved addresses on its own. MCP is the standard plug that lets the AI reach out and *actually do stuff* on a real service.

A company stands up an **MCP server**. That server exposes a menu of “tools” the AI is allowed to call. On this snack app, the menu looked like this:

So the AI can literally place real orders and swap the phone number on the account. Cool. Now, how does the AI prove it’s *you* and not some rando? That’s where OAuth walks in.

#### OAuth in one breath

OAuth is the “Log in with \_\_\_” dance. The short version:

**1.** You click a login link. The app sends you to its login page with a redirect\_uri attached, basically a return address: “when you’re done, send the keys *here*.”

**2.** You log in. The server mails a one-time authorization code to that return address.

**3.** Whoever holds that code trades it for an access token, the golden ticket that calls all those tools above.

So the entire security of this thing rests on one question: **can an attacker change the return address?** If yes, the code gets mailed to *them*, and it’s game over. Every OAuth server knows this, so they keep an allowlist of return addresses. Ours did too.

### “It’s rejected.” “Still rejected.” “…still rejected.”

the part where we suffered

First instinct: just point the return address at our own server. Easy win, right?

Nope. The allowlist only accepted a few trusted domains and… localhost. Localhost is on there because that’s how desktop apps like Claude and ChatGPT do their local login.

So localhost is allowed, but we can’t read anything on the victim’s localhost, we’re not on their machine. We tried every open-redirect trick in the book against that return address. Subdomain tricks. Extra slashes. The @ trick. Everything bounced.

For **hours**, whatever we built either got slapped with a 400, or “worked” but shipped the precious code straight to **localhost** / our placeholder **example.com**, aka the void. The code existed. We just could never catch it.

This is the point where most people self-close the report. The vendor even replied: “show us the code reaching a domain you actually control, or close it out.” Fair. We hadn’t done it yet. But something felt off about **how confidently** the server trusted that return address.

### What if two parsers read the same URL differently?

2am. Monster Energy (Rio Punch) # the idea.

Here’s the big-brain moment. A URL is just a string. But **different pieces of software parse that string with different rulebooks.**

The OAuth *server* (written in Python-land) and the *browser* (following the modern WHATWG spec) don’t agree on one tiny character: the backslash **\**.

- **Old-school** parsers treat **\** as an ordinary character. To them, **evil.com\** is just part of the username before the **@**.
- **Browsers** follow a newer rule: in web URLs, **\** is secretly the same as **/**. It ends the hostname.

So we hand both of them the *exact same string* and watch them walk in opposite directions:

[http://attacker.ngrok-free.app**\**@localhost/callback](http://attacker.ngrok-free.app\@localhost/callback)

Same string. The bouncer (server) reads “localhost” and waves it through. The delivery guy (browser) reads “attacker.ngrok-free.app” and drops the package at our door. 🤝

### The 4-second heist

putting it together

I URL-encode the backslash (\ → %5C) and the @ (→ %40), bake it into a normal-looking login link, and send it to a victim.

**1.** You click a login link. The app sends you to its login page with a redirect\_uri attached, basically a return address: “when you’re done, send the keys *here*.”

**2.** You log in. The server mails a one-time authorization code to that return address.

**3.** Whoever holds that code trades it for an access token, the golden ticket that calls all those tools above.

So the entire security of this thing rests on one question: **can an attacker change the return address?** If yes, the code gets mailed to *them*, and it’s game over. Every OAuth server knows this, so they keep an allowlist of return addresses. Ours did too.

### “It’s rejected.” “Still rejected.” “…still rejected.”

First instinct: just point the return address at our own server. Easy win, right?

Nope. The allowlist only accepted a few trusted domains and… localhost. Localhost is on there because that’s how desktop apps like Claude and ChatGPT do their local login.

So localhost is allowed, but we can’t read anything on the victim’s localhost, we’re not on their machine. We tried every open-redirect trick in the book against that return address. Subdomain tricks. Extra slashes. The @ trick. Everything bounced.

For **hours**, whatever we built either got slapped with a 400, or “worked” but shipped the precious code straight to localhost / our placeholder **example.com**, aka the void. The code existed. We just could never catch it.

This is the point where most people self-close the report. The vendor even replied: *“show us the code reaching a domain you actually control, or close it out.”* Fair. We hadn’t done it yet. But something felt off about **how confidently** the server trusted that return address.

Here’s the big-brain moment. A URL is just a string. But **different pieces of software parse that string with different rulebooks.**

The OAuth *server* (written in Python-land) and the *browser* (following the modern WHATWG spec) don’t agree on one tiny character: the backslash **\**.

- **Old-school parsers** treat **\** as an ordinary character. To them, **evil.com\** is just part of the username before the **@**.
- **Browsers** follow a newer rule: in web URLs, **\** is secretly the same as **/**. It ends the hostname.

So we hand both of them the *exact same string* and watch them walk in opposite directions:

[http://attacker.ngrok-free.app**\**@localhost/callback](http://attacker.ngrok-free.app\@localhost/callback)

Same string. The bouncer (server) reads “localhost” and waves it through. The delivery guy (browser) reads “attacker.ngrok-free.app” and drops the package at our door. 🤝

**1.** Victim clicks the link (looks totally legit, it’s the real login domain) and logs in with their email + OTP like normal.

**2.** Server approves the localhost-looking return address and mails the code.

**3.** Browser resolves the same URL to attacker.ngrok-free.app and the code lands in *our* server log.

**4.** We trade the code for an access token and start calling tools as the victim.

### “But doesn’t PKCE stop this?”

Great question, and the vendor asked it too. PKCE is a lock where you keep the only key. Normally it stops a stolen code from being used. But here the attacker generated the lock and the key. We made the whole PKCE pair ourselves, so we just… used our own key. PKCE protects the honest client, not the victim from a malicious one. No help here.

### What the golden ticket unlocked

why anyone should care

One clicked link = a 30-day Bearer token acting as the victim. With it we could call every tool on that menu:

No password was ever stolen or typed on a fake page. The victim logged into the *real* site. They just clicked one link. That’s the scary part.

### The fix

the responsible-disclosure bit

The root cause: **validate the URL with the same rules the browser uses.** Don’t let a backslash sneak a fake host past you

- Compare redirect\_uri against the allowlist with **exact string matching** after strict normalization.
- **Reject backslashes** and any userinfo (the user@ part) in a redirect URI, full stop.
- Don’t accept bare localhost in production unless it's explicitly registered per client, and validate the *whole* URI, host and path.

Day 0: Reported. Vendor: “this is working as intended, prove it or self-close.” 😤

Day 0: Replied with the end-to-end PoC: code landing on a domain we control. Status → Triaged.

Day 0: Initial bounty paid on triage. Vendor shipped a hotfix same day. 🏃💨

Day 2: Fix confirmed, URL validation now airtight. Report Resolved + full bounty paid. 🎉

### Two parsers, one string, zero agreement.

the one-line takeaway

When a security check and the thing it’s protecting read the same input with different rulebooks, the gap between them *is* the vulnerability. The humble \ just happened to be living in that gap.

Moral of the story: when the vendor says “working as intended,” sometimes it just means nobody’s shown them the other parser yet. Keep digging. 🔎

**“‘Snackapp’ is a placeholder name and does not refer to any real company.”**

*stay curious, hack ethically.*
