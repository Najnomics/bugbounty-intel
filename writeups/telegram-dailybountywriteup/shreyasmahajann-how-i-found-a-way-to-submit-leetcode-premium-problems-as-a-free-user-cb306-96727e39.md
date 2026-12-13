# How I Found a Way to Submit LeetCode Premium Problems as a Free User

- **Source URL:** https://medium.com/@ShreyasMahajann/how-i-found-a-way-to-submit-leetcode-premium-problems-as-a-free-user-cb30668b976c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260426195428/https://medium.com/@ShreyasMahajann/how-i-found-a-way-to-submit-leetcode-premium-problems-as-a-free-user-cb30668b976c
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9621 (id 9621)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How I Found a Way to Submit LeetCode Premium Problems as a Free User**

## LeetCode is a go-to platform for developers preparing for coding interviews and sharpening problem-solving skills. While many questions are free, access to Premium questions requires a paid subscription. But what if I told you there was a way to submit solutions to those Premium problems without paying?

## The Discovery

It all started while I was practicing on a normal LeetCode question — one of the classic ones like “Two Sum”. I had Burp Suite running in the background, as I often do when poking around platforms out of curiosity. After submitting my solution, I noticed the request sent to LeetCode’s servers contained the question’s unique identifier (`question_id` or `slug`).

That’s when a thought crossed my mind: **what if I replaced this ID with the one from a Premium question?**

## Testing the Idea

I found a Premium problem I didn’t have access to — “Design Snake Game” (question ID: `q353`). I opened a normal question and intercepted the submission request in Burp Suite. Then, I modified the payload to replace the normal question’s slug with that of the Premium one.

To my surprise, the request was **successfully processed**. My solution to the Premium question was submitted, and the platform treated it just like any other.

## Why This Works

LeetCode correctly restricts direct access to Premium problem pages for free users. But during submission, it seems the backend **does not properly verify whether the user is authorized to submit a Premium problem**. Instead, it trusts the origin of the request — assuming if it’s coming from a regular question context, it must be valid.

This is a classic example of **broken access control**. The frontend checks are in place, but the backend fails to enforce the same rules.

## Escalating the Impact

After realizing this, I tested further. I tried using the same method on **Premium problems that appear in Weekly Contests**. Not only did it work, but I was also awarded **LeetCode Coins** for solving those restricted questions — **without being a Premium user**.

This vulnerability opens the door for unfair advantages in contests and devalues the Premium subscription model altogether.

## Responsible Disclosure

I documented all steps, created a full bug report, and submitted it to LeetCode’s security team. I categorized it under **circumvention of the permission model**, which is part of the commonly accepted vulnerability classes for bug bounty programs.

The bug has been fixed by the team
