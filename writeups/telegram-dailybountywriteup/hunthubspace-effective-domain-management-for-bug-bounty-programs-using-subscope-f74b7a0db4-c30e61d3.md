# Effective Domain Management for Bug Bounty Programs Using SubScope

- **Source URL:** https://medium.com/@hunthubspace/effective-domain-management-for-bug-bounty-programs-using-subscope-f74b7a0db428?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250803031155/https://medium.com/@hunthubspace/effective-domain-management-for-bug-bounty-programs-using-subscope-f74b7a0db428
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7529 (id 7529)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Effective Domain Management for Bug Bounty Programs Using SubScope

**Hello everyone!**

In the previous part, you learned how to manage programs in [SubScope](https://github.com/hunThubSpace/SubScope), including adding, listing, and deleting them. Now, we will delve into the next crucial step: adding domains to your programs.

Based on the help page, to perform domain operations (add, list, and delete), we use the `domain` keyword.

`./subscope.py domain -h`
As a reminder, in the previous article, we added two programs: **tesla\_wk** and **walmart\_wk**

# Adding domain

I want to add three domains to the **tesla\_wk** program

```
./subscope.py domain add tesla.com tesla_wk
./subscope.py domain add teslamotors.com tesla_wk
./subscope.py domain add ts.la tesla_wk
```
Sometimes, you may want to add an out-of-scope domain to your program. In this case, you can use the `--scope outscope` option to add it. for example I want to add **teslaenergy.services** to tesla\_wk program

`./subscope.py domain add teslaenergy.services tesla_wk --scope outscope`
You may have noticed that the `--scope inscope` option exists. This option is the default when you do not specify a scope in the command.

Now, I want to change the scope of one of the domains:

`./subscope.py domain add ts.la tesla_wk --scope outscope` As you can see, the syntax for changing the scope is exactly the same as that for adding a domain

# Listing domains

We have added four domains to the **tesla\_wk** program. Now, I want to list information about a specific domain.

`./subscope.py domain list tesla.com tesla_wk`
To list all domains associated with **tesla\_wk**, we can use the following command:

`./subscope.py domain list \* tesla_wk`
Why do the timestamps for the `created_at` and `updated_at` columns differ for **ts.la**? The timestamps differ because we changed the scope of **ts.la**. The `updated_at` timestamp reflects the time when this action was performed, which is useful for tracking changes.

If you want to list the in-scope domains, you can use the `--scope inscope` option to list these domains.

`./subscope.py domain list \* tesla_wk --scope inscope`
To list out-of-scope domains, you can use the `--scope outscope` option.

As a reminder, in the program section, we have two options: `--brief` for listing only the names of the domains, and `--count` for returning the total count of domains.

**Note:** When you use a filter (in this case, `--scope`), these options also work and return values based on the applied filter.

```
./subscope.py domain list \* tesla_wk --brief
./subscope.py domain list \* tesla_wk --count
./subscope.py domain list \* tesla_wk --scope inscope --brief
./subscope.py domain list \* tesla_wk --scope inscope --count
```
You can perform above actions on all domains across all programs by simply using an asterisk (\*) instead of **tesla\_wk**.

`./subscope.py domain list \* \* --scope inscope --brief`
# Deleting a domain

To delete a specific domain from a program, you can use the following command:

`./subscope.py domain delete ts.la tesla_wk`
To delete out-of-scope domains from the **tesla\_wk** program, you can use the following command:

`./subscope.py domain delete \* tesla_wk --scope outscope`
You can perform the above actions on all domains across all programs by using an asterisk (\*) instead of **tesla\_wk**. The following command will delete all domains from all programs:

`./subscope.py domain delete \* \*`
Thank you for following along in this article. We hope this guide has provided valuable insights into managing your bug bounty domains effectively. With the knowledge you’ve gained, you can now confidently add, list, and delete domains. Stay tuned for the next sections, where we will delve deeper into adding subdomains and enhancing your overall experience with this tool.

**Happy bug hunting!**
