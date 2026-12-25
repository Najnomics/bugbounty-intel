# How I Got $150 on HackerOne for My First Bug

- **Source URL:** https://medium.com/@likithteki76/how-i-got-150-on-hackerone-for-my-first-bug-8af0ed515e79?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240816175946/https://medium.com/@likithteki76/how-i-got-150-on-hackerone-for-my-first-bug-8af0ed515e79
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6953 (id 6953)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Got $150 on HackerOne for My First Bug

**Hello everyone, I’m Likith Teki A bug bounty Hunter and Ethical Hacker**

Getting started in bug bounty hunting can be both thrilling and challenging. When I discovered my first vulnerability on a private program and reported it, I wasn’t just excited about finding a flaw — I was also pleasantly surprised to receive $150 for my efforts. Here’s the story of how I found and reported this bug and what made it such a rewarding experience

The Vulnerability: Incorrect 2FA Recovery Code Hygiene

In June 2024, I came across a issue in the management of 2FA (two-factor authentication) recovery codes within a private program on HackerOne. The vulnerability emerged when a user disabled and then re-enabled 2FA on their account. Unfortunately, the system continued to accept old recovery codes that were generated before the re-enabling of 2FA. This flaw allowed attackers to bypass the 2FA requirement entirely and gain unauthorized access to user accountsSteps to Reproduce the Bug

1. **Enable 2FA:** Set up 2FA on the account and generate recovery codes.
2. **Save Codes:** Securely store these recovery codes.
3. **Disable 2FA:** Disable turn off 2FA.
4. **Re-enable 2FA:** Reactivate 2FA on the account.
5. **Sign Out:** Log out of the account.
6. **Login Attempt:** Try logging back in using one of the old recovery codes.

Despite re-enabling 2FA, the old recovery codes still worked, making it easy for an attacker to bypass the security measure.

# The Impact:

This vulnerability could have serious consequences. An attacker with old recovery codes could bypass 2FA, leading to unauthorized account access. This could result in data breaches, loss of sensitive information, and unauthorized actions taken on behalf of users.

# How I Reported It and What Happened Next

After discovering this issue, I promptly reported it on HackerOne. The process was straightforward: I provided a detailed description of the bug, steps to reproduce it, and its potential impact. The response from the security team was positive, and I was awarded $150 for my findings. This was not just a financial reward but also a significant milestone in my bug bounty journey.

# Lessons Learned and Recommendations

1. **Always Test Thoroughly:** Even after re-enabling security features like 2FA, make sure to test the entire system thoroughly.
2. **Be Detail-Oriented:** Provide clear and comprehensive reports to help the security team understand the issue and its implications.
3. **Stay Updated:** Keep an eye on security practices and updates to ensure vulnerabilities are promptly addressed.

# Conclusion

Reporting my first bug and receiving a reward was an incredibly gratifying experience. It underscored the importance of meticulous security testing and reinforced my commitment to finding and reporting vulnerabilities. If you’re considering diving into bug bounty hunting, remember that every bug you find and report contributes to a safer online environment for everyone.

Thanks for reading!

Connect with me:

- **Twitter:** [@likith\_teki](https://twitter.com/likith_teki)
- **LinkedIn:** [likithteki](https://www.linkedin.com/in/likithteki/)
