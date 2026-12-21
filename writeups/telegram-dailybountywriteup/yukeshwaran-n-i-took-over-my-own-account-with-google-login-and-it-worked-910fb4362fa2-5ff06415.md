# I Took Over My Own Account With Google Login (And It Worked?!)

- **Source URL:** https://medium.com/@Yukeshwaran-N/i-took-over-my-own-account-with-google-login-and-it-worked-910fb4362fa2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250910002350/https://medium.com/@Yukeshwaran-N/i-took-over-my-own-account-with-google-login-and-it-worked-910fb4362fa2
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10154 (id 10154)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 💀 I Took Over My Own Account With Google Login (And It Worked?!)

## Let me tell you how I casually hijacked my *own* account—no hacks, no phishing, just dumb logic.

This is called a **Pre-Account Takeover**, and if you’re building login systems, this might *scare you a bit*.

## What Even Is Pre-Account Takeover?

It’s when someone can access an account **before the real owner does**, just by using a different login method (like Google Login).

And no, this doesn’t need any advanced tools—just some basic steps and poor backend logic.

## 🛠️ How I Did It (Super Simple)

Here’s the exact flow I used on multiple sites:

1. **Step 1**: Signed up with `yourmail@gmail.com` using **Email + Password**
2. **Step 2**: Added stuff (profile info, cart items, etc.)
3. **Step 3**: Logged out
4. **Step 4**: Came back and clicked **“Continue with Google”** using the *same email*

Guess what?

*It logged me into the same account. I never connected Google before. No password. No warning. Just boom — logged in.*


That’s **pre-account takeover**.

## 🚩 Why This Is Bad

Let’s say a hacker knows your email. They:

- Create an account first using your email (no verification needed)
- Later, when you sign in with Google, they’ve already hijacked it
- You walk into a pre-owned account. 🧼

This isn’t just bad—it’s broken AF.

## 🔍 How To Find This Bug (For Bug Hunters)

Wanna test a site? Do this:

1. Check if it has both **email/password signup** + **Google Login**
2. Sign up with email/password (no email verification = big red flag)
3. Log out → Try Google login with the same email
4. If you get into the same account — bingo, it’s vulnerable

## 🛡 How Devs Can Fix It

- Don’t auto-link Google accounts based on email alone
- Always verify email before creating accounts
- Store and check the **auth method** (password vs Google)

## 🏆 Final Note

I’ve reported this to big companies.

Some responded. Some fixed it.

Some ended up putting me on their **Hall of Fame**.

Moral of the story?

**Don’t trust emails. Trust logic.**

Rules exist to be followed. Exploits exist to prove why they shouldn’t be blindly trusted.


## 🧨 Next Up: I Didn’t Log Out, But I Should’ve—Session Fixation Madness

You thought this was bad? Wait till you see what happens when:

*I log into the same account on two browsers… change the password in one… and still stay logged in on the other.*


Yeah — **session fixation is real**, and the consequences?

Let’s just say, the logout button lied.

Stay tuned — the next write-up drops soon.

You won’t look at sessions the same way again.
