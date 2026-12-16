# Cloud Hacking

- **Source URL:** https://medium.com/@Kinqdathacker/cloud-hacking-flaws-cloud-level-1-walkthrough-9f966da07e82?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251122030529/https://medium.com/@Kinqdathacker/cloud-hacking-flaws-cloud-level-1-walkthrough-9f966da07e82
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7946 (id 7946)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Cloud Hacking : flaws.cloud level 1 walkthrough

**Introduction**

In the world of cybersecurity, cloud hacking has become a crucial skill as more organizations move their infrastructure to the cloud. Amazon Web Services (AWS) is one of the largest cloud platforms, and misconfigurations within AWS services like S3 buckets often lead to significant vulnerabilities. This exercise demonstrates how simple reconnaissance and enumeration techniques can lead to discovering unsecured cloud resources.

**Running dig and Identifying AWS**

The first step was performing basic domain enumeration. Using the dig command, I queried the domain associated with the flaws.cloud. For those unfamiliar, dig (Domain Information Groper) is a network tool that provides detailed DNS information. Here’s the command I ran:

`dig flaws.cloud`
The results returned some IP addresses and some domains which made me know the target was using AWS as their platform.

but to confirm that I picked one of the IP address and open it in a browser.

The next step was to run nslookup on the address which returned what looked like a domain.

`nslookup 52.92.201.168`
The next step was to look for potential S3 bucket misconfigurations. AWS S3 buckets are designed to store data and files, but if not configured correctly, they can be publicly accessible, allowing attackers to enumerate or even modify their contents.

I decided to run an AWS CLI command to check for open buckets or directories associated with the domain. For example, a simple *‘aws s3 ls’* command with the domain’s IP or URL might give some insight into open directories:

`aws s3 ls s3://flaws.cloud --no-sign-request --region us-west-2`
Something caught my eyes after running this command, *‘secret-dd02c7c.html’*

*check https://aws.amazon.com/cli for the AWS CLI tool installation and syntax*

This gave me an idea on how to manually open the domain in my browser, again I saw the same secret-dd02c7c.html file.

Then I tried curling the directory path to see what could be retrieved from the file

`curl http://flaws.cloud/secret-dd02c7c.html`
A “Congrats message” popped up. This was confirmation that the directory was publicly accessible. More importantly, it suggested that the server may not have proper access controls in place.

And as you know in CTFs seeing a file with the name “secret” means there’ll be some juicy content in it but that wasn’t the case here.

But either way, the fact that it was accessible via a public HTTP request indicated a serious misconfiguration.

If this were a real-world scenario, the consequences could be severe. Unrestricted access to an S3 bucket can lead to:

Sensitive data exposure (e.g., personal, financial, or corporate information).

Potential for data modification or deletion if the bucket is misconfigured to allow write access.

Amplified attack surface for further exploitation, such as discovering access keys or configuration files.

Thanks for reading, I hope you found this helpful :)

follow me on 𝕏 :

Happy hacking!
