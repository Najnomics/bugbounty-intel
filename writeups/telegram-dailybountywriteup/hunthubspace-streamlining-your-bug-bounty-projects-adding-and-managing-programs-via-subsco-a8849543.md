# Streamlining Your Bug Bounty Projects

- **Source URL:** https://medium.com/@hunthubspace/streamlining-your-bug-bounty-projects-adding-and-managing-programs-via-subscope-e394acfdf711?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502080858/https://medium.com/@hunthubspace/streamlining-your-bug-bounty-projects-adding-and-managing-programs-via-subscope-e394acfdf711
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7517 (id 7517)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Streamlining Your Bug Bounty Projects: Adding and Managing Programs via SubScope

**Hello everyone!**

I’m excited to introduce a tool I’ve developed for managing domains, subdomains, URLs, and CIDRs. This tool is inspired by the BBRF (Bug Bounty Reconnaissance Framework) and aims to be a more comprehensive solution for reconnaissance and domain management.

This article is divided into multiple sections to cover all aspects of the tool. In this part, we will focus on downloading the tool, adding a program, listing programs, and deleting programs. Let’s get started.

To download this tool, visit my GitHub repository [here](https://github.com/hunThubSpace/SubScope) and clone the project.

`git clone https://github.com/hunThubSpace/SubScope.git && cd SubScope`
You can run the tool with Python, or give it executable permission using `chmod`.

`chmod +x subscope.py`
If you’re using this tool for the first time, it’s recommended to run the application without any parameters. This will initialize and create the database.

`./subscope.py`
**Note:** If the database has already been created, the above command will not create it again.

Let’s take a look at the tool’s help page.

`./subscope.py -h`
Based on the help page, to perform program operations (add, list, and delete), we use the `program` keyword.

`./subscope.py program -h`
**So, what is a program?**

A program can refer to a name, such as a company name, that is used to organize your bug bounty projects. For example, if you want to work on two programs in bug bounty — Tesla and Walmart — each with its own domains, subdomains, and other resources, you can separate them by creating distinct programs.

# Adding Program

For this demo, we will add two programs: **tesla\_wk** and **walmart\_wk**.

```
./subscope.py program add tesla_wk
./subscope.py program add walmart_wk
```
**Note:** If you attempt to add a duplicate program, the script will generate an error.

`./subscope.py program add tesla_wk`
# Listing programs

Now that we have added two programs, you can use the following command to display information about a program:

`./subscope.py program list tesla_wk`
If you use an asterisk (\*) instead of a program name, you can list information about all programs.

`./subscope.py program list \*`
We have included the `--brief` option to display only the program names.

`./subscope.py program list \* --brief`
At times, you might need to know the total number of programs. To accommodate this, we have included an additional option: `--count`, which provides the count of all programs.

`./subscope.py program list \* --count`
# Deleting a program

As you may recall, we have two programs. To delete a program, you can use the following command:

`./subscope.py program delete tesla_wk`
If you want to delete all programs, use an asterisk (\*) instead of a program name like listing subdomains:

`./subscope.py program delete \*`
I have deleted all programs. To continue the tutorial, I will add two programs again. :)

I have included an option, `--all`, for deleting all resources associated with a program, such as domains, subdomains, and more.

`./subscope.py program delete tesla_wk --all`
Why did we include this option?

It’s common to want to delete a program along with all its associated resources. For example, if you worked on the Tesla program in bug bounty but no longer wish to continue, you can use this option to delete the program and all related resources.

If you want to wipe your database of all entries, you can use the following command to delete all programs.

`./subscope.py delete program \* --all`
Thank you for following along in this article. We hope this guide has provided valuable insights into managing your bug bounty programs effectively. With the knowledge you’ve gained, you can now confidently add, list, and delete programs. Stay tuned for the next sections, where we will delve deeper into adding domains and enhancing your overall experience with this tool.

**Happy bug hunting!**
