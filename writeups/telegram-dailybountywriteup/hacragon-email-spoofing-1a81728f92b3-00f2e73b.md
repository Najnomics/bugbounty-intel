# Email Spoofing

- **Source URL:** https://medium.com/@hacragon/email-spoofing-1a81728f92b3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241102042243/https://medium.com/@hacragon/email-spoofing-1a81728f92b3
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7715 (id 7715)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Email Spoofing

Hello Hackers,

Welcome back to another blog post! Today, we’re diving into Email Spoofing, a bug commonly rated as a P4 or P5 severity. Spotting this vulnerability could earn you a bounty or even a spot in the Hall of Fame!

Let’s break down what email spoofing is and how you can identify it.

**Vulnerability reported: April 2024 | Bounty Awarded: October 2024**

DMARC, which stands for “Domain-based Message Authentication, Reporting & Conformance”, is an email authentication, policy, and reporting protocol. It builds on the widely deployed SPF and DKIM protocols, adding linkage to the author (“From:”) domain name, published policies for recipient handling of authentication failures, and reporting from receivers to senders, to improve and monitor protection of the domain from fraudulent email.

An SPF Record is a type of Domain Name Service (DNS) record that identifies which mail servers are permitted to send email on behalf of your domain. The purpose of SPF record is to prevent spammers from sending messages with forged addresses at your domain.

**Steps to reproduce:**

1. One of the most common and widely used methods to check for missing DMARC Records on a website is through the platform [https://mxtoolbox.com](https://mxtoolbox.com). (Feel free to use any tool to verify.)
2. Navigate to [https://mxtoolbox.com](https://mxtoolbox.com) and select DMARC / SPF lookup.
3. Input the target domain: example.com (Do not include https/http or www).

**Impact:**

Failure to address these vulnerabilities could lead to an increased risk of email spoofing and phishing attacks, compromising the integrity and trustworthiness of email communications. This could result in significant reputational damage, eroding customer trust and potentially leading to long-term business consequences.

**Recommendation:**

1. DMARC vulnerability: p=none, The error message is often the result of not having an enforced DMARC policy. If you have a domain that is set to none, it is vulnerable to phishing attacks. It is recommended that you change your policy to p=reject as soon as possible. To do this, you need to modify your DNS record from p=none to p=reject.
2. It is strongly advised to modify your SPF policy from “softfail” to “hardfail” (ending with “-all”). This change will enforce a stricter policy, instructing receiving mail servers to reject emails that fail SPF authentication, thereby enhancing your domain’s email security posture.

**References:**

1. [https://www.techtarget.com/searchsecurity/definition/email-spoofing](https://www.techtarget.com/searchsecurity/definition/email-spoofing)
2. [https://www.skysnag.com/blog/dmarc-vulnerability/#:\~:text=If%20the%20sender's%20DNS%20contains,how%20accurately%20DMARC%20is%20configured](https://www.skysnag.com/blog/dmarc-vulnerability/#:~:text=If%20the%20sender's%20DNS%20contains,how%20accurately%20DMARC%20is%20configured)
3. [https://www.digitalocean.com/community/tutorials/how-to-use-an-spf-record-to-prevent-spoofing-improve-e-mail-reliability](https://www.digitalocean.com/community/tutorials/how-to-use-an-spf-record-to-prevent-spoofing-improve-e-mail-reliability)
4. [https://hacktify.in](https://hacktify.in)

Wishing you all a Happy Diwali! May this festival of lights illuminate your journey with more thrilling bugs and rewarding bounties! 🪔

Happy hacking! — B|H02
