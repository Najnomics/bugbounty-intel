# I HACKED THE ADMIN WITH A SOCIAL LOGIN

- **Source URL:** https://medium.com/@RootPwned/i-hacked-the-admin-with-a-social-login-5d7f496c51b8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821173351/https://medium.com/@RootPwned/i-hacked-the-admin-with-a-social-login-5d7f496c51b8
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9957 (id 9957)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🎯 I HACKED THE ADMIN WITH A SOCIAL LOGIN 😳🔥

**Yooo hackers!**

Ever imagined hijacking an admin account *without* even needing their creds??

Yeah… I *literally* just **CSRF’d my way into the admin panel** by abusing a broken OAuth flow.

Let’s break it down 👇

⚠️ **This lab is from PortSwigger’s Web Security Academy.**

✅ Topic: **Forced OAuth Profile Linking**

🧠 Level: Intermediate | 💥 Impact: Account Takeover

# 🔍 The Scenario

I landed on this juicy lab from PortSwigger’s Web Security Academy, and the setup was too clean to ignore:

- A blog site lets you link a **social media account** for easier login.
- But… it **doesn’t use a** **state**
 **parameter** in its OAuth flow 💀
- So guess what? It’s **wide open to CSRF abuse** 🫠

# 🧪 The Attack Plan (TL;DR)

# Step 1: Set up 🔧

- Logged in as `wiener:peter` 🧑💻

- Linked my social profile `peter.wiener:hotdog` 🍔

# Step 2: Sniff the Flow 🕵️♂️

- Clicked on **Attach Social Profile**
- Traced the OAuth flow in Burp
- Spotted that critical **GET** **/oauth-linking?code=...**
➤ ❌ No`state` param
➤ ✅ Vulnerable to CSRF

# Step 3: Steal & Store 🪝

- Copied the `/oauth-linking?code=...` URL before it got used
- Dropped the request to keep it alive

# Step 4: Weaponize It 🧨

- Created this *🔥 fire* payload on my exploit server:

`<iframe src="https://YOUR-LAB-ID.web-security-academy.net/oauth-linking?code=STOLEN-CODE"></iframe>`
- Sent it to the **admin** (who always has an active session) via exploit delivery 📦

# Step 5: Profit 💰

- Boom 💥 admin account now linked to **MY social media**
- Logged in using “Log in with social media”
- Gained admin access 🛠️

- Yeeted Carlos from existence 🚮

# 🧠 The Takeaway

⚠️ **OAuth is powerful… but deadly if misused.**

🔗 No `state` param = **CSRF goldmine**

💡 A single insecure redirect can give attackers FULL account access.

# 📣 Wanna try this lab yourself?

🧪 Check it out here:

[PortSwigger Web Security Academy](https://portswigger.net/web-security/oauth/lab-oauth-forced-oauth-profile-linking)

# 🏁 Tools Used

- 🔥 Burp Suite (always)
- 🧠 Brain.exe
- 🤳 Social Media Login

# 💬 Final Thoughts

This is how you **pwn accounts without touching passwords**.

OAuth is meant to be secure — but only if you implement it *right*.

So devs, **protect that state param like your life depends on it** 🛡️

#BugBounty #OAuthExploitation #CSRF #WebSecurity #PortSwigger #TryHackMe #RootPwn #HackingTutorial #InfoSec #CTF #Cybersecurity #EthicalHacking #HackerLife #OWASPTop10 #AccountTakeover #ExploitDev #BurpSuite #ZeroToHero
