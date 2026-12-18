# How I Design My Prefect Bug Bounty Automation(2)

- **Source URL:** https://medium.com/@poetryoflive/how-i-design-my-prefect-bug-bounty-automation-2-f27fc5612d9f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230102233633/https://medium.com/@poetryoflive/how-i-design-my-prefect-bug-bounty-automation-2-f27fc5612d9f
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1222 (id 1222)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Design My Prefect Bug Bounty Automation(2)

So, let’s followed by the previoous article.

# Attempt 2 Rebuild Open Source Tools

This time I decide to reduce development effort, No more from zero, Just going to start by controlling the input and output of the tool, because many tools are run based on the command line mode, few libs are provided for developers to integrate like subfinder, It seems that many tools are not happy to do this.

For example, Amass once had a lib that could be imported, but it was later cancelled. So I still need to read the /cmd folder of these tools to get started. transform their input and output, and use the web framework to change them into resultful api form for calling.

This method greatly reduces the amount of development. I’m excited and prepared to implement it right now, but so I calmed down. because I considered the issue of concurrency.

The original intention of most open source tools is to allow penetration testers to use the command line to run, a process only runs a specific target at a time, and providing a resultful api means that there must be multiple requests coming and executing concurrently. However, tools designed for single-process operation are prone to data writing disorder.

But it didn’t bother me, soon I came up with a solution, I abstract the tool into a class, each class has its own method, and a request is equivalent to creating an instantiated object. everyone runs the objects instantiated by the class and exports their own private data without interfering with each other. It seems that this problem can be solved.

Obviously I underestimated the workload of this idea, because doing so means that you have to modify the original global variables in the tool, and some places even need to be re-implemented.

Otherwise there will be problems such as db conflict and file point conflict. modifying these cariables and refactoring the logic is actually almost the same reimplementing the function, so this step of the attempt has also come to an end.

To summarize the shortcomings of this attempt:

- most open source tools are oriented to single-process command line, and concurrent requests to a single tool are prone to data disorder and operational errors.
- the transformation workload is far more than input and output, and the transformation cost is still high. but the workload is less than that of the first attempt

# Attempt 3 Bash

finally face the reality, I have to admit that running the tool through the bash command is a better solution, but note that I still don’t advocate the use of bash scripts to perform automation, just like many bash scripts on github, the reason is very simple, because the bash script has limited expansion capabilities, cannot dynamically maintain the interaction with the database, and the variable storage is not very friendly. If the script fails to run, the entire process will fail.

```
#!/bin/bash
# Get subdomains and check for HTTP responses
cat rootdomains.txt | subfinder | tee subdomains.txt | httpx | tee httpx.txt
# Brute force all subdomains
cat httpx.txt | while read url; do
dirsearch.py -e php,aspx,asp,txt,bak -u $url | tee ./bruteforce/$url-dirsearch.txt;
done
# Check all domains for open git repositories
cat httpx.txt | while read url; do
if curl $url/.git/config | grep -q "\[core\]"
then echo "Open .git repository at $url" | ./notify.sh
fi
done
# Do another thing
cat httpx.txt | while read url; do
# do another thing
done
Etc…
```
My idea is to use golang’s exec.Command to call the shell to execute tools. In this way, no matter it is python, rust, golang or any other language, it can be run, and I don’t need to modify their code, if they have function updates or fix the bug, I just need to copy their release to my project.

I can run oneforall in this way and get it’s subdomains.

```
resultfile := fmt.Sprintf("/%s_%s.json", domain, time.Now().Format("2006-01-02 15:04:05"))
out, err := exec.Command(pythonPath, oneforallPath, "--target", domain,
                             "--fmt", "json", "--path", resultfile, "run").Output()
```
This way can solves most of the diffculties of the first two attempt well, and can be implemented with golang uniformly, but is still has shortcomongs.

- scan object speed depends on execution speed of open source tool
- open source tool is still run against a singe-process command line, there may still be errors such as conflicts.

This article is introduced here, and follow-up attempts will continue to be written in the following series. next page I will come up with a solution to solve those problem well.

Thanks for reading.
