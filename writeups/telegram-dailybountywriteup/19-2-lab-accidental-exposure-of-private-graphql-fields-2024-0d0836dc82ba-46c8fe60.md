# 19.2 Lab

- **Source URL:** https://cyberw1ng.medium.com/19-2-lab-accidental-exposure-of-private-graphql-fields-2024-0d0836dc82ba?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002517/https://cyberw1ng.medium.com/19-2-lab-accidental-exposure-of-private-graphql-fields-2024-0d0836dc82ba
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5872 (id 5872)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 19.2 Lab: Accidental exposure of private GraphQL fields | 2024

## The user management functions for this lab are powered by a GraphQL endpoint. The lab contains an access control vulnerability whereby you can induce the API to reveal user credential fields. To solve the lab, sign in as the administrator and delete the username carlos.Learn more about Working with GraphQL in Burp Suite | Karthikeyan Nagaraj

# Description

The user management functions for this lab are powered by a GraphQL endpoint. The lab contains an [access control](https://portswigger.net/web-security/access-control) vulnerability whereby you can induce the API to reveal user credential fields.

To solve the lab, sign in as the administrator and delete the username `carlos`.

Learn more about [Working with GraphQL in Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/working-with-graphql).

# Solution

**Identify the vulnerability**

1. In Burp’s browser, access the lab and select **My account**.
2. Attempt to log in to the site.
3. In Burp, go to **Proxy > HTTP history** and notice that the login attempt is sent as a GraphQL mutation containing a username and password.
4. Right-click the login request and select **Send to Repeater**.
5. In Repeater, right-click anywhere within the Request panel of the message editor and select **GraphQL > Set introspection query** to insert an introspection query into the request body.
6. Send the request.
7. Right-click the message and select **GraphQL > Save GraphQL queries to site map**.
8. Go to **Target > Site map** and review the GraphQL queries. Notice the following:

- There is a `getUser` query that returns a user's username and password.
- This query fetches the relevant user information via a direct reference to an `id` number.

**Modify the query to retrieve the administrator credentials**

1. Right-click the the `getUser` query and select **Send to Repeater**.
2. In Repeater, click **Send**. Notice that the default `id` value of `0` doesn't return a user.
3. Select the GraphQL tab and test alternative values for the `id` variable until the API returns the administrator's credentials. In this case, the administrator's ID is `1`.
4. Log in to the site as the administrator, go to the **Admin** panel, and delete `carlos` to solve the lab.

A YouTube Channel for Cybersecurity Lab’s Poc and Write-ups

Telegram Channel for Free Ethical Hacking Dumps

Thank you for Reading!

Happy Ethical Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
