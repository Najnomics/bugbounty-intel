# How I Earned My First Bug Bounty Reward of $600

- **Source URL:** https://medium.com/@zikola1/how-i-earned-my-first-bug-bounty-reward-of-600-14c268f94bbd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241122234012/https://medium.com/@zikola1/how-i-earned-my-first-bug-bounty-reward-of-600-14c268f94bbd
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4978 (id 4978)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Earned My First Bug Bounty Reward of $600

Hello Hackers,

This is my first time writing a write-up. Today i will write about how i got my first valid report and reward in Public program in bugcrowd

Allow me to introduce myself briefly, I am abdulrahman ([https://www.linkedin.com/in/abdulrahman-badawi/](https://www.linkedin.com/in/abdulrahman-badawi/)), a Penetration Testing, Bug Bounty Hunter, and CTF player from Egypt. My journey in cybersecurity began with bugbountyhunter.com in two months, where I found more than 20 bugs. Additionally, I joined platforms such as Hack The Box, PortSwigger, and others to further enhance my skills.

Welcome to my first bug bounty write-up about a Broken Access control lead to decrease amount of subscription.

At the beginning of the real world Bug Bounty, it was a bit difficult. It took me two months to find the first bug and because of his advice, “Click on everything and then look at the http history in the burp.”

**Introduction:**

was offering some features to subscribers to the site, and after I clicked on everything and reviewed the http history, I said, “Why don’t I get these features for free,” so I searched for anything related to these features.

**So let’s Start**, I can’t disclose any information about the target yet, because the report is not disclosed but we can call it: `redacted.com`

When testing the subscription purchase process on the site I found that there is a parameter called “productType”, The first thing that came to my mind was to change my number in order to see that there were other hidden products that I could subscribe to.

I quickly sent this request to the Burp intruder to guess the numbers from 1 to 100 as a start

After completing the work on intruder, I found many products on the site that were not visible to the user “productType” “20/22/21/23/24/12/8”

The only subscription to the site was $35.99 for 1 year //\\ productType: 14

After changing the productType to the numbers that were discovered, we get the product at a much lower price with the same features as the main product

1. $23.88 for 1 year //\\ productType: 24
2. $11.99 for 1 year //\\ productType: 22
3. $5.99 for 1 year //\\ productType: 21

Of course, you will now say: How will you know that these prices or hidden products are purchasable? This is what was on my mind Will I pay with my Visa, and I do not know if this price is real or not?

of course not

Fortunately for me, there was a payment method via PayPal. I clicked on it to see if this amount would be transferred to PayPal or if the customer would be rejected.

If he transfers the amount to the PayPal payment method, this indicates that I can buy it

Guess what….

So we have been able to reach products at the lowest possible cost and products hidden from the user that may lead to subscribing to the site at lower costs, which leads to a huge financial loss for the company.

**Steps to reproduce:**

1. log in with any account and click upgrade account from the settings
2. with burp or any other proxy intercept the request
3. change the product type from 14 the default package to 20/22/21/23/24/12/8 it will change the user subscription type and price

## tips :

Always look at the subscription request on the site, and if there is a Product ID, Product Type, or V2, change the numbers.

## If you found the write-up insightful, feel free to share it !

*Thanks for reading, and see you soon for a new write-ups.*


*Contact :*

*LinkedIn :* [https://www.linkedin.com/in/abdulrahman-badawi/](https://www.linkedin.com/in/abdulrahman-badawi/)

twitter *:* [https://twitter.com/zikolaasec](https://twitter.com/zikolaasec)
