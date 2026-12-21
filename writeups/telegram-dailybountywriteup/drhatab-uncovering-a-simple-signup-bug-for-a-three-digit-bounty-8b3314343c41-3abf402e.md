# Uncovering a simple signup bug for a three-digit bounty

- **Source URL:** https://medium.com/@drhatab/uncovering-a-simple-signup-bug-for-a-three-digit-bounty-8b3314343c41?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260602104259/https://medium.com/@drhatab/uncovering-a-simple-signup-bug-for-a-three-digit-bounty-8b3314343c41
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9981 (id 9981)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Uncovering a Simple Signup Bug for a Three-Digit Bounty

Hello folks,

In this write-up, I’ll walk you through how I discovered a straightforward bug in a signup process that earned me a three-digit bounty.

I began by testing the email registration flow, trying common techniques to bypass or break the system to signup an email with the company’s domain :

- Adding special characters like ***newlines (\n), spaces (\s), or tabs (\t).***
- Inserting spaces in unusual spots, like user@domain .com.
- Changing the case, such as User@domain.com.
- Even a null byte %00 or \u0000.

None of these worked, so I shifted my focus to the phone number field.

Like many platforms, this one required a phone number for account creation. I entered a random number to test the system’s response. Surprisingly, the form didn’t submit — it threw an error saying the phone number was already registered. Curious, I thought, *What’s the API telling me?*

I fired up Burp Suite and resubmitted the form. The JSON response revealed something unexpected: the email address tied to the phone number. Jackpot!

I tried to scale the exploit, but rate limiting quickly shut me down. Still, the finding was enough to secure a nice bounty.

## Key Takeaways

- **Explore all inputs**: Testing both email and phone number fields revealed the bug, showing the value of checking every user input.

Thanks for reading, and until next time — happy hunting!
