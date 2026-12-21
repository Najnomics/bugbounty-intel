# Red Nexus CTF v1.0, and how we made it to first place!

- **Source URL:** https://medium.com/@shxsu1/red-nexus-ctf-v1-0-and-how-we-made-it-to-first-place-ca9f85502ead?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822045452/https://medium.com/@shxsu1/red-nexus-ctf-v1-0-and-how-we-made-it-to-first-place-ca9f85502ead
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9689 (id 9689)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Red Nexus CTF v1.0, and how we made it to first place!

# Red Nexus — Hacking a Store Stuck in 2025

So, we pull up to this site.

Boom. Login page.

We try a few basic logins, you know, the classics:

`admin:admin`, `test:test`Maybe even `password123` — but nothing works.

No “Forgot Password.”

No registration.

We’ve poked around SQLi with no working attempts

But we’re hackers. We don’t leave without a show.

So we fired up **fuzzing** — just poking around the site for hidden files.

And then…

🎯 **BOOM! Jackpot.**

We hit [http://rednexus.runasp.net/wp-content/users.json](http://rednexus.runasp.net/wp-content/users.json), a file sitting out in the open like it owns the place.

So we grab Ahmed Ali’s account, log in, and… **Access granted.**

That where the game really began

# Plot Twist: A Secret Admin Code in the Source Code

While browsing the product page, we inspect the source code (like every curious hacker does), and what do we find?

Guess what we do next?

Change the URL to use `userCode=2025` and refresh...

🚨 BOOM. The admin panel button appears out of nowhere.

We click it. We’re in. And we got the admin flag. But it’s not over yet.

# The Free Shopping Spree

The next challenge?

**Buy something without paying.**

We picked a product and intercepted the request

We look at the request going to the server, and there it is: the price.

What if… we just delete the price from the request?

We Sent the modified request.

🧃 *Ding!* — Order confirmed.

We’re redirected to `/complete.html` and greeted with a flag :

FLAG{CONGRATS\_2024}

# 🏆 And The Grand Finale…

After all that chaos, we submitted our full report after exactly one hour…

🎉 **And guess what? We ranked 1st out of 100 teams!**

Yeah, you heard that right.

**1st place. Top of the leaderboard. Out of a hundred teams.**

Turns out Red Nexus wasn’t ready for us, but we were more than ready for Red Nexus. 💻🔥

I would like to thank Eng/Hossam Shady for this really joyful CTF, and to thank my teammates for our collaboration.
