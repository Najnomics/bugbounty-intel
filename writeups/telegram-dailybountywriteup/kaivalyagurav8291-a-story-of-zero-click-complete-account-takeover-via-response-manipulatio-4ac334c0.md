# A Story of Zero-click Complete Account Takeover Via Response Manipulation

- **Source URL:** https://medium.com/@kaivalyagurav8291/a-story-of-zero-click-complete-account-takeover-via-response-manipulation-7781da0fd041
- **Fetched from:** https://medium.com/feed/@kaivalyagurav8291
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15039 (id 15039)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**And how about you start working on your own dreams instead of others?**

Hello Hackers,

I am Kaivalya Gurav, a self-taught cybersecurity researcher focused on identifying real-world application security vulnerabilities, particularly in fintech and Healthcare web platforms.

So the Website was in the Wealth Management services and I started using the website as a normal user, After conducting reconnaissance, I discovered a signup option available at [https://www.auth.xyz.com/.](https://www.auth.xyz.com/.)

**Setting Up the Test Environment**

1. To exploit this vulnerability, two mobile numbers are required: the attacker’s number (84598XXXXX) and the victim’s number (90213XXXXX) so I quickly created my 2 accounts.
2. Now try to login with the victim’s mobile number. (Remember, while doing bug bounty, you are both the attacker and the victim.)
3. I entered an invalid OTP code, such as “123456” when asked for verification.
4. In Burp Suite, I intercepted the request. I then right-clicked on it and selected “Do Intercept” > “Response to this request.”

**With the response intercepted, the next step was to understand how the application handled different OTP inputs.**

Then I checked the responses for Invalid OTP and (Valid OTP which I got from my first account creation), I noticed a minor change.

The Invalid OTP response was : {"Status":400,"message":"OTP is incorrect!!"} and the valid OTP response was just: {"Status":200}

After modifying the Invalid OTP response to a Valid OTP response, I was able to bypass the OTP.

So that’s it Right, definitely not I chained it with another vulnerability called user Enumeration, This vulnerability allows an attacker to determine whether a user exists in a particular application.

**How I found it:**

- I entered a random number like 9876543210, to which server responded with “The given mobile number or email does not exist”
- And when you enter the number that is registered with the website the server responds with “OTP has been sent to your Mobile number: 90213XXXXX

This confirms that there is a User Enumeration

Wait… There Was Another Way to Bypass the OTP

I thought I had already uncovered the authentication weakness, but during further testing, I noticed something even more concerning.

While testing the OTP verification functionality, I observed that the application also accepted predictable values such as:

- 0
- 000000

#### This bug is called “MASTER OTP”

A “Master OTP Bug” is a critical authentication vulnerability where a single static passcode (such as 000000 ) bypasses One-Time Password (OTP) verification for any user account.

How the Vulnerability Happens

- Leftover debug or staging code. Developers often create a hardcoded “master code” (like STAGE\_VERIFICATION\_CODE) to test login and registration flows without waiting for real SMS or email messages. The bug occurs when this test logic is accidentally left active in the live production environment.

#### Why Should You Add This to Your OTP Testing Checklist?

One thing I learned from this testing experience is that authentication mechanisms should never be tested only with randomly generated invalid OTPs.

Sometimes, the simplest inputs can reveal the biggest security mistakes.

As security researchers, we often focus on complex vulnerabilities such as response manipulation, race conditions, logic flaws and authentication bypasses. But we shouldn’t overlook basic validation checks.

Imagine spending hours testing an authentication mechanism while the application accepts a predictable value like 000000.

That’s exactly why I believe testing predictable OTP values should be part of every security researcher’s authentication testing checklist.

### Remediation

1. **Implement Strict Server-Side OTP Validation:** Ensure OTPs are verified on the server using unpredictable, time-limited codes. Never accept hardcoded or predictable values such as 0 or 000000.
2. **Secure the Authentication Flow:** Enforce OTP expiration, single-use restrictions and rate limiting. Ensure authentication is granted only after successful server-side verification, regardless of client-side response manipulation.

### Impact on the Platform

The vulnerability had a significant impact on the fintech platform because it allowed an authenticated user to bypass the intended OTP verification process and access other users’ portfolios.

This exposed potentially sensitive financial information belonging to other customers, creating a serious **confidentiality and data privacy risk**.

An attacker exploiting this weakness could potentially:

- View other customers’ investment portfolios without authorization.
- Access confidential financial information, potentially damaging customer trust and the platform’s reputation.
- The application allows some premium subscriptions also, the attacker can watch and listen to the premium content for free.

### Key Learnings and Takeaways

This testing experience taught me that authentication vulnerabilities aren’t always complicated. Sometimes, a small validation mistake can expose sensitive information belonging to other users.

Here are a few key takeaways for fellow security researchers:

1. **Never overlook simple test cases:** Always check how applications handle predictable OTP values and invalid inputs.
2. **Don’t trust client-side responses:** Authentication decisions must be enforced and validated on the server.
3. **Look beyond individual vulnerabilities:** Combining findings such as OTP bypass and user enumeration can reveal a much bigger security impact.
4. **Test the complete authentication flow:** Don’t stop after finding an interesting response. Verify whether unauthorized access to protected resources is actually possible.
5. **Think about real-world impact:** In fintech applications, unauthorized access to another user’s investment portfolio is a serious privacy and security concern.

**My biggest takeaway:** Don’t just look for vulnerabilities. Understand the application’s logic, question unexpected behaviour, and always validate the actual impact of your findings.

(Imp note)This wasn’t a bug bounty program. I came across the platform through an ad and thought it had potential, so I started testing it. I also prepared a detailed report with a proof of concept and emailed it to their CTO, but they didn’t see it. I then sent them a direct message on LinkedIn, but received no reply.

Thanks for reading

You can also reach me here:

*LinkedIn* [*Kaivalya Gurav*](https://www.linkedin.com/in/kaivalya-gurav-29157b244/)
