# User ID controlled by request parameter with password disclosure

- **Source URL:** https://medium.com/@codingbolt.in/user-id-controlled-by-request-parameter-with-password-disclosure-98e4f9ebe167?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502074436/https://medium.com/@codingbolt.in/user-id-controlled-by-request-parameter-with-password-disclosure-98e4f9ebe167
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7579 (id 7579)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **User ID controlled by request parameter with password disclosure**

Access Control vulnerabilities

In today’s hyper-connected world, cybersecurity threats are evolving faster than ever before. One of the most overlooked and dangerous vulnerabilities in web applications is the **User ID controlled by request parameters**. When combined with the improper handling of sensitive information — such as **password disclosure** — it can lead to catastrophic breaches, data theft, and loss of user trust.


Let’s explore the mechanics of this vulnerability, how attackers can exploit it to reveal passwords, and how developers can safeguard their applications against such dangerous flaws.


# What Is the User ID Controlled by Request Parameters Vulnerability?

Many web applications use **User ID** passed through URL request parameters to determine which user’s data to display. For example, a URL might look like this:

[https://example.com/profile?user\_id=7890](https://example.com/profile?user_id=7890)

Here, the `user_id` in the request parameter is used to retrieve and display the corresponding user's information. If the application doesn't perform proper authorization checks, an attacker…
