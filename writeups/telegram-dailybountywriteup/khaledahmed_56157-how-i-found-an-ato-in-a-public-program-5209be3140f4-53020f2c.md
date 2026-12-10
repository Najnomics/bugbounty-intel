# How I Found an ATO in a Public Program

- **Source URL:** https://medium.com/@khaledahmed_56157/how-i-found-an-ato-in-a-public-program-5209be3140f4?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@khaledahmed_56157
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 8760)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How I Found an ATO in a Public Program in Hackerone

…………………………..….……..بسم اللَّه الرحمن الرحيم……………………………………

Hello Hackers,

My name is Khaled Ahmed. I’m a humble bug hunter , and in this write-up, I’d like to share my journey of uncovering a strange yet critical behavior that led to an account takeover (ATO) via an email change bypass.

The adventure started when I noticed that our target program operated two separate domains — one for drivers and one for developers/businesses. At first, it looked like each domain managed its accounts independently. But my curiosity made me wonder if these separate systems might interact in unexpected ways.

### The Discovery

During my initial testing, I registered two accounts on different subdomains:

- **Driver Account:** Registered on example.com
- **Developer Account:** Registered on dev.example.com

While exploring the account settings on the Driver Portal, I discovered that it allowed changing the email address on example.com without any verification—no confirmation email, no validation step. Naturally, this raised a red flag. I wondered: what if I changed the email on my Driver account to the one used in my Developer account? Would the system catch the duplicate?

### The Experiment

### Create Two Accounts:

1. **User1 (Driver Account):** Registered with driver@gmail.com on example.com.
2. **User2 (Developer Account):** Registered with developer@gmail.com on dev.example.com.

*(Note: Both accounts initially had 2FA disabled to simplify the test.)*

Then, I requested a reset link for driver@gmail.com on example.com (later on will know why).

### Email Swap on the Driver Portal:

- I logged into my Driver account.
- In the account settings, I changed the email from driver@gmail.com to developer@gmail.com—the email associated with the Developer account.
- The system accepted the change immediately; no confirmation email was sent, and no error was displayed.

### Triggering the Chain Reaction:

After the email swap, I used the reset link I had requested earlier to reset the password on example.com with the new email, developer@gmail.com. Remarkably, the reset link was still valid!!, so I completed the process.

Now, you might wonder what happened to the developer@gmail.com account on dev.example.com !؟

When I returned to log in at dev.example.com using developer@gmail.com, I was surprised to find that the Developer account was no longer accessible almost as if it had been deleted. The system’s backend, in its attempt to enforce email uniqueness across domains, ended up disabling or removing the Developer account.

### Analysis

The main problem had two parts:

**No Email Verification:**

The Driver Portal allowed users to change their email without any checks. There was no confirmation email or double opt-in mechanism to ensure that the new email truly belonged to the user; hence, any email was accepted immediately.

**Lack of Cross-Domain Check:**

There was no system in place to verify that the new email wasn’t already in use in the Developer Portal. This oversight created conflicting entries in the underlying databases, which led to one account being accidentally removed or disabled when a password reset was triggered.

I reported this bug to the program, but as is often the case, it turned out to be a duplicate. Nonetheless, the experience reinforced for me the importance of verifying critical user input and ensuring robust cross-domain data integrity.

Thank you for reading — stay curious and keep hunting!
