# Get Your First Bug Bounty with Burp Suite’s Match and Replace Feature

- **Source URL:** https://medium.com/@mahdisalhi0500/get-your-first-bug-bounty-with-burp-suites-match-and-replace-feature-7a32f81a3cb0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250117094104/https://medium.com/@mahdisalhi0500/get-your-first-bug-bounty-with-burp-suites-match-and-replace-feature-7a32f81a3cb0
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8473 (id 8473)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Get Your First Bug Bounty with Burp Suite’s Match and Replace Feature 😲

## إِنَّ اللَّهَ وَمَلائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ يَا أَيُّهَا الَّذِينَ آمَنُوا صَلُّوا عَلَيْهِ وَسَلِّمُوا تَسْلِيمًا

Salam Alikom, everyone! 🌟 First off, I want to thank all my new followers your support truly motivates me to share more write-ups and insights with the community. **Today, I’m excited to share an amazing tip that was a game-changer for me as a beginner…**

## Let’s dive in

# What is Match and Replace?

Match and Replace is a tool in Burp Suite. It works like a simple robot: you tell it what to find (the “match”) and what to change it to (the “replace”). For example, you can set it to change every “No” to “Yes” automatically. This saves time and makes testing easier

# What’s the Best Point of This Tip (for Me)?

A lot of hunters use Match and Replace for different types of bugs, but for me, the best point is that Match and Replace is a very crazy tool in API testing.

**Why?**

The structure of JSON or JavaScript, especially in RESTful APIs, often includes parameters like:

- `isAdmin: false`
- `isPaid: true`
- `hasBeenVoted: false`

**But How Can This Information Help Me Get My First Bug?**

Sometimes, you can find critical bugs just by understanding the API’s response and using Match and Replace. Trust me, many hunters have done this (including me! 😘). Let me give you a scenario to help you understand better:

# Example:

Imagine you open a page with different privilege types of users. Let’s say your current role is a “guest.” You open Burp Suite and capture the following JSON payload in the response:

```
{
  "company": "HackMe",
  "isAdmin": "false",
  "isModerator": "false",
  "isGuest": "true"
```
In the user interface, as a guest, you only see limited features, like the ability to comment. You cannot delete or edit other members’

**1.by this change the UI change From Guest To admin UI (Unlocks Edit Post and ever thing related To Admin UI )**

**2. now try those API call and see what is the valid one and Get your bounty 🤑**

# Tips I Use on Every Target Every Time with This Tool

Every time I test a new target, I always try this:

**MATCH:** `False` → `True`

Sometimes, I get surprised by the results!

- **Easy Cases:** Sometimes, it’s easy to make API calls.
- **Hard Cases:** Other times, it’s harder, but Match and Replace helps a lot to find these API calls.

**Remember:**

You can try this on any JSON payload. The best results happen when changing values also changes the **UI.** Why? Because this type of bug usually comes from the **backend** not checking things properly.
