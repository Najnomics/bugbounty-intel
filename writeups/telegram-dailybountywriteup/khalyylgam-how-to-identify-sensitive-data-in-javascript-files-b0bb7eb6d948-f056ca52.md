# How to Identify Sensitive Data in JavaScript Files

- **Source URL:** https://medium.com/@khalyylgam/how-to-identify-sensitive-data-in-javascript-files-b0bb7eb6d948?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250312045339/https://medium.com/@khalyylgam/how-to-identify-sensitive-data-in-javascript-files-b0bb7eb6d948
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8948 (id 8948)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How to Identify Sensitive Data in JavaScript Files

# Introduction

Hello everyone! Today I will show you my technique for finding secret credentials in js files. I hope it will help you in bug hunting. Let’s get started!

# Manual Inspection of JavaScript Files

The first step in identifying sensitive data is to manually inspect the JavaScript files loaded by a web page. Here’s how to do this:

- Open the Target Webpage press Ctrl+U to open the source page of website.
- Press Ctrl+F and search for .js to see all the js files present on the website
- Look at the JavaScript files. Click on the URLs for some of the JavaScript files. You’ll notice that they contain a lot of data, some of which is potentially sensitive.
- Now you can search keyword like api, token, password, jwt, or secretc. if these present in the js file you can report it to there program by showing further impact.

# JavaScript File Collection with LazyEgg

To make the process more efficient, you can use the LazyEgg extension. This extension helps you collect all JavaScript files from a website without manually clicking on each URL.

Install LazyEgg Extension to your browser from Chrome webstore.

- Visit the site that you want to fetch js file. refresh the site and click on extension. it will automatically extract all .js file URLs from the target website.
- Copy the collected URLs and paste them into a multiple URL opener extension. This will load all JavaScript endpoints simultaneously, allowing you to inspect them more quickly.
- Search for Sensitive Keywords Once the js files are open, use the search function to look for keywords like api, token, password, jwt, or secret. These keywords can help you identify potential sensitive data.

## Challenges:

Manually checking each JavaScript file can be time-consuming, especially if the web page loads many .js files. To simplify this process, consider using an automation tool.

# Enhancing Efficiency with EndPointer Extension

While LazyEgg helps collect JavaScript files, the EndPointer extension can further improve efficiency by automating the discovery of vulnerable endpoints.

Install EndPointer Extension Add the EndPointer extension to your browser.

- Activate Auto-Parser: Turn on the auto-parser button within the extension and refresh the webpage. This will prompt EndPointer to analyze the page and its linked JavaScript files.
- Review Detected Endpoints: Click on the EndPointer extension and press the panel button to view all detected endpoints on the current webpage. You can filter these endpoints by source and webpage, making it easier to identify potential vulnerabilities.
- Search for Sensitive Keywords: Use the search functionality within EndPointer to look for keywords like secret, API, jwt token, keys, or passwords. The extension will display any endpoints containing these keywords, along with request and response details for further analysis.

# Automating the Process with Command-Line Tools

For a more efficient and scalable solution, using command-line tools can significantly improve the process of detecting sensitive data in JavaScript files.

## Active Crawling with katana

Fetch JavaScript Files with Katana to gather all Active JavaScript files from the target website.

`katana -u khalil.com -d 5 -jc | grep '\.js$' | tee alljs.txt`
- -u khalil.com: Specifies the target URL or domain to scan
- -d 5: Sets the depth of the scan to 5, meaning the tool will follow links up to five levels deep.
- -jc: Stands for JavaScript crawling, instructing the tool to specifically focus on discovering JavaScript-related resources.
- grep ‘\.js$’: Filters the results to include only lines that end with .js, which is the file extension for JavaScript files.
- tee alljs.txt: Saves the output to a file named alljs.txt while also displaying it in the terminal.

## Passive Crawling with GAU

`echo www.khalil.com | gau | grep '\.js$' | anew alljs.txt`
- gau: to collect known URLs for the specified domain from various sources, such as the Wayback Machine and other public archives.
- grep’\.js$’: Filters the results to include only URLs ending with .js, which corresponds to JavaScript files.
- anew alljs.txt: Adds the filtered JavaScript URLs to the file alljs.txt, ensuring that only unique entries are saved, avoiding duplicates.

## Refining Results with HTTPX

`Copycat alljs.txt | httpx-toolkit -mc 200 -o khalil.txt`
- cat alljs.txt: Reads and outputs the content of the file alljs.txt, which contains a list of JavaScript URLs.
- httpx-toolkit: A tool used for HTTP requests to check the status of URLs.
- -mc 200: Filters the results to include only URLs that return an HTTP status code of 200, indicating successful responses
- -o khalil.txt: Saves the filtered list of URLs with a 200 status code into a file named khalil.txt.

Now, you have a refined list of unique JavaScript endpoints ready for analysis.

# Extracting Sensitive Information with JSLeak tool

With a refined list of JavaScript endpoints, the next step is to extract all hidden links and sensitive information.

`cat khalil.txt | jsleaks -s -l -k`
jsleaks: A tool used for analyzing JavaScript files to detect potential sensitive information or leaks.

- -s: to Enables secretFinder
- -l: to Enables linkFinder
- -k: to Check status code

The output will display hidden links, secret keys, and their corresponding status codes.Review these results carefully to identify potential sensitive data leaks.

# Advanced Scanning with Nuclei

For a more in -depth analysis, we can use the nuclei vulnerability scanner that uses customizable templates to detect security issues in web applications.

`cat khalil.txt | nuclei -t prsnl/credentials-disclosure-all.yaml -c 30`
- cat khalil.txt | nuclei -t /home/khalil/nuclei-templates/http/exposures -c 30
- -t /home/khalil/nuclei-templates/http/exposures: Specifies the path to the template directory that contains predefined templates for identifying exposure-related vulnerabilities. you can also use credentials-disclosure-all custom template for detecting the leaks crendential it contains all types of regex pattren.
- -c 30: Sets the concurrency level to 30, meaning 30 requests will be processed simultaneously to speed up the scanning process.

Analyze the results: Nuclei will provide a detailed list of detected API keys and other sensitive data.Review these results to understand potential vulnerabilities

# Comprehensive Analysis with LazyEgg tool

LazyEgg is a powerful tool for extracting various types of data from a target URL. It can extract links, images, cookies, forms, JavaScript URLs, localStorage, Host, IP, and leaked credentials.

`cat khalil.txt | xargs -I{} bash -c 'echo -e "\ntarget : {}\n" && python lazyegg.py "{}" — js_urls — domains — ips — leaked_creds — local_storage'`
- — js\_urls: Extracts JavaScript file URLs from the target.
- — domains: Identifies domains associated with the target.
- — ips: Retrieves IP addresses related to the target.
- — leaked\_creds: Checks for leaked credentials associated with the target.

this command will identify hidden endpoints, URLs, domains,ip and leaked creds within .js files.

## Conclusion

By following this structured approach, you can effectively identify sensitive data within JavaScript files, enhancing your bug-hunting efforts. I hope you found this guide helpful and it makes your bug-hunting journey easier and more efficient! If you have any questions or feedback, feel free to leave a comment below. have a nice day
