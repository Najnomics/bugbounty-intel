# How the cookie crumbls

- **Source URL:** https://medium.com/@collinpotter/how-the-cookie-crumbls-085614ecd0dd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142918/https://medium.com/@collinpotter/how-the-cookie-crumbls-085614ecd0dd
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11260 (id 11260)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How the cookie crumbls

This is a story of a very easy to detect critical vulnerability in Crumblcookies.com authentication flow that went unnoticed for years.

TL;DR — could submit 25 codes per crumbl customer, no bruteforce protection, search space was 10000 codes, per 10,000 requests made you’d get access to about 25 Crumbl accounts leaking full address, email, name, and giving you access to place orders as that user using saved payment methods and purchase gift cards to email to self. Could perform 25 account takeovers in roughly 60–90 seconds.

This setup for this attack is very similar to the following lab by portswigger, except instead of using the bruteforce to attack a single account you are attacking multiple accounts, but the macros are similar enough to get it working.

[https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack)

When Crumbl was notified of this vulnerability, after weeks and several linkedin messages/emails of trying to find the right person, I found someone who had a lot of interest in getting this fixed and actually had it remediated within about 7 days of being notified. Then ghosted me.

This is a problem I have with the Responsible disclosure of vulnerabilities, I had several other issues to report and wanted to keep working with them to help keep Crumbl and its data secure but instead I was left on read and never heard from them again, in all fairness I’m almost certain this was not their call, but the decision of either legal or another executive.

Vulnerability: Lack of brute force protection and complexity lead to mass account takeover

Steps to reproduce: (Using burpsuite)

1. Navigate to [https://crumblcookies.com/login](https://crumblcookies.com/login)

2. Enter any name and phone number (use xxx-555-xxxx numbers for testing as to not flood the SMS service or actual customers)

3. Intercept request 2 and send to intruder (it is a POST request to “services.crumbl.com/auth”)

4. Back in the browser, enter any 4 digit code

5. Intercept the request from step 4 and send it to intruder (it is a POST request to “services.crumbl.com/auth”)

6. On the request with “operationName” set to “RequestLoginCode” in the json

a. Add intruder parameters around the last 4 digits in the “smsPhoneNumber” field (refer to img1.png)

b. Set the attack type to “Sniper attack”

Payloads Tab -

c. Set “Payload type” to “Numbers”

d. in the “From” field type “0”

e. in the “To” field type “9999”

f. in the “Min integer digits” field type “4”

Resource Pool Tab -

g. “Create new resource pool”

h. click the “maximum concurrent requests” box, and enter “100”

Settings tab -

i. Scroll to “Grep — Extract” and click “Add”

j. Highlight the value of the “requestId” (refer to img2.png)

k. Click “Extract from regex group”

l. Click “Ok”

Main tab

m. Click “Start attack”

n. Click “Save”

o. Click “Results Table”

p. “Click “Select none”

q. Select only the last box with the regex created in step 6j

r. Click “Save”


7. On the request with “operationName” set to “ValidateLoginCode” in the json

7a. Add intruder parameters around the values of the “requestId” and “smsCode” fields (refer to img3.png)

7b. Set the attack type to “Cluster Bomb attack”

Payloads Tab -

7c. Select Payload position 1

7d. Select Payload type “Simple list”

7e. Click “Load” and load the txt file you created in step 6r

7f. Under “Payload encoding” uncheck the box by “URL-encode these characters”

7g. Select Payload position 2

7h. Set Payload type to “Simple list”

7i. Add any 5 four digit numbers into the “Payload configuration” field

Main tab

7j. Click “Start attack”

7k. The successful attacks will have different response lengths

Impact: Mass account takeover of crumbl customers, allowing for disclosure of first/last name, full address, last 4 of saved card, order history, and ability to buy gift cards on their accounts gifting them to yourself.

Remediation: 

Need to have:

1. Bruteforce protection

2. Make the login code at least 6 digits long

3. Only allow one session to be created per phone number login process at a time (right now it seems there isnt a limit so you can create multiple attempts per number at a time, up to 4 or 5)

Nice to have:

1. Add a password to accounts instead of only using the phone code to login
