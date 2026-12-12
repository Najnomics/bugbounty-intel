# How I Bypassed 2FA and Earned My First Bounty $$$

- **Source URL:** https://anonysm.medium.com/how-i-bypassed-2fa-and-earned-my-first-bounty-3fdc58938347?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250512095455/https://anonysm.medium.com/how-i-bypassed-2fa-and-earned-my-first-bounty-3fdc58938347
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7015 (id 7015)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Bypassed 2FA and Earned My First Bounty $$$

# Hacker Summary:

Two-Factor Authentication (2FA) is often seen as a strong defense against unauthorized access. But what if a small oversight could turn this shield into a vulnerability? Here’s the story of how I discovered a 2FA bypass in a private bug bounty program on HackerOne, leading to my first bounty — a $325 reward.

# The Discovery:

I was determined to test every function the program had to offer. As I went through the process, I found a bunch of low-severity (P4) bugs. While I reported them, I knew they would probably get marked as duplicates or informational. Not one to give up easily, I decided to dig deeper into the program, hoping to find something more impactful.

The program used 2FA via an authenticator application. The authenticator generated a rotating 2FA code every 30 seconds, making rate-limiting attacks ineffective. Typically, rate-limit issues are easier to exploit with SMS OTPs, but with the rotating code in an authenticator app, there wasn’t much I could do.

Then, something caught my eye — another 2FA method: backup codes. After enabling 2FA, the program provided users with eight backup codes to download and use as a fallback 2FA option. Each backup code was a simple 6-digit number, and here’s where the opportunity arose.

# The Exploit:

I realized that unlike the rotating authenticator codes, the backup codes had no rate-limit protection. This meant I could brute-force the correct backup code. I entered a generic backup code, “111111,” and intercepted the request using Burp Suite. I then set up the payload on “$111111$” and launched the attack with variations of the backup code.

The server’s responses made it clear there was no rate-limiting:

- **Wrong backup code:** 400 Bad Request
- **Correct backup code:** 204 No Content

With these status codes, it was easy to identify the correct backup code and bypass 2FA altogether.

# The Impact:

This vulnerability allowed me to bypass the entire 2FA process due to the absence of rate-limiting on the backup codes. An attacker with knowledge of a victim’s password could exploit this to gain unauthorized access, making it a significant security risk.

# Timeline:

- **January 20, 2023, 3:30 PM UTC:** Submitted the report to the HackerOne private bug bounty program.
- **January 20, 2023, 3:38 PM UTC:** Severity updated to medium (6.7). The program acknowledged that while the vulnerability was serious, it required password knowledge as a prerequisite.
- **January 20, 2023, 3:47 PM UTC:** The report was triaged.
- **January 23, 2023, 9:42 AM UTC:** Followed up on the report, asking for updates.
- **January 27, 2023, 12:52 PM UTC:** The report was marked as resolved after the platform introduced rate limits on the backup codes.

# The Aftermath:

This was my first bounty, and it felt incredible to see my efforts recognized. The vulnerability was patched, and I was rewarded for my work. It was a valuable learning experience, teaching me the importance of persistence and attention to detail in bug hunting.

# Conclusion:

This experience taught me that even robust security measures like 2FA could have weak spots if not implemented carefully. It’s crucial to think creatively and explore every possibility when hunting for bugs.

Have you ever found a vulnerability that led to your first bounty? Share your story in the comments below!
