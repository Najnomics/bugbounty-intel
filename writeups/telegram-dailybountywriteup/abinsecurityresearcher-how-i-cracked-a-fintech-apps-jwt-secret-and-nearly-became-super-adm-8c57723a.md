# How I Cracked a Fintech App’s JWT Secret and Nearly Became Super Admin ($3,000–$5,000)

- **Source URL:** https://medium.com/@abinsecurityresearcher/how-i-cracked-a-fintech-apps-jwt-secret-and-nearly-became-super-admin-3-000-5-000-0637bde5aaec
- **Fetched from:** https://medium.com/feed/@abinsecurityresearcher
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Impact — [High](https://nvd.nist.gov/vuln-metrics)

CVSS v3.1 Score — [8.8](https://chandanbn.github.io/cvss/#CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H)

### Summary

When you log into most modern applications, the server gives you a small digital pass called a JWT (JSON Web Token). Every time you perform an action after that, your application sends this pass instead of asking you to enter your password again.

The pass carries details about you, such as who you are and what you are allowed to do. For example:

role: member

So, what stops you from editing your own pass and changing role: member to role: super\_admin?

One thing: a signature.

The server signs each pass with a secret key that only it knows. When your pass comes back, the server checks the signature again. If you tamper with the pass, the signature becomes invalid, and the server rejects it.

The entire system relies on one assumption: nobody can guess that secret key.

And that is exactly where this application slipped.

Note: I discovered this vulnerability while assessing a web application. I cannot disclose the website name because the issue has been responsibly reported and fixed, and I prefer not to reveal domain-specific details for security reasons. To demonstrate the vulnerability safely, I recreated a similar scenario in a controlled local environment.

During a recent security assessment, I was testing a fintech application that handled real customer data. This is the kind of application where a single broken login check does not just expose a profile picture. It can expose money and identities.

Everything looked solid on the surface. Proper login, tokens, and role separation.

But one small detail caught my attention, and following that lead allowed me to forge my own login tokens and, in a test environment, gain access to a Super Admin account.

### Cracking the JWT Secret

After logging in, I started analyzing the application’s requests using Burp Suite.

While examining the JWT, I noticed the application was signing its tokens with HS256, which relies on a single shared secret. That made me suspect the secret might be weak.

My next step was to verify whether the secret could actually be cracked.

For this, I used Hashcat.

I copied the JWT token and pasted it into a file. Then I ran the following command:

hashcat -m 16500 jw.txt wordlist.txt

Since the token used the HS256 algorithm, I chose Hashcat mode 16500.

I let it churn through my custom wordlist.

And bingo, I got the secret key.

At this point, I wanted to verify whether the recovered key could actually be used to forge a valid JWT token.

To verify this, I used the jwt.io website to create my own JWT token. I modified the role claim and signed the token using the recovered secret key.

I then replaced the original JWT token in a request and sent it to the server to check whether the application would accept it.

And surprisingly, it worked.

The server accepted the forged token, allowing me to perform actions with the privileges associated with the modified token.

This meant that anyone who could recover the weak signing secret could potentially forge valid JWT tokens and impersonate users with higher privileges.

### Impact:

- Customer data exposure: Unauthorized access to sensitive customer information.
- Account compromise: An attacker can forge a token for any user and impersonate them.
- Privilege escalation: Escalating privileges from Member to Admin or Super Admin.
- Administrative access: Accessing privileged functions that are never meant to be available to regular customers.
- Financial and reputational damage: Real money could be at risk, along with regulatory trouble and loss of customer trust.

### Recommendations:

- Replace the weak secret with a cryptographically secure random value of at least 256 bits.
- Rotate the old secret and invalidate every token signed with it.
- Enforce server-side authorization checks for Member, Admin, and Super Admin roles. Never trust the role claim alone.
- Treat JWT claims as untrusted input and validate permissions on the server for every request.

### Conclusion:

What started as a simple JWT inspection turned into a serious security issue. The application was using a weak HMAC secret that I was able to recover using Hashcat. With the recovered key, I could modify the JWT payload, change the role from member to super-admin, and sign my own token.

This shows how a small mistake in JWT configuration can lead to serious consequences, especially in applications handling sensitive customer and financial data.

The main takeaway is simple: never use weak JWT secrets, and never rely only on the role defined inside a token. Always enforce proper server-side authorization checks.

A note on severity

I rated this High (8.8) using the CVSS vector above with Scope Unchanged (S:U). If the assessment scope were expanded to the wider client infrastructure, and exploitation demonstrably crossed security boundaries, the rating should be reassessed. A Critical rating is only justified when the demonstrated impact and applicable CVSS metrics actually support it, not by default.
