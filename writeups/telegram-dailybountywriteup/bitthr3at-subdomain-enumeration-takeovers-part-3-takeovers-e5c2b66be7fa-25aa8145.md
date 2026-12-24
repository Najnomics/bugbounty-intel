# (Part-3

- **Source URL:** https://medium.com/@bitthr3at/subdomain-enumeration-takeovers-part-3-takeovers-e5c2b66be7fa?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501143438/https://medium.com/@bitthr3at/subdomain-enumeration-takeovers-part-3-takeovers-e5c2b66be7fa
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7474 (id 7474)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Subdomain Enumeration & Takeovers 

(Part-3: Takeovers)

In this final part, we will be using the subdomains we gathered from the previous parts along with some additional methods to identify subdomain takeovers.

Before we dive into the process of identifying subdomain takeovers, it’s important to have a basic understanding of what subdomain takeover is.

In simple terms, a subdomain takeover occurs when a subdomain (for example, api.example.com) points to a third-party service (such as 2yrtu.testpages.com) that is no longer being used by the company. This situation creates a vulnerability because anyone could potentially claim the third-party subdomain and use it to host their own content or conduct malicious activities.

To better understand this concept, refer to the diagram below.

For clarity, let’s break down the above illustration into smaller parts.

Initially, you have the root domain (example.com) and its subdomains (app.example.com, api.example.com, dev.example.com).

Certain subdomains, like “app.example.com” and “api.example.com,” have associated CNAME records. A CNAME record is a type of DNS record that directs traffic from one domain or subdomain to another.

If the subdomain specified in the CNAME record, such as “test.something.com” or “2yrtu.testpages.com,” does not resolve or is not linked to its parent subdomain, and if the external service associated with it allows anyone to claim it, then it is considered a subdomain takeover. This means that the subdomain can potentially be claimed and used by someone else for malicious purposes.

# Why CNAME?

You might wonder why businesses point their subdomain to another subdomain of an external service. The most common reason is that companies often use external services like Shopify, GhostCMS, Readthedocs, or Wordpress to create their websites instead of building them from scratch. These services generate a website for them and provide them with a subdomain, such as “mycompany.shopify.com” or “mycompany.wordpress.com”.

Similarly, when companies use external storage or deployment services like AWS S3 or Azure, these services generate a subdomain under their own domain, such as “amazonaws.com” or “cloudapps.net”. The companies then map these subdomains to their own subdomains using CNAME records.

However, if a company deletes or removes these external services and fails to remove them from the CNAME record of their own subdomain, anyone can claim that subdomain. For example, if a company deletes an S3 bucket linked to “cdn.example.com” but fails to remove it from the CNAME record of “cdn.example.com,” then anyone can potentially claim it and use it for malicious purposes.

# Now that we’ve established the “WHAT” of subdomain takeovers, it’s time to investigate the “HOW.”

# How?

The process of identifying subdomain takeovers relies on a simple strategy known as “send and match.” This involves sending a request (either DNS or HTTP) to the target subdomain and matching the pattern of a record that does not exist or has expired.

A community-built repository called “[Can I Take Over XYZ](https://github.com/EdOverflow/can-i-take-over-xyz)” maintains a list of these patterns, and we will use a tool that has all these patterns configured.

# The Tool

Nuclei is a powerful tool that can help detect subdomain takeovers. It supports both HTTP and DNS-based matching and has a large community contributing to its development. With the most signatures available compared to other tools, it is widely considered the best option for this task. All Nuclei templates related to subdomain takeovers have a tag called “takeover.” With this tag, we can use the Nuclei command to scan for takeovers exclusively.

# Techniques

There are two primary techniques to perform subdomain takeover identification:

1. Using a list of already acquired subdomains from passive or active enumeration and passing it to Nuclei.
2. Generating subdomains on-the-fly and passing them to Nuclei

A single Nuclei command with a list of subdomains is all that is required for this task.

**Technique-1**

Running a single Nuclei command with a list of subdomains is all that is required for this task.

`nuclei -l subs.txt -tags takeover`
**Technique-2**

First, we must prepare a list of possible subdomains using the [best-dns-wordlist.txt](https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt) list and the sed tool. The following command will generate a list of subdomains in the format “word.tesla.com,” using the words in the “best-dns-wordlist.txt” file, and redirect the output to a new file called “possible\_subs\_list.txt.”

`cat best-dns-wordlist.txt | sed -e ‘s/$/.tesla.com/’ > possible_subs_list.txt`
Now, use the same Nuclei command as used in Technique 1:

`nuclei -l possible_subs_list.txt -tags takeover`
Similarly, you can append your previously generated permutated list to this possible subdomains list to cover an even broader range of potential subdomains.

In this way, we will also cover those subdomains that were not resolved during the active enumeration process, ensuring they are still analyzed for potential takeover risks.

# Case Study

In this section, we’ll explore a case study that demonstrates a successful subdomain takeover. We will cover the entire process, from identifying the affected subdomain to claiming it.

Our first goal was to identify a vulnerable subdomain. We could have used Nuclei, as previously mentioned, but for this case study, we decided to use the “Subjack” tool due to the limited takeover templates in Nuclei at that time. However, it’s important to note that Subjack is currently not frequently maintained and has an outdated fingerprint file.

When we visited the affected subdomain, we encountered a “not resolved” error, specifically the NXDOMAIN error. This type of error is often associated with potential Azure service takeovers.

After examining the DNS records, we discovered that the CNAME pointed to a third-party service, specifically Azure (cloudapp.net). This Azure service enables users to upload their code to the cloud, with Azure handling the remaining deployment tasks.

`dig -t A app.example.com`
We referred to “[Can I Take Over XYZ](https://github.com/EdOverflow/can-i-take-over-xyz)” to find the appropriate document for deploying content to the identified service. This led us to the Azure Cloud Service portal screen, which provided practical insights into the subdomain takeover process.

On the Create Cloud Service screen, Azure requested the DNS name of our service. We entered the name from the CNAME record of the affected subdomain, and Azure confirmed that the DNS name was available for claiming.

The availability of this DNS name was likely because the target company had previously deployed an Azure cloud service and added it to their subdomain’s CNAME record. However, they later removed or deleted that service and neglected to remove the CNAME entry from the subdomain, providing us with an opportunity to claim it.

We can compare this to a non-vulnerable subdomain (powerbi.microsoft.com) pointing to the same service (cloudapp.net). The DNS record status of this subdomain indicates “NOERROR” instead of “NXDOMAIN.” Attempting to claim this CNAME would result in an error stating “DNS name must be available.”

When claiming the subdomain, we referred to the respective document and learned that cloudapp.net is a deployment service that requires code to be written and deployed. We developed a C# application by following a general Azure Cloud Service deployment tutorial found online.

We created a sample page displaying “Unauthorized Access, Your IP has been recorded” and deployed the compiled files to the cloud service, following the tutorial’s instructions.

After a successful deployment, we gained control over the content displayed on the vulnerable subdomain. At this point, an attacker could potentially execute various malicious actions, such as stealing sensitive information, launching phishing attacks, distributing malware, redirecting users to harmful websites, and obtaining unauthorized access to other parts of the target’s network.

# Conclusion

In conclusion, subdomain takeovers are a significant security risk that organizations must address to protect their online presence and sensitive information. In this article, we dive into the concept of subdomain takeovers, the reasons behind their occurrence, and the methods used to identify and claim vulnerable subdomains.

Although we only discussed one service’s complete exploitation from identifying to claiming the subdomain, this similar approach can be used against all 70+ services to check for subdomain takeovers. By utilizing tools like Nuclei, and following the outlined techniques, we can effectively identify and report subdomain takeover vulnerabilities.

For more information on each service’s exploitation, please visit the “[Can I Take Over XYZ](https://github.com/EdOverflow/can-i-take-over-xyz)” repository.
