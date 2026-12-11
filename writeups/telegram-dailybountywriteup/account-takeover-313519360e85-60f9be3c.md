# Account Takeover

- **Source URL:** https://vinay-jagetiya.medium.com/account-takeover-313519360e85?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143038/https://vinay-jagetiya.medium.com/account-takeover-313519360e85
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4053 (id 4053)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Account Takeover

Hello Folks, Vinay Jagetiya(princej\_76) again with another writeup!!!

I will explain how I got account takeover due to authentication failure.

Lets Begin!!!

Site functionality had two type of accounts one is admin and another is general user.

1. Login to admin account.
2. Admin can send invitation to someone for joining his organization on the app.
3. When sending invitation, \<user id> of receiver is leaked in response.

In another browser craft a url as “[https://api.website.com/authentication/signup?invitationId=](https://api.website.com/authentication/signup?invitationId=)\<user id>

(additionally you can play with URL, like replacing signup to reset-password, you might be able to change password without authentication)

It will lead to set password page without any confirmation from actual user.

And the pending requests will be accepted automatically.

Got bounty \*€€€\*

If you like this article you can connect me on:

Twitter: [https://twitter.com/princej\_76](https://twitter.com/princej_76)
