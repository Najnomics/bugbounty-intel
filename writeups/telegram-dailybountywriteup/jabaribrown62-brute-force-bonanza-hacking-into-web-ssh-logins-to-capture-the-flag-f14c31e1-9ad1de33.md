# Brute Force Bonanza

- **Source URL:** https://medium.com/@jabaribrown62/brute-force-bonanza-hacking-into-web-ssh-logins-to-capture-the-flag-f14c31e17d35?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821192945/https://medium.com/@jabaribrown62/brute-force-bonanza-hacking-into-web-ssh-logins-to-capture-the-flag-f14c31e17d35
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10184 (id 10184)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 💥 Brute Force Bonanza: Hacking into Web & SSH Logins to Capture the Flag

*🧠* “Always verify. Always enumerate. Always double-tap.” *— every hacker’s gut instinct*


We’re diving headfirst into a real-world brute-force challenge where we go toe-to-toe with weak credentials across **HTTP Basic Auth**, **SSH**, and **FTP**. Flags will be captured. Tools will be flexed. Knowledge will be leveled up.

Let’s get into it.

# 🎯 Target #1 — Cracking Basic Auth

**Target:**

`http://83.136.253.59:35005`
# 👀 A Wild Login Prompt Appears…

The moment we hit the site, a classic browser-based login pop-up appears. Time to fire up **Burp Suite** and see what’s under the hood.

We notice the server returns a `401 Unauthorized` on the `/` route. This confirms we're dealing with **Basic Auth**.

# 🧪 Manual Test: `admin:admin`? Nope.

I try some low-hanging fruit manually — `admin:admin`. No dice. Same 401.

But now that we’ve confirmed the behavior and endpoint, it’s time to go full offensive.

# 🔨 Hydra to the Rescue

Let’s use **Hydra** to brute-force the Basic Auth using a top 200 password list:

`hydra -l admin -P 2023-200_most_used_passwords.txt 83.136.253.59 -s 35005 -f http-get`
We get a hit! Hydra gives us a valid password. Let’s log in and…

**Boom. First flag captured. Mission accomplished.**

# 🛡️ Target #2 — SSH Login on Port 31593

**New target:**

`83.136.253.59:31593`
I toss it into Burp Suite just to observe any weirdness.

But this isn’t HTTP at all…

💡 *This is clearly an SSH service, not a web server.* The banner and the username `satwossh` give it away — but it's always good to verify.

# 🧨 Medusa Enters the Arena

We’ll use **Medusa** to brute-force the SSH login for user `satwossh`:

`medusa -h 83.136.253.59 -n 31593 -u satwossh -P 2023-200_most_used_passwords.txt -M ssh`
Credential cracked. We’re in! Time to explore.

# 🔍 Post-Login Recon

I enumerate open ports right away — always good practice.

Looks like **FTP** is wide open. Even better, there’s a suspicious reference to someone named **Thomas Smith** uploading files.

Hmm… if he’s uploading, he likely has *write privileges*, and if he can write — he can definitely read.

# 🧑💻 Discovering the FTP User

Linux user info lives in `/etc/passwd`, so let’s peek in there.

And there it is: user `thomas`.

Let’s brute-force his FTP password using Hydra again:

`hydra -l thomas -P passwords.txt ftp://127.0.0.1`
# 📥 Time to Download the Flag

Let’s connect via FTP using the cracked credentials:

Next, we list the contents of the current directory:

`ls`
Flag spotted! Let’s grab it:

`get flag.txt`
Then simply:

`cat flag.txt`
🎉 **Second flag captured.**

# 🧠 Key Takeaways

This challenge combined multiple brute-force attack surfaces across different services:

- **HTTP Basic Auth** → Hydra
- **SSH** → Medusa
- **FTP** → User inference + Hydra

But the real wins came from **verification**, **curiosity**, and **manual enumeration** — not just smashing passwords.

# 🔁 Want More?

If you found this guide useful:

- Drop a 👏🏾 to show love
- Comment your favorite brute force tool
- Follow me for more real-world hacking breakdowns and bug bounty strategies

More flags. More writeups. More 🔥 coming soon.

📲 **Connect with me:**

- 🐦 Twitter (X): [@ThatguyBari](https://x.com/ThatguyBari)
- 💼 LinkedIn: [https://www.linkedin.com/in/jabariabrown/](https://www.linkedin.com/in/jabariabrown/)
