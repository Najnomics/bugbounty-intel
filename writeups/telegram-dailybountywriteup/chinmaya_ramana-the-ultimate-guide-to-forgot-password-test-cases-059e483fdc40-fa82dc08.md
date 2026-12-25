# The Ultimate Guide to Forgot Password Test Cases ‍

- **Source URL:** https://medium.com/@chinmaya_ramana/the-ultimate-guide-to-forgot-password-test-cases-059e483fdc40?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240924032316/https://medium.com/@chinmaya_ramana/the-ultimate-guide-to-forgot-password-test-cases-059e483fdc40
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7326 (id 7326)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🎯 The Ultimate Guide to Forgot Password Test Cases 🔒🧑💻

We’ve all been there… you click that **“Forgot Password?”** link after you realize your brain was never designed to remember 53 different complex passwords. But what if this feature on your favorite site had some serious flaws? Let’s talk about some ways **hackers** (👹) and **pen testers** (👨💻) break into poorly designed password reset systems and how YOU can test them to keep your app safe and sound.

# 1. 🛑 No Authentication Checks During Password Change

Imagine someone resetting your password with no questions asked, no validation, no “who are you?” — just straight to changing your password! **Yikes!**

# ⚡️ Test Case:

- When a user clicks the password reset link, make sure they are asked for some kind of confirmation (security questions, email/phone verification).
- Bonus: Test if hackers can use this to hijack accounts (evil laugh not included 😈).

**Why it matters**: No one wants a hacker walking into their account like it’s a party without an invite! 🎉

# 2. 🔁 Reset Link Isn’t Unique

If the password reset link is the same for everyone (like handing out the same key to 1,000 people), you’re in for a nightmare. 👻

# ⚡️ Test Case:

- Check if different users get the **same reset link**. If yes, 🚨 alert 🚨! Reset links must be unique per request, per user!

**Why it matters**: Reuse of links = a massive security hole.

# 3. ⏳ Reset Link Doesn’t Expire After Use

Imagine having a *magic reset link* that works forever. Feels great, right? WRONG. It’s a **disaster waiting to happen**.

# ⚡️ Test Case:

- After resetting the password once, try using the link again. If it works twice, it’s a problem! 🚫

**Why it matters**: Expiring reset links after use prevents future misuse by hackers who might sneak in late.

# 4. 🕑 Reset Link Doesn’t Expire After a Certain Period

Password reset links shouldn’t last forever like diamonds. 💎 They should have an expiration date (like milk 🥛).

# ⚡️ Test Case:

- Request a reset link and try using it after a long period (e.g., 24 hours). If it’s still active, it’s time to fix that!

**Why it matters**: Expiring links within a reasonable timeframe is a key defense strategy.

# 5. 🏴☠️ Parameter Tampering to Reset Other Users’ Passwords

Ahoy matey! Parameter tampering is the pirate’s dream where hackers change parts of the URL (like the user ID) to reset **someone else’s password**. Talk about shady!

# ⚡️ Test Case:

- Change the reset link’s user ID parameter and see if it resets someone else’s account. If yes, 🔥 panic mode engaged!

**Why it matters**: Secure apps protect against URL manipulation, ensuring no pirates (or hackers) can take over.

# 6. ⏰ Tampering with Date & Time to Extend Link Validity

What if we could rewind time ⏳ like in the movies? Well, some hackers try this on reset links to extend their validity!

# ⚡️ Test Case:

- Tinker with date/time values in the link to make expired links work again. If successful, you’ve traveled through time (but also found a security flaw)! 🕰

**Why it matters**: Hackers should never have access to expired links by playing with timestamps.

# 7. 🚦 Check for Rate Limit Implementation

Imagine spamming the reset link request until the app crashes. Rate limiting ensures there’s a cap on how many requests a user can make.

# ⚡️ Test Case:

- Try requesting password resets multiple times in a short span. Does the app slow down? Does it crash? Rate limiting should be there to prevent this.

**Why it matters**: Without rate limits, attackers can launch brute-force attacks, overwhelming your system.

# 8. 📬 Use Old Reset Links After Requesting Multiple Links

Your app should reject old reset links once a new one is requested, right? Some apps don’t, and that’s a **big issue**.

# ⚡️ Test Case:

- Request a new link and try using the old one. If it works, 🚨 red flag! 🚨

**Why it matters**: Multiple valid links floating around = an open invitation for troublemakers.

# 9. 📉 Session Not Terminated Post Password Change

After changing the password, your old session should go **bye-bye** 🖐. But what if it stays active?

# ⚡️ Test Case:

- Change the password, then see if you’re still logged in on other devices/sessions. If you are, that’s a no-no!

**Why it matters**: Active sessions post password change can be a golden opportunity for hackers to exploit.

# 10. 🌐 Password Reset Token Transmitted Over HTTP

If you’re transmitting sensitive data like reset tokens over plain HTTP, you’re practically **inviting hackers** to your app! 🛑

# ⚡️ Test Case:

- Watch the network traffic when sending a reset link. If it’s over HTTP instead of HTTPS, it’s time for an urgent upgrade!

**Why it matters**: HTTP is like leaving your door unlocked; HTTPS is like bolting it shut with security cams.

# 11. 🔢 Sequential Tokens in Forgot Password Functionality

If the reset token is like counting “1, 2, 3,” hackers can easily predict the next token and exploit it.

# ⚡️ Test Case:

- Check if reset tokens follow a predictable pattern (e.g., increasing numbers). If so, it’s time to randomize that!

**Why it matters**: Unpredictable tokens = more secure app.

# 12. 🔎 Email/User Enumeration Through Forgot Password

Does your app say something like “User not found” when an incorrect email is entered? You’ve just given a hint to attackers!

# ⚡️ Test Case:

- Try entering random emails. If the app gives away which emails exist and which don’t, it’s an enumeration flaw.

**Why it matters**: You’re helping hackers gather targets with this flaw.

# 13. 🧩 Check for CAPTCHA Implementation

Without CAPTCHA, bots can keep requesting password resets until they win. That’s why CAPTCHA is your friend! 🤖

# ⚡️ Test Case:

- Check if there’s a CAPTCHA on the reset request page. If not, bots can go wild.

**Why it matters**: CAPTCHA stops bots from brute-forcing password resets.

# 14. 🕵️♂️ Reset Token Exposed in URL Parameters

If the reset token is in the URL, it can easily be sniffed or logged (danger! 🛑).

# ⚡️ Test Case:

- Check if the reset token is in the URL (e.g., after `?token=`). If yes, this is an issue since URLs can be stored in logs or shared accidentally.

**Why it matters**: Tokens in URLs can be stolen easily.

# 15. 🧂 Weak Password Policy

So you’ve changed your password… to “password123.” Weak passwords are a hacker’s dream come true. 💤

# ⚡️ Test Case:

- Try resetting the password to something weak like “123456” or “password”. If it works, it’s time to strengthen that policy!

**Why it matters**: Weak passwords = easy hackable accounts.

**🎉 That’s a wrap!** These are some of the essential test cases to check when testing a “Forgot Password” feature. It might seem like a small feature, but it’s a **major gateway** for hackers if left unsecured. Secure that reset functionality, and keep those hackers locked out for good! 🔐

**Pro tip**: Always imagine you’re a hacker — because if you don’t, someone else will! 😏👨💻
