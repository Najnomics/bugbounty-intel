# Pre-Account Takeover via Facebook OAuth Misconfiguration

- **Source URL:** https://nyein-chan-aung.medium.com/pre-account-takeover-via-facebook-oauth-misconfiguration-e16b984b7953?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241004042334/https://nyein-chan-aung.medium.com/pre-account-takeover-via-facebook-oauth-misconfiguration-e16b984b7953
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7456 (id 7456)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Pre-Account Takeover via Facebook OAuth Misconfiguration

.Before we start,I would like to tell you to read writeups,tips,and other senior's knowledge sharings.I read alot of writeups and used them in my finding.

Let's start , A few days ago,I was testing on a BBP,I accidentally found this. My target has a registration page and you can sign up using email or other methods like Facebook,Google,Apple and Wechat.

I clicked facebook icon and try to sign up using Facebook account.It's redirected to the Facebook page where the user can edit access for the target.com that I am trying to sign up.Normally I just submit the request and do nothing.But this time I edit the access for target.com only Name and Profile Photo.

Then I submit the next button,target.com prompt me to link an email address to my account.I checked if there is any email confirmation or not.Luckily there is no confirmation but I can only link unregistered emails.If the email is already registered need to fill password.So I used an email address that is not registered and make a strong password to log in.Successfully created an account with an email that is not mine and need to verify that email for more security.

But what if the email owner create an account on target.com using the email that I created.The email verification will be confirmed and Attacker can access the email owner account using his Facebook.

So I created an account using my Facebook and used one of my email address.Then I created an account again using my email address.My account that was logged in using Facebook was logged out when I login using my email address.

But I can login again using Facebook and the email is now verified. I pre takeover the account. xd :)

Thanks for reading,

Nyein Chan Aung
