# How I Took Over Two Subdomains

- **Source URL:** https://medium.com/@0xSphinx/how-i-took-over-two-subdomains-a-step-by-step-guide-df5d9eecbb2e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260227123632/https://medium.com/@0xSphinx/how-i-took-over-two-subdomains-a-step-by-step-guide-df5d9eecbb2e
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7104 (id 7104)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Took Over Two Subdomains: A Step-by-Step Guide

## Recently, I successfully performed subdomain takeovers on two different targets. Here’s how I did it:

## Step 1: Subdomain Enumeration

First, I gathered the target domains into a list and used **Subfinder** to enumerate the subdomains:

subfinder -dL input.txt -all -o out.txt


## Step 2: Identifying Live Hosts

Next, I used **httprobe** to identify live hosts from the list of subdomains:

cat out.txt | httprobe | tee online-domains.txt


## Step 3: Detecting Vulnerabilities

I then used **Nuclei** with a specific template to detect potential subdomain takeovers:

nuclei -l online-domains.txt -t nuclei-templates/subdomain takeover/detect-all-takeovers.yaml


You can find the template here: [detect-all-takeovers.yaml](https://github.com/projectdiscovery/nuclei-templates/blob/8b2bc8ab8ef801d4342bb4ec4fedb5460296da29/subdomain-takeover%2Fdetect-all-takeovers.yaml)

## Step 4: Identifying the Vulnerable Subdomain

While reviewing the results, I noticed a vulnerable host pointing to an unregistered **AWS S3 bucket**. This was the entry point for the takeover.

## Step 5: Executing the Subdomain Takeover

To take over the vulnerable subdomain, I followed the steps outlined in [this GitHub guide](https://github.com/EdOverflow/can-i-take-over-xyz/issues/36):

1. Navigate to the S3 console in AWS.
2. Click **Create Bucket**.
3. Set the bucket name to match the source domain (i.e., the domain you want to take over).
4. Complete the bucket creation process by clicking **Next** multiple times.
5. Open the newly created bucket.
6. Click **Upload** and select a file for your Proof of Concept (PoC) (e.g., HTML or TXT). It’s best to name it something other than `index.html`.
7. Under the **Permissions** tab, grant public read access to the uploaded file.
8. After uploading, select the file, click **More**, and choose **Change metadata**.
9. Add the metadata `Content-Type` to reflect the document type (e.g., `text/html` for HTML files).
10. (Optional) If the bucket is configured as a website, switch to the **Properties** tab, enable static website hosting, and set the file you uploaded as the index.

Also this youtube video really helped: [Live Practical Test AWS Subdomain Takeover Using S3 Bucke](https://www.youtube.com/watch?v=dUOqao1ND38)

## Step 6: Success Stories

This method allowed me to successfully take over two subdomains. If you’re interested in more real-world examples, check out these reports from HackerOne where similar S3 bucket vulnerabilities were exploited:

By following this process, you can easily replicate the steps and identify vulnerable subdomains in your own targets.

Happy Hacking!
