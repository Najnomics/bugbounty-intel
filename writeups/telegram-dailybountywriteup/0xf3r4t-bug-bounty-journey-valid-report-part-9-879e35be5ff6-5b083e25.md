# Bug Bounty Journey — Valid Report Part 9

- **Source URL:** https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-9-879e35be5ff6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250809101746/https://medium.com/@0xF3r4t/bug-bounty-journey-valid-report-part-9-879e35be5ff6
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10456 (id 10456)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Journey — Valid Report Part 9

In this journey, I will share my experience with a valid report I submitted. This will be a series until I discover new vulnerabilities. 😊

Let’s begin!

I received an email notification from a private program on HackerOne. They said they had added **two new domains** to their scope.

Initially, I was looking for a program to focus on just one application, but when I checked these two domains, one of them looked promising.

So, I decided to start hunting on that domain.

After **2–3 hours** of testing, I finally discovered an **Email Verification Bypass** vulnerability.

# Sign-Up Process (Normal Flow)

1. Fill in the required registration details.
2. The system sends a verification email to your registered email address.
3. You click the verification link in the email, and your account gets verified successfully.

However… I noticed something unusual:

The verification link **did not expire immediately after use** and stayed valid for a while. This caught my attention.

# Exploitation Scenario

Here’s how I was able to bypass the email verification:

1. Register a new account using a valid email address: **first@gmail.com**.
2. Receive a verification email for **first@gmail.com**.
3. Click the verification link and complete the verification process.
4. Log in and go to the profile page:
[https://www.target.com/profilepage](https://www.target.com/profilepage)
5. Change your email to another one (e.g., **second@gmail.com**, assuming this is the victim’s email that you don’t control).
6. A new verification email will be sent to **second@gmail.com** — **do not click it**.
7. Instead, **revisit the old verification link** originally sent to **first@gmail.com**.

As a result, the victim’s email address gets verified **without accessing their inbox**.

# 🗓 Timeline

- **04.08.2025** — Submitted the report
- **05.08.2025** — Triager marked severity as ***Medium***, status changed to ***Pending Program Review***
- **07.08.2025** — Program Owner triaged and **accepted** the vulnerability, rewarded $$$
