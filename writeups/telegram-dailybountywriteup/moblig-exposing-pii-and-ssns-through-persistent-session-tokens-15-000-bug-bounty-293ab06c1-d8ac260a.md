# Exposing PII and SSNs through Persistent Session Tokens — $15,000 Bug Bounty

- **Source URL:** https://medium.com/@moblig/exposing-pii-and-ssns-through-persistent-session-tokens-15-000-bug-bounty-293ab06c1606?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250319145732/https://medium.com/@moblig/exposing-pii-and-ssns-through-persistent-session-tokens-15-000-bug-bounty-293ab06c1606
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9013 (id 9013)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Exposing PII and SSNs through Persistent Session Tokens — $15,000 Bug Bounty

# Intro: Flanking the Application

It all started when a financial services platform ran a **3x campaign on Hackerone**. I was able to find a couple of High severity vulnerabilities in the past for this program, so I was familiar with the platform, the main 

platform was pretty hardened, so I knew I had to take a different approach.

Instead of targeting the main functionalities, I decided to ‘**flank**’ the application — focusing on overlooked endpoints and unconventional attack surfaces. 

The program gives you test credentials, therefore you can directly log into the test environment and spend countless hours in the main application which has hundreds of functionalities and endpoints, this approach doesn’t work that well in situations where a campaign is involved, taking a direct approach means too much ground to cover and probably a lot of other hunters are looking into the same functionalities.

If I were going to find a critical this time, I should attack the application from the sides, what I mean by that is focusing on overlooked endpoints and functionalities that do not come up naturally when looking into the application. I started poking around their application and signup process, looking for the usual suspects — improper authorization, IDORs, or maybe some misconfigured endpoints.

But then, something caught my eye. Since this was a financial company, the signup process was not straightforward, you had to create an application form with your financial information and then submit it for approval. The information in the application included **extremely sensitive PII including SSN, Residential Address, Email, and Employment info.**

# Spotting an Odd Token in the Signup Process

The journey began when I visited the signup page:

`https://example.com/test/apply/information`
I filled in some basic information — name, email, and other details — and clicked “Next.” I had Burp Suite running in the background, capturing all requests.

That’s when I noticed something interesting. The server responded with a **session token** in the `Set-Cookie` header:

`Set-Cookie: redactedSession=d54f59dbr202bb056df90ff55bc1e6611279; path=/`
**Session tokens are always worth investigating.** They hold the keys to user authentication and authorization, and if mismanaged, they can lead to serious security issues.

But what really piqued my interest? It looked like a SHA-1 token and naturally, **this token never expired.** JWT tokens can expire because they include an **“exp” (expiration)** claim within their payload, enforcing a time limit on validity, whereas SHA1 tokens are simply hash values without any built-in expiration mechanism or time awareness.

# Step 2: Investigating the Token’s Behavior

I knew that if this token was leaked in any way, an attacker could **simply apply it as a session Cookie and retrieve sensitive information from the victim.**

I continued the signup process, filling out more personal details. Finally, I reached the last step — **account creation success!** The application redirected me to this page:

`https://example.com/apply/information/?s=success&token=50e3ab903b3a054835d1b2d74c4bbd711278`
See that `token` parameter? That was my session token, **embedded directly in the URL.**

Why is that bad? Because **URLs are often logged, stored in browser history, and even indexed by search engines.** This meant my session token was potentially visible to:

- **Search engines** (if indexed)
- **Third-party analytics services**
- **Server logs that store URL requests**

To confirm my suspicions, I copied the session token and made a simple request:

```
GET /apply/information/test.step.php HTTP/2
Host: example.com
Cookie: redactedSession=50e3ab903b3a050035d1b2d74c4bbd711278
```
Success. **All my personal data was displayed** — Social Security Number, date of birth, home address, email. **No authentication required.**

All I had to do now was try to find exposed tokens.

# Is This Happening in the Wild? (Google Dorking to the Rescue)

At this point, I knew this was serious. But there was still one question left: **Were these session tokens already exposed somewhere?**

To find out, I used the old but gold — **Google Dorking.**

I crafted a simple search query to look for indexed URLs containing the signup path:

`site:example.com /apply/`
And there it was. **I found multiple signup URLs indexed on Google, each containing persistent session tokens.**

I clicked on one of the results, copied the token from the URL, and made a request using it.

It worked. **I had access to someone else’s sensitive information.**

At this moment, I realized **this wasn’t just an edge case — it was actively exposing real user data in production.**

# The Role of the Wayback Machine

At this point, I wondered: **How long has this been happening?**

Enter the **Wayback Machine.** This internet archive keeps snapshots of web pages over time, which means even if a company fixes a vulnerability, old versions might still contain exposed sensitive information.

I searched for archived signup pages on the Wayback Machine:

`https://web.archive.org/web/*/https://example.com/apply/information/*`
Sure enough, I found older instances of the signup URLs — some containing **session tokens that were still valid.**

To search for more exposed URLs in all possible sources like AlienVault, CommonCrawl, etc, I used Gau: [https://github.com/lc/gau](https://github.com/lc/gau)

This proved that this vulnerability had likely existed for **months, if not years and affected hundreds of customers.**

# The Third-Party Data Leak

Just when I thought things couldn’t get worse, they did.

While analyzing my Burp Suite HTTP history, I searched for my session token to see where else it was being sent. That’s when I found **an additional leak**:

My token was being transmitted to **third-party analytics services**, including:

This meant that **external companies unknowingly received authentication tokens** via tracking scripts.

This kind of data exposure is a goldmine for attackers because it allows them to collect leaked session tokens **without even interacting with the site.**

# Impact: Why This Is a Critical Vulnerability

This issue was **severe** for several reasons:

1. **Unauthenticated Data Exposure** — Anyone with a session token could access a victim’s sensitive data, including SSNs, addresses, and dates of birth.
2. **Persistent Session Tokens** — The tokens never expired, meaning an attacker could use a leaked token **indefinitely.**
3. **Public Indexing via Search Engines** — Google was storing these URLs, making them accessible to **anyone.**
4. **Leaked to Third Parties** — Sensitive authentication tokens were sent to analytics providers, widening the attack surface.

**I was awarded a $15,000 bounty for this critical vulnerability.**

# Key Takeaways

# 1. Always Inspect Session Tokens

- Check how they are assigned.
- See if they expire.
- Test whether they can be reused by an attacker.

# 2. Look for Exposed Tokens in URLs

- If you see authentication tokens in query parameters, **that’s a red flag.**
- Try searching for indexed versions of those URLs.

# 3. Use Google Dorking to Find Exposed Data

Some useful queries:

# 4. Don’t Forget the Wayback Machine

- If you suspect a vulnerability, check past snapshots of the site.
- Sometimes, fixing a bug doesn’t erase the historical exposure.

# Conclusion

What started as a simple signup flow analysis turned into the discovery of a **high-impact vulnerability.**

By following **a structured process — inspecting session handling, using Google Dorking, leveraging the Wayback Machine, and analyzing traffic leaks — I was able to uncover a critical data exposure issue.**

For bug bounty hunters, this is a perfect example of **why patience, curiosity, and persistence** pay off. Sometimes, all it takes is spotting a small detail in a URL to unravel something much bigger.
