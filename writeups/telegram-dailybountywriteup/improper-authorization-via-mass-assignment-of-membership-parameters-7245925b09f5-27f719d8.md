# Improper Authorization via Mass Assignment of Membership Parameters

- **Source URL:** https://ahmedtamer0.medium.com/improper-authorization-via-mass-assignment-of-membership-parameters-7245925b09f5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250904093211/https://ahmedtamer0.medium.com/improper-authorization-via-mass-assignment-of-membership-parameters-7245925b09f5
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7160 (id 7160)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Improper Authorization via Mass Assignment of Membership Parameters

I was testing my friend's authentication web app and found this interesting vulnerability I wanted to share.

It is now fixed and I got the permission to publish this writeup so here we go.


The vulnerability arises because of the authentication flow in this app, as my friend had two databases, one for the authorization process with all the security measures and the second for the final verified account users.

The authentication goes as follows you first sign up normally then you’re added to the two databases but with the parameter verified set to false.

The point is the second database is nothing but a receiver of data that expects only the first database's responses the first database is the one doing all the authentication so it should be safe right?

**BUT** actually, the response of signup of the first database is being sent through me 😈, so here are the steps I took with the thinking process.

After spending two days surfing the website to gather all the functions that should be tested and understand the flow of it, I tested many of them but found nothing.

So as I said I noticed that there are two endpoints one for auth and one for users, they get sent after each other when signing up so I intercepted them both and started looking for interesting parameters

as you can see it took the response of the first endpoint and sent it to the second endpoint.

I changed the false values of the parameters verified and email-verified into true and it did work “My friend told me while discussing that there were so many verified users with weird emails like gg@gg.com which I made that are verified” I tried also to change the membership value to true or 1 or pro but it didn’t work

but the problem here is login requires passing through the authentication database which I need to get my access token for the email, I tried forging a new access token but couldn’t get it so I still have no impact for now as I still can’t access my verified account, I need to think of another method to login or find another impact that isn’t about verification.

an idea that I got, what if I made a premium account, got the membership details, and made a new account with them would it work?

It worked! now we can make as many premium accounts as we want with only one membership, after activating the email normally to pass the login page we sign in and see the pro membership, we also can pollute the verified-users database with fake verified accounts but with no way to access it.

the multiple database was information given to me after the testing by my friend while we were discussing the vulnerability
