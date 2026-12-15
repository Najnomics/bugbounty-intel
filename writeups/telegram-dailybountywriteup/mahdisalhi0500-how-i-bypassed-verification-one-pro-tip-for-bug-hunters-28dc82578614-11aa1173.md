# How I Bypassed Verification & One Pro Tip for Bug Hunters

- **Source URL:** https://medium.com/@mahdisalhi0500/how-i-bypassed-verification-one-pro-tip-for-bug-hunters-28dc82578614?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250317004154/https://medium.com/@mahdisalhi0500/how-i-bypassed-verification-one-pro-tip-for-bug-hunters-28dc82578614?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9073 (id 9073)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Bypassed Verification & One Pro Tip for Bug Hunters

## إِنَّ اللَّهَ وَمَلَائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ ۚ يَا أَيُّهَا الَّذِينَ آمَنُوا صَلُّوا عَلَيْهِ وَسَلِّمُوا تَسْلِيمًا

**Salam Alaykum, guys!**

I hope you’re all doing well. Today, I want to share an amazing scenario I learned from another hunter. After diving deep into a great target, I managed to find it myself — an **email verification bypass**!

Lets Dive 💦💦

As part of my usual hunting approach, I first open the target without analyzing the requests and API values. I prefer to fully understand the target before diving into details.

But this time, I decided to change my mindset. I opened the target, started Burp Suite, created an account, and carefully checked every request. I analyzed what possible bugs I could find.

After creating the account, I reached the **verification step**!

I started with a simple scenario: **What if I go to the login page and log in without verification?**

That would be a **misconfiguration** — but unfortunately, it didn’t work.

However, I noticed something interesting in the API response:

A value named `"accountSetupFinished": false` 🤔.

I made a note of it.

Then, I went back to the verification page and searched for the request. I found another interesting value:

`"accountVerificationNeeded": true` 😮.

**Ahh, okay! Now I understand! 🙂🤭**

I quickly remembered a great scenario from another hunter, [**Ahmed Najeh**,](https://web.archive.org/web/20250317004154/https://www.youtube.com/@LiveBughunting) where a similar bypass was possible using a boolean(`0` or `1`) value for verification.

Okay! Let’s open my favorite frinde : **Match and Replace!** 😏

I modified the values in the API response:

- **Match:** `"accountSetupFinished": false`
- **Replace:** `"accountSetupFinished": true`
- **Match:** `"accountVerificationNeeded": true`
- **Replace:** `"accountVerificationNeeded": false`

Then, I refreshed the page… **and boom! It worked!** 🎉😈

## **Keys We Learned from This Bug:**

First, you can encounter other scenarios; for example, you might access the app but can’t do anything. Ahmed Najeh noticed a value named viewsUI:0 and changed it to 1, which allowed him to see the complete user interface with all option 

1 = UI of somone complete the verfaction 

The issue is actually caused by the UI, so keep your eyes open for random values and focus on analyzing them.

Don’t forget to read more about match and replace!
