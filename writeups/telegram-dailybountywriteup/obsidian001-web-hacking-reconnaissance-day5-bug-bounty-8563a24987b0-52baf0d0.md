# Web Hacking Reconnaissance #Day5 Bug Bounty

- **Source URL:** https://medium.com/@OBSIDIAN001/web-hacking-reconnaissance-day5-bug-bounty-8563a24987b0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231108134908/https://medium.com/@OBSIDIAN001/web-hacking-reconnaissance-day5-bug-bounty-8563a24987b0
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4317 (id 4317)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
The first step to attacking any target is conducting reconnaissance, or simply put, gathering information about the target. Recon is important because it’s how you figure out an application’s attack surface. To look for bugs most efficiently, you need to discover all the possible ways of attacking a target before deciding on the most effective approach.

If an application doesn’t use PHP, for instance, there’s no reason to test it for PHP vulnerabilities, and if the organization doesn’t use Amazon Web Services (AWS), you shouldn’t waste time trying to crack its buckets. By understanding how a target works, you can set up a solid foundation for finding vulnerabilities. Recon skills are what separate a good hacker from an ineffective one.

tips : In addition to constructing your own queries, check out the Google Hacking Database *(https://www.exploit-db.com/google-hacking-database/),* a website that hackers and security practitioners use to share Google search queries for finding security-related information.


# **Manually Walking Through the Target**

Before we dive into anything else, it will help to first manually walk through the application to learn more about it. Try to uncover every feature in the application that users can access by browsing through every page and clicking every link. Access the functionalities that you don’t usually use.

For example, if you’re hacking Facebook, try to create an event, play a game, and use the payment functionality if you’ve never done so before. Sign up for an account at every privilege level to reveal all of the application’s features.

I quickly learned that in order for me to have any success then i need to avoid automated tooling to catch the low hanging fruit, that fruit had been already gobbled up by way more seasoned hunters with superior automation setups. People are doing this for a living and have invested time into their automation. I just can’t invest the time to build out something to rival it.

# Google Dorking

Start your bug bounty workflow by using these Google Dorks to gather valuable information about the target domain. Identify potential login portals, sensitive files, and misconfigured servers. When hunting for bugs, you’ll often need to research the details of a vulnerability. If you’re exploiting a potential cross-site scripting (XSS) vulnerability, you might want to find a particular payload you saw on GitHub. Advanced search-engine skills will help you find the resources you need quickly and accurately.

In fact, advanced Google searches are a powerful technique that hackers often use to perform recon. Hackers call this Google Dorking. For the average Joe, Google is just a text search tool for finding images, videos, and web pages. But for the hacker, Google can be a means of discovering valuable information such as hidden admin portals, unlocked password files, and leaked authentication keys.

**Google’s search engine has its own built-in query language that helps you filter your searches. Here are some of the most useful operators that can be used with any Google search:**

1. ***site*** *:* Specifically searches that particular site and lists all the results for that site. By specifying the target site as “.org” and looking for URLs containing “/login.aspx,” this dork identifies potential login portals on .org domains. for example, `site:.org inurl:/login.aspx`
2. ***inurl*** : Searches for a URL matching one of the keywords. its a powerful way to search for vulnerable pages on a particular website. This dork pinpoints servers with the specified URL structure, possibly revealing vulnerable geoserver instances. for example, `inurl:"/geoserver/ows?service=wfs"`
3. ***intitle*** *:* Searches for occurrences of keywords in title all or one. Finds specific strings in a page’s title. This dork targets files with “pass.txt” in their titles and located within directories marked as “index of.” Such files may contain sensitive information like passwords. for example `intitle:"index of" "pass.txt"`
4. ***link*** : Searches for external links to pages or Searches for web pages that contain links to a specified URL. example, `link:"keyword”`
5. ***filetype*** *:* Searches for pages with a specific file extension. This is an incredible tool for hacking; hackers often use it to locate files on their target sites that might be sensitive, such as log and password files. For example, this query searches for log files, which often have the .log file extension, on the target site: *filetype*:log *site*:example.com`filetype:log site:example.com`
6. **Wildcard** *(\*) :* You can use the wildcard operator (\*) within searches to mean *any character or series of characters.* For example, the following query will return any string that starts with *how to hack* and ends with *using Google*. It will match with strings like *how to hack websites using Google, how to hack applications using Google,* and so on: *“how to hack \* using Google.*
7. **Quotes** *(“ “) :* Adding quotation marks around your search terms forces an exact match. For example, this query will search for pages that contain the phrase ***how to hack: “how to hack”.*** And this query will search for pages with the terms ***how, to,*** and ***hack,*** although not necessarily together: how to hack.
8. Or ( | ) : The or operator is denoted with the pipe character (|) and can be used to search for one search term or the other, or both at the same time. The pipe character must be surrounded by spaces. For example, this query will search for how to hack on either Reddit or Stack Overflow: *“how to hack” site:(reddit.com | stackoverflow.com).*
9. Minus ( — ) : The minus operator (-) excludes certain search results. For example, let’s say you’re interested in learning about websites that discuss hacking, but not those that discuss hacking PHP. This query will search for pages that contain how to hack websites but not php: ***“how to hack websites” -php.***

***Tips :*** You can use advanced search engine options in many more ways to make your work more efficient. You can even search for the term Google search operators to discover more. These operators can be more useful than you’d expect. For example, look for all of a company’s subdomains by searching as follows:

You can also look for special endpoints that can lead to vulnerabilities. Kibana is a data visualization tool that displays server operation data such as server logs, debug messages, and server status. A compromised Kibana instance can allow attackers to collect extensive information about a site’s operation. Many Kibana dashboards run under the path app/kibana, so this query will reveal whether the target has a Kibana dashboard. You can then try to access the dashboard to see if it’s unprotected:

**Google can find company resources hosted by a third party online, such as Amazon S3 buckets**

Look for special extensions that could indicate a sensitive file. In addition to .log, which often indicates log files, search for .php, cfm, asp, .jsp, and .pl, the extensions often used for script files:

Finally, you can also combine search terms for a more accurate search. For example, this query searches the site example.com for text files that contain password:

here are some useful Google Dorking commands for bug bounty reconnaissance , i got these all with the help of the chat GPT. Do not forget the master mind ( artificial intelligence ) present in our world. Just ask the AI to create a list of Google Dorking commands for bug hunting . Here’s the list of commands what I’ve Got .

1. site:example.com intitle:“index of”
2. site:example.com filetype:pdf
3. site:example.com inurl:admin
4. site:example.com intitle:“login”
5. site:example.com intitle:“error”
6. site:example.com intitle:“index of” “config”
7. site:example.com intitle:“index of” “backup”
8. site:example.com intitle:“index of” “database”
9. site:example.com intitle:“index of” “log”
10. site:example.com intitle:“index of” “wp-content”
11. site:example.com inurl:“/etc/passwd”
12. site:example.com filetype:sql
13. site:example.com filetype:log
14. site:example.com filetype:conf
15. site:example.com filetype:env
16. site:example.com filetype:swf
17. site:example.com filetype:xml
18. site:example.com filetype:json
19. site:example.com filetype:php
20. site:example.com filetype:txt
21. site:example.com filetype:doc
22. site:example.com filetype:docx
23. site:example.com filetype:xls
24. site:example.com filetype:xlsx
25. site:example.com filetype:csv
26. site:example.com filetype:zip
27. site:example.com filetype:pdf password
28. site:example.com filetype:php inurl:wp-content
29. site:example.com inurl:wp-config.php
30. site:example.com inurl:wp-login.php
31. site:example.com inurl:wp-admin
32. site:example.com inurl:phpinfo.php
33. site:example.com inurl:info.php
34. site:example.com inurl:database.php
35. site:example.com inurl:backup.sq
36. site:example.com inurl:backup.zip
37. site:example.com inurl:phpinfo.php “PHP Version”
38. site:example.com inurl:server-status
39. site:example.com inurl:server-info
40. site:example.com inurl:robots.txt
41. site:example.com inurl:.git
42. site:example.com inurl:.svn
43. site:example.com inurl:.hg
44. site:example.com inurl:.bzr
45. site:example.com inurl:.htpasswd

you can get more commands from the [google-hacking-database](https://www.exploit-db.com/google-hacking-database/) or simply generate with the help of Chat GPT. Plan your attacks by using the information you’ve gathered! Prioritize your tests based on the functionality of the application and its technology . In the next blog i will be Going ahead with the recon part , this time i will cover how to find subdomains , s3 buckets and other useful information about the target . Thanks for reading

Tips : If you are reading this means that you are having a Good Dedicating heart towards the technology and internet . keep it up And don’t Loose this habit of reading .


*I am Going with #100 Days of Bug Bounty to learn and Gain knowledge Along with you all . Here’s the link for #Day1 , #Day2 ,*[***#Day3***](/@OBSIDIAN001/how-the-internet-works-day3-2626842cc50c) and[#Day4](/@OBSIDIAN001/burpsuite-and-traffic-interception-day-4-bug-bounty-1df786ccffb9) *If you think you will become successful overnight or over the week or over a month, this is not a field you should join. Doing bug bounties are very competitive, it might take a year at least to do good in bug bounty. you have to continue your learning, sharing & more and more practice. You must-have curiousness to learn about new things and explore the field on your own. There is huge education content out there for free. Reach out to the hacker community if you need help. And good luck!*

*You can Support my work by Buying me a coffee , Thanks !*

# Preview of #Day6 Bug Bounty Recon Part 2: ( Subdomains and S3 buckets )

Subdomain enumeration is a crucial step in bug bounty hunting that can help you identify potential vulnerabilities in web applications. By discovering subdomains associated with a target domain, bug hunters can expand their assessment scope and uncover potential entry points for attackers. In this blog post, we will explore the importance of subdomain enumeration in bug bounty hunting, how it works, and which techniques and tools can be used to conduct subdomain enumeration. We will also provide examples of how subdomain enumeration can be used to enhance the security of your web applications. So, let’s get started!
