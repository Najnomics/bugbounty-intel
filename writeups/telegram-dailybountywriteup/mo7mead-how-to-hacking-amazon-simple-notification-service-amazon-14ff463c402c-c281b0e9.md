# How to Hacking Amazon Simple Notification Service @amazon

- **Source URL:** https://medium.com/@mo7mead/how-to-hacking-amazon-simple-notification-service-amazon-14ff463c402c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250318015122/https://medium.com/@mo7mead/how-to-hacking-amazon-simple-notification-service-amazon-14ff463c402c
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9093 (id 9093)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hello, my name is mo7mead, I am ranked among the top 10 Hackers on Amazon in HackerOne this year.

I am sharing a security vulnerability in one of Amazon Web Services.

Amazon Simple Notification Service (SNS) is a fully managed messaging service that enables the publishing, subscribing, and delivery of messages across distributed systems, applications, and services

Learn more: [https://docs.aws.amazon.com/sns/latest/dg/welcome.html](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

In the organization you work for, there is an account for the account owner and there are other users working with him to help him manage things, and each user has specific permissions from the account owner.

I learned that the system uses Amazon Simple Notification Service (SNS) to handle notifications on the mobile application, and I know very well that this service works as a microservices.

The account permissions include managing payments, and the system sends a notification when any payment transfer occurs via a notification in the mobile application.

I created a secondary account to try this service and did not give it any permission to access payments.

I logged in to the secondary user account through the mobile application.

Then I transferred the payment to the bank account through the account owner.

**Boooom** The system sent a notification to the secondary user that the transfer was successful.
