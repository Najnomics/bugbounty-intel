# How I Found 3 Security Bugs as a Beginner — My Real Bug Bounty Kickstart!

- **Source URL:** https://medium.com/@priyaagitaa/how-i-found-3-security-bugs-as-a-beginner-my-real-bug-bounty-kickstart-16332b8a62a8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250904035846/https://medium.com/@priyaagitaa/how-i-found-3-security-bugs-as-a-beginner-my-real-bug-bounty-kickstart-16332b8a62a8
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10415 (id 10415)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found 3 Security Bugs as a Beginner — My Real Bug Bounty Kickstart!

Until recently, I had never imagined myself poking around websites to uncover security flaws. I was just getting started with web application security, mostly watching videos, reading writeups, completing labs, and learning common vulnerabilities.

Fired up with excitement and optimism, I created a profile on **Bugcrowd**, eager to test my skills in the real world.

But I soon lost hope. After trying to find bugs on a few websites and coming up empty-handed, I started doubting myself. Nothing I tried seemed to work, and I couldn’t find any vulnerabilities.

Just then, while casually booking tickets for an amusement park, I got curious. I opened Burp Suite, started poking around — and to my complete surprise, I discovered **three real-world vulnerabilities** on the site. That moment brought back the confidence I had lost.

Here’s how I found each one — and what I learned from them.

## **Bug #1 :** Payment Tampering — A Business Logic Flaw

While intercepting the payment window using **Burp Suite**, I noticed an interesting parameter in the request: `amount`.

Curious, I started testing how the backend handled this.

- I first changed the amount to `0` — the request was rejected.
- Then I tried a negative value like `-100` — again, rejected.
- Finally, I changed it to a small positive value — just `1`.

To my surprise, the payment gateway updated and showed ₹1 as the amount to be paid.

That confirmed it: the price was being controlled client-side, and the server wasn’t properly validating it. The application was trusting user input for a critical business value.

Of course, I did not complete the payment, as doing so would have been exploitation. Instead, I documented the issue and reported it responsibly to the organization.

**Lesson:** Never trust client-side input for critical data like pricing. Always validate payment details server-side.

## Bug #2 : Unauthorized User Access — IDOR

While viewing my billing summary page after booking, I noticed something interesting in the URL. There was an `id` parameter storing a random alphanumeric string. I tried changing a few characters just experimenting to see what would happen.

To my surprise, the page loaded again — but this time, it showed another user’s billing details.

There were no authorization checks in place. Even though the `id` wasn’t a simple number, the system still relied on it alone to serve up private information — without verifying if the user was allowed to view it.

**Lesson:** Just because an ID is alphanumeric or looks random doesn’t make it secure. Proper access control is non-negotiable for protecting user data.

## Bug #3 : Reflected XSS

While testing the **online ticket booking** section, I came across multiple input fields. Among them, I noticed two in particular — one for `Name` and another for `Place` — that accepted any alphanumeric and special characters without encoding.

To test their behavior, I entered the following script payload in both fields:

`<script>alert(1)</script>`
After submitting the form, I was immediately greeted with two alert pop-ups, one after the other.

This confirmed that both fields were vulnerable to reflected XSS — my input was reflected back in the HTML response and executed instantly, with no input sanitization or encoding.

**Lesson:** Even simple input fields like `Name` or `Place` need proper validation and output encoding. Accepting unrestricted input without escaping can open the door to XSS attacks — even in unexpected places.

Looking back, finding these three bugs wasn’t just luck — it was a result of the time I had spent learning, experimenting, and testing, even when I wasn’t getting results. I had gone through writeups, practiced on labs, and tried to apply what I learned on real applications. It just hadn’t clicked yet.

This experience reminded me that progress isn’t always visible at first. Even when it felt like nothing was working, the skills were building quietly in the background.

What changed everything was one moment of curiosity — and that made me realize I wasn’t stuck or starting from scratch. I just needed that one breakthrough to see how far I’d actually come.

Even though the amusement park didn’t have a formal bug bounty program, they were kind enough to offer a small bounty considering the severity of the bugs and the effort I put into finding and reporting them. I responsibly disclosed all three issues to both the organization and their developer team — because in the end, helping secure real-world applications felt just as rewarding as the bounty itself.

It wasn’t about being an expert — it was about being persistent enough to reach that turning point.
