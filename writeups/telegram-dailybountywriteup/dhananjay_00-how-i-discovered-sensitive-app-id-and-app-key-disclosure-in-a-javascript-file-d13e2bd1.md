# How I Discovered Sensitive App_ID and App_Key Disclosure in a JavaScript File and Earned $150

- **Source URL:** https://medium.com/@dhananjay_00/how-i-discovered-sensitive-app-id-and-app-key-disclosure-in-a-javascript-file-and-earned-150-ad3fb7f942bc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250302091805/https://medium.com/@dhananjay_00/how-i-discovered-sensitive-app-id-and-app-key-disclosure-in-a-javascript-file-and-earned-150-ad3fb7f942bc
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7646 (id 7646)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Discovered Sensitive App\_ID and App\_Key Disclosure in a JavaScript File and Earned $150

Hello, everyone! 👋

I’m [**Dhananjay Pathak**](https://x.com/dhananjay_00), a passionate security researcher, and today, I’m excited to share a recent vulnerability I discovered in a public program related to **Information Disclosure** or **Sensitive Data Exposure**. In this blog post, I’ll walk you through the entire process I used to uncover exposed Sensitive Authentication Credentials.

**Vulnerability Summary**: While looking at the target application’s JavaScript file, I found a URL that included the `App_ID` and `App_Key` parameters. By accessing this URL, a JSON file was downloaded, which contained sensitive information related to the target.

Let’s dive into the step-by-step process of how I discovered this vulnerability!

# Target: [www.target.com](http://www.target.com/)

For the sake of this example, let’s assume the target is [**www.target.com**](http://www.target.com/).

# Step 1: Subdomain Enumeration

The first step is to find all possible subdomains associated with the target. I recommend using multiple tools for subdomain enumeration to ensure comprehensive coverage.

Here are the tools I used:

```
sublist3r -d target.com -v -o ~/target/sublister_subdomains.txt
subfinder -d target.com -o ~/target/subfinder_subdomains.txt
amass enum -passive -norecursive -noalts -d target.com -o ~/target/amass_subdomains.txt
```
# Step 2: Merging and Sorting Subdomains

To avoid duplicates and consolidate all the subdomains into one file, we can merge and sort the results.

`cat ~/target/subfinder_subdomains.txt ~/target/sublister_subdomains.txt ~/target/amass_subdomains.txt | anew ~/target/all_subdomains.txt`
# Step 3: Checking for Alive Subdomains

Once we have the subdomains, it’s time to check which ones are actually alive and responding. For this, I used **HTTPX**, a tool designed to filter live subdomains efficiently.

`httpx -l ~/target/all_subdomains.txt -o ~/target/live_subdomains.txt`
# Step 4: Finding Endpoints️

Now that we have the live subdomains, we need to find all possible endpoints.

`waybackurls ~/target/live_subdomains.txt > ~/target/waybackurls.txt`
# Step 5: ️Grepping JavaScript Files

Now that we’ve identified live subdomains and started finding endpoints, the next step is to gather all JavaScript files.

`cat ~/target/waybackurls.txt | grep "\.js$" > ~/target/javascriptt.txt`
# Step 6: Using **Mantra** to Analyze JavaScript Files

Now that we have all the JavaScript files listed in `javascript.txt`, we can use a tool like **Mantra** to automatically extract interesting information, such as sensitive data, API keys, secrets, endpoints, or other security-relevant content from these files.

`cat ~/target/waybackurls.txt | mantra`
# 🚨 The Discovery Moment

After running **Mantra** on the collected JavaScript files, I discovered that one of the `.js` files contained keywords `app_id` and `app_key` with their corresponding values. Upon analyzing this JavaScript file further, I identified a URL within the script that included these parameters:

When I opened the URL in a new browser tab, a JSON file was downloaded. After reviewing the contents of the JSON file, I found that it exposed private information, including: Participant details , Event data , Other sensitive information related to the target.

# Report Submission on HackerOne

After submitting the report on **HackerOne**, detailing the exposed `app_id` and `app_key` in a JavaScript file and the sensitive data accessible through a URL, the report was reviewed. A few days later, it was successfully triaged, confirming the issue as a valid vulnerability due to the exposure of private information.

If you enjoyed this write-up and found it useful, don’t forget to follow me on [Twitter](https://x.com/dhananjay_00)! You can reach out to me anytime; just drop me a DM. 😊

Thanks for reading! 🙌 Stay safe, and keep hacking ethically! 💻
