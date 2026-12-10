# Password Reset Flaw

- **Source URL:** https://medium.com/@ahmedelkaliny832/password-reset-flaw-verification-code-exposed-in-the-ui-090522699f7f
- **Fetched from:** https://medium.com/feed/@ahmedelkaliny832
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15042 (id 15042)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*Bismillah. During a recent security assessment of a web platform, I found a flaw in the password reset flow that leads to full account takeover. Here’s a quick look at what I found.*

### Discovery

I started by testing the Forgot Password feature using an email address / phone number that I knew was not registered on the platform. The application responded with a message stating that no account existed with the data provided.

On its own, this is a **user enumeration** issue — it lets anyone check whether a given email or phone number is registered, without authentication.

I then repeated the process with a valid, registered phone number. Instead of the usual flow — where a code is sent over SMS, WhatsApp, or email — I noticed an option on the page that said something like “find out your verification code.” Clicking it displayed the verification code directly in a popup on the same page.

### Attack Flow

1. Submit a registered email or phone number in the Forgot Password form
2. Click the option to reveal the verification code
3. The code is displayed directly in the UI, instead of being sent to the account owner’s email, SMS, or WhatsApp
4. Enter the displayed code in the verification field
5. Set a new password for the account

### Steps to Reproduce

1. Navigate to the Forgot Password page
2. Enter a registered phone number or email
3. Request the verification code
4. Click the UI element that shows the code (instead of checking the account’s email/SMS inbox)
5. Observe the code rendered in a popup on the same screen

6\. Enter the code into the verification field

7\. Set a new password

8\. Confirm the new password and submit

### Verification / Actual Result

The application accepted the code shown in the popup and allowed the password to be reset successfully, without the code ever being delivered to the account owner’s actual email, SMS, or WhatsApp.

Since the verification code’s entire purpose is to prove that the requester controls the registered email or phone number, having it rendered back to the requester in the same UI session defeats that purpose: anyone who can submit a registered identifier can read the code and complete the reset.

### Closing

The password reset flow is often the most sensitive part of an application, since it’s effectively a back door into every account. Combined with the enumeration behavior found earlier, this flaw meant a registered identifier was enough to take over an account, with no need for the victim to interact with anything or for the attacker to access the victim’s inbox or phone.

**Thanks for Reading**
