# Business Logic Vulnerabilities or Application Logic Vulnerabilities or simply “logic flaws”

- **Source URL:** https://medium.com/@zodiacHacker/business-logic-vulnerabilities-or-application-logic-vulnerabilities-or-simply-logic-flaws-d88d7c3fd5a1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905223809/https://medium.com/@zodiacHacker/business-logic-vulnerabilities-or-application-logic-vulnerabilities-or-simply-logic-flaws-d88d7c3fd5a1
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10481 (id 10481)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Business Logic Vulnerabilities or Application Logic Vulnerabilities or simply “logic flaws”

Business logic vulnerabilities, also known as application logic vulnerabilities, refer to security flaws or weaknesses in the logical flow and processing of an application’s business rules. These vulnerabilities occur when the implemented logic does not adequately address potential threats or when the logic itself is flawed, allowing attackers to exploit the system for malicious purposes.

Logic flaws are often invisible to people who aren’t explicitly looking for them as they typically won’t be exposed by normal use of the application. However, an attacker may be able to exploit behavioral quirks by interacting with the application in ways that developers never intended.

## HOW TO CHECK AND EXPLOIT:

### 2FA broken logic: Excessive trust in client-side controls

This lab’s two-factor authentication is vulnerable due to its flawed logic. To solve the lab, access Carlos’s account page.

- Your credentials: `wiener:peter`
- Victim’s username: `carlos`

Let’s login as wiener.

We will get a 2-FA code in the email.

So let’s intercept the traffic in the 2-FA verification page, and change the verify parameter to Carlos. Now Carlos will receive the variation code in his email.

Now let’s use Burp Intruder to Brute force the verification code of Carlos

```
POST /login2 HTTP/2
Host: 0a93005903e63c1880fb765c008300dc.web-security-academy.net
Cookie: session=xGUtUrj5tPy1eQHerllh3FsbVenaw7Sw; verify=carlos
......
mfa-code=§4546§
```
Now check the status code of the attack when we get a 302 it is the status code of Carlos.

## High-level logic vulnerability:

This lab doesn’t adequately validate user input. You can exploit a logic flaw in its purchasing workflow to buy items for an unintended price.

In the add to cart function the POST request takes parameters:

`productId=1&redir=PRODUCT&quantity=1`
What if we change the quantity to “ -1 “.

Now let’s buy a jacket which is costly.

Now let’s buy a Lightweight “l33t” Leather Jacket worth $1337.00 for just $9.80.

This happened due to failure to handle unconventional input.

## Inconsistent security controls

Access the admin panel

There is a register section. So let’s register as admin:admin with our email.

Now there is an option to update the email. There is a line “If you work for DontWannaCry, please use your @dontwannacry.com email address” in the register page.

So if we change the email to “admin @dontwannacry.com” we can access the admin portel.

## Flawed enforcement of business rules

Logic flaw in its purchasing workflow. 

Add item to cart and apply Coupon code:

Signup to the newsletter option at bottom to get another coupon code:

Apply the codes:

Now apply it again and it works:

This is the flaw.

## Inconsistent handling of exceptional input

In the email section give a long email address.

After registering log in as the user.

The last part of the email is not complete so there is a limit, count it.

The limit is 255 characters.

To login as admin our email should be “ @dontwannacry.com”.

So in this case we can give our email in this format: “\<check-my-youtube-channel…..>@dontwannacry.com.exploit-0a2f000804b65564840d2b56012a00ea.exploit-server.net”, where this part character count is 255 “\<check-my-youtube-channel…..>@dontwannacry.com”

Now add the last part:

Now our email is \<email>@dontwannacry.com, so we are logged in as a DontWannaCry user. Now we can access the admin panel.

## Weak isolation on dual-use endpoint

There is a section to change the password, so lets check how the request goes in burp.

So we change the username to “administrator” and remove the section “current-password” and sent the request.

We changed the password of administrator. This is because of the flawed assumption about the user’s privilege level based on their input.

## Insufficient workflow validation

To buy a costly item in low price. Frist select an item we can afford and place order to check how it works.

When the order is placed it is redirected to :

Now add oru costly item to cart and place order. Intercept the traffic and change the top section from this:

To this:

And the order is placed with out any cost.

## Authentication bypass via flawed state machine

When user login they are redirected to a “/role-selector ” page.

What if we avoid this step.

Use burp to intercept the traffic and drop the request made to “/role-selector”.

Now remove this section from the url and reload the page to access the admin page.
