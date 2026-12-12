# 19.1 Lab

- **Source URL:** https://cyberw1ng.medium.com/19-1-lab-accessing-private-graphql-posts-2023-75f2cfbf3285?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002106/https://cyberw1ng.medium.com/19-1-lab-accessing-private-graphql-posts-2023-75f2cfbf3285
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4313 (id 4313)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 19.1 Lab: Accessing private GraphQL posts | 2023

## The blog page for this lab contains a hidden blog post that has a secret password. Find the hidden blog post and enter the password We recommend that you install the InQL extension before attempting this lab. InQL makes it easier to modify GraphQL queries in Repeater and enables you to scan the API schema | Karthikeyan Nagaraj

# Description

The blog page for this lab contains a hidden blog post that has a secret password. To solve the lab, find the hidden blog post and enter the password.

We recommend that you install the InQL extension before attempting this lab. InQL makes it easier to modify [GraphQL](https://portswigger.net/web-security/graphql) queries in Repeater, and enables you to scan the API schema.

For more information on using InQL, see [Working with GraphQL in Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/session-management/working-with-graphql).

# Solution

1. Capture the request of a Blog post
2. Notice that the http history under the proxy tab contains a graphql request which has a Query with parameters
3. Send the request to Repeater
4. Now change the **id**
**3**
 and also add **postPassword**
5. Send the request
6. Copy the contents of the responses `postPassword` field and paste them into the **Submit solution** dialog to solve the lab.

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
