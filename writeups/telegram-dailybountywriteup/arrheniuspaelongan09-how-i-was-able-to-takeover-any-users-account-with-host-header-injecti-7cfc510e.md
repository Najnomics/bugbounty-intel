# How I Was Able to Takeover Any User’s Account with Host Header Injection Attack

- **Source URL:** https://medium.com/@arrheniuspaelongan09/how-i-was-able-to-takeover-any-users-account-with-host-header-injection-attack-b69dac9fabe7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142152/https://medium.com/@arrheniuspaelongan09/how-i-was-able-to-takeover-any-users-account-with-host-header-injection-attack-b69dac9fabe7
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2032 (id 2032)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Was Able to Takeover Any User’s Account with Host Header Injection Attack

Hey folks!

Qchad here again. In this blog post, I want to share how I was able to take over a user’s account using host header injection. I found this bug a long time ago, in the middle of 2022.

*So, what is host header injection?*

The HTTP host header injection is an attack in which a malevolent actor tampers with the host header in a client request. This misleads the virtual host or intermediary system to serve poisoned content to the client in the response.

*Are Host header attacks dangerous?*

Host header injections can potentially be dangerous as they may lead to a poisoned web cache or poisoned password reset functionality. Luckily, they are easily prevented with the proper server configuration. I’ll tell you at the end of this story :D

**Lets go to the main story….**

I visited a website that provides online classes for learning how to play video games. If you are a gamer or a Dota 2 player, you may know this website. When visiting the website, we are directed to create an account first. I then created an account and logged in. I then decided to test whether the website had a security vulnerability out of curiosity.

First, I tried to play on the login page and tried things like rate-limiting, SQL injection, and cross-site scripting but did not find any results. I did not give up, then I tried on the forgot password function. I then entered an email that had been registered before.

Then I intercepted the sent request using Burp Suite.

The request will look like this:

Add the X-Forwarded-Host parameter and your own server. Here I use the collaborator burp. And the final request will look like this:

And then forward the request. The change password will be sent to the email:

Open or click the link and check the Burp collaborator client. Here you can see that we received the token for the password change:

Now after we have the token, we can go to the password reset page with a link like this:

[https://redacted.com/api/password/reset/**token that we have before**?email=qchad0909%40gmail.com](https://api.gamerzclass.com/api/password/reset/3e1e4bebd221c6137e021f7efe00f6b004726bab4e8651bbbb3ecb5ba788d432?email=qchad0909%40gmail.com)

And now, we will be directed to the password reset page:

Now we can change the password with our new password. And BOOM! It’s an Account Takeover!

After I found this bug, I immediately tried to contact the owner of the website, but until today there has been no response, and the bug is still not fixed and can still be exploited. But it’s okay, at least we learn something, right? Haha

*How to prevent..*

1. **Validate and sanitize input** : Ensure that the host header in the HTTP request is validated and sanitized before it is processed by the server. This can prevent malicious input from being executed.
2. **Configure your web server** : Configure your web server to only recognize the intended host name and to ignore any additional host headers. This can help mitigate this type of attack.
3. **Implement secure coding practices** : Use secure coding practices to prevent injection attacks, such as input validation, output encoding, and using parameterized queries.
4. **Implement network security measures** : Implement network security measures, such as firewalls, to help prevent attackers from gaining access to your server.
5. **Stay up-to-date with security patches** : Keep your web server and applications up-to-date with the latest security patches to ensure that any known vulnerabilities are addressed.

So, thanks a lot for reading it till the end. I hope you will find this article interesting. Cya!

Happy hunting all! :)
