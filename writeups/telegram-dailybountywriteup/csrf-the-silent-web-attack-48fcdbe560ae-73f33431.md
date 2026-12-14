# CSRF

- **Source URL:** https://h4r5h1t-hrs.medium.com/csrf-the-silent-web-attack-48fcdbe560ae?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221226131415/https://h4r5h1t-hrs.medium.com/csrf-the-silent-web-attack-48fcdbe560ae
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1182 (id 1182)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CSRF: The Silent Web Attack

# CSRF: The Stealthy Web Attack You Need to Know About

If you’re a web developer or security professional, you’ve probably heard of Cross-Site Request Forgery (CSRF). But for the rest of us, this sneaky little attack might be flying under the radar.

So what exactly is CSRF? Simply put, it’s a type of web vulnerability that allows an attacker to trick users into performing actions they didn’t intend to. This could be anything from transferring funds to changing account information. And the scariest part? The user might not even realize they’ve been attacked.

Here’s how it works: imagine you’re logged into your favorite shopping site and an attacker sends you a link to a page that looks completely benign. You click on the link, not realizing that hidden on the page is a form that submits a request to change your account email to one controlled by the attacker. And just like that, your account has been compromised.

# Crafting a CSRF Attack

So you want to pull off a sneaky CSRF attack? Well, it’s not as easy as you might think. There are a few steps involved in constructing and delivering a successful CSRF exploit.

- First things first, you’ll need to have two accounts: one for the attacker and one for the victim.
- In the attacker’s account, go to the “edit profile” section and make a change (like updating your name). While you’re at it, inspect the request in Burp to see what’s going on under the hood.
- Capture the request that contains your edited profile information, and use the “generate CSRF POC” feature in the engagement tools to create a POC.
- Copy the HTML code for the CSRF POC and customize it as needed. Save the file as an HTML or HTM file.
- Open the file in the victim’s browser and see what happens when they click on the “submit” link. If their credentials are updated, it means the site is vulnerable to CSRF attacks.

# How to Bypass CSRF Defenses:

There are several ways that attackers can bypass CSRF defenses:

- **Changing the request method:** An attacker can change the request method from POST to GET in order to bypass validation that only occurs for POST requests.
- **Removing the CSRF token:** An attacker can simply remove the entire parameter containing the token, which may cause the application to skip validation.
- **Using a valid, but unused token:** An attacker can intercept a valid token by dropping the request and using it in their attack.
- **Using their own CSRF token:** If the application is not properly tying the token to the user’s session, an attacker can log in to the application using their own account, obtain a valid token, and then feed that token to the victim user in their CSRF attack.
- **Modifying the token:** An attacker can try to reverse engineer the token, extract it via HTML injection, or switch to a different content type in order to bypass validation. They can also try changing or deleting the last or first character from the token, or altering the referrer header.
- **Bypassing the regex:** If the application is using a regex to validate the referrer, an attacker can try to bypass it by adding additional characters or changing the structure of the URL.
- **Removing the referrer header:** An attacker can try to remove the referrer header by adding `<meta name="referrer" content="never">` in their payload or HTML code.
- **Clickjacking:** If the application is vulnerable to clickjacking, an attacker can exploit this vulnerability on the same endpoint to bypass all CSRF protection.

It’s important to note that these are just a few examples of how attackers can bypass CSRF defenses. As with any security vulnerability, it’s important to stay up to date with the latest techniques and best practices to ensure that your application is properly protected against these types of attacks.

There are several ways to defend against CSRF attacks:

1. **Use a CSRF token:** This is the most effective way to defend against CSRF attacks. The CSRF token should be unpredictable, tied to the user’s session, and strictly validated before any relevant action is executed.
2. **Use SameSite cookies:** These cookies can provide additional protection against CSRF attacks and can be used in conjunction with CSRF tokens.
3. **Validate the referrer header:** This can help ensure that requests are coming from a legitimate source. However, it is not foolproof as attackers can manipulate the referrer header.
4. **Use a CAPTCHA:** This can help ensure that only humans are able to submit requests to your application. However, CAPTCHAs can be difficult for some users and may not be suitable for all applications.
5. **Use two-factor authentication:** This can provide an additional layer of protection against CSRF attacks.
6. **Educate your users:** Make sure your users are aware of the dangers of clicking on suspicious links and encourage them to report any suspicious activity.

Ultimately, the best way to protect against CSRF attacks is to stay vigilant. Use a web application firewall (WAF) and security testing tools to identify and fix vulnerabilities. And always be wary of links and forms that you weren’t expecting. Trust us, it’s better to err on the side of caution when it comes to web security.
