# Introduction to API Testing — Mass Assignment vulnerabilities

- **Source URL:** https://medium.com/@harry.hphu/introduction-to-api-testing-mass-assignment-vulnerabilities-1643f75d1d20?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240222195728/https://medium.com/@harry.hphu/introduction-to-api-testing-mass-assignment-vulnerabilities-1643f75d1d20
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5323 (id 5323)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Mass assignment, also known as auto-binding, occurs when request parameters are automatically bound to internal object fields by software frameworks. This unintended consequence may lead to the application supporting parameters that were never intended to be processed by the developer.

Identifying Hidden Parameters

To identify hidden parameters created by mass assignment, manually examine the objects returned by the API. Consider an example where a PATCH request allows users to update their username and email PATCH /api/users/

To test whether we can modify id and isAdmin, we can try changing their values and see how the application responses.

We can also try sending PATCH request with an invalid value. This may give us a hint on the application’s logic.

Exploiting the vulnerability

Now that we’ve identified the parameter, we can try isAdmin to another user to see if we can gain unintended admin privileges.

To confirm the success of exploiting the vulnerability, browse the application with the updated user privileges. If the user is granted admin privileges, it indicates a mass assignment vulnerability that could lead to unauthorized access.

Conclusion

Mass assignment vulnerabilities pose a significant threat to web applications, allowing users to manipulate parameters beyond their intended scope. By understanding how to identify hidden parameters and systematically testing for these vulnerabilities, developers and security professionals can fortify their applications against potential exploitation.

Please clap if you like this post. And don’t forget to follow me for me Cybersecurity content.
