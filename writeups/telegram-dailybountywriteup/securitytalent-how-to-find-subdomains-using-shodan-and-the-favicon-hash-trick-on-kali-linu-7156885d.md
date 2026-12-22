# How to Find Subdomains Using Shodan and the Favicon Hash Trick on Kali Linux

- **Source URL:** https://medium.com/@securitytalent/how-to-find-subdomains-using-shodan-and-the-favicon-hash-trick-on-kali-linux-8829e3d10297?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250505071726/https://medium.com/@securitytalent/how-to-find-subdomains-using-shodan-and-the-favicon-hash-trick-on-kali-linux-8829e3d10297
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8817 (id 8817)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How to Find Subdomains Using Shodan and the Favicon Hash Trick on Kali Linux

Finding subdomains can be a key part of your bug bounty hunting process. While there are many ways to discover them, one powerful and often overlooked method is leveraging the favicon hash. Many organizations reuse the same favicon across their infrastructure, which makes the favicon hash a unique fingerprint that can lead to hidden subdomains. In this blog, I’ll walk you through the steps on how to find subdomains using Shodan and the favicon hash trick on Kali Linux.

## Step 1: Install and Set Up the Shodan CLI

First, you need to have the Shodan CLI installed on your Kali Linux machine.

Install Shodan CLI if you haven’t already:

pip3 install shodan


Initialize Shodan with your API key. You should have your Shodan API key ready (you can get it from your Shodan account settings).

shodan init \<YOUR\_SHODAN\_API\_KEY>


Step 2: Extract the Favicon and Calculate Its Hash

Next, you’ll need to grab the favicon from the target domain and calculate its hash using the MurmurHash algorithm.

Download the Favicon using curl:

## curl -s [https://example.com/favicon.ico](https://example.com/favicon.ico) -o favicon.ico

If the favicon is located somewhere else, inspect the HTML source code and find the *\<link rel=”icon” href=”…”>* to grab the correct URL.

Calculate the Favicon Hash using a Python script. Save the following Python code as favicon\_hash.py:

import mmh3

import sys

import requests

if len(sys.argv) != 2:

print(“Usage: python3 favicon\_hash.py \<favicon\_url>”)

sys.exit(1)

url = sys.argv\[1\]

try:

response = requests.get(url)

favicon = response.content

hash\_value = mmh3.hash(favicon)

print(f”Favicon Hash: {hash\_value}”)

except Exception as e:

print(f”Error: {e}”)


Run the script to calculate the hash of the favicon:

p*ython3 favicon\_hash.py https://example.com/favicon.ico*


Example output:

*Favicon Hash: 123456789*


The value 123456789 is the favicon hash you’ll use for the next steps.

Step 3: Search Shodan for Matching Favicon Hash

Now that you have the favicon hash, you can use Shodan to search for domains that share the same favicon hash. This can lead to finding related subdomains.

Search Shodan using the http.favicon.hash field:

*shodan search — fields ip\_str,port,hostnames “http.favicon.hash:123456789” > shodan\_results.txt*


This command will:

Query Shodan for domains with the favicon hash 123456789.

Extract the fields ip\_str (IP address), port, and hostnames.

Save the output to shodan\_results.txt.

Step 4: Parse and Extract Subdomains

Once you have the results from Shodan, you can parse them to extract subdomains.

View the raw Shodan results:

cat shodan\_results.txt


## Example output:

93.184.216.34 80 [www.example.com](http://www.example.com)

93.184.216.35 443 sub1.example.com

93.184.216.36 80 sub2.example.com

Extract the hostnames (subdomains) using awk:

awk ‘{print $3}’ shodan\_results.txt | sort -u > subdomains.txt


This command will create a file subdomains.txt containing the unique subdomains:

sub1.example.com

sub2.example.com


Step 5: Validate and Filter Subdomains

Now that you have a list of potential subdomains, it’s time to validate them and check for live hosts.

Resolve the subdomains using dnsx:

cat subdomains.txt | dnsx -silent -o resolved\_subdomains.txt


Filter live subdomains using httpx:

cat resolved\_subdomains.txt | httpx -silent -o live\_subdomains.txt


Example output in live\_subdomains.txt:

Complete Example Workflow

Here’s a recap of the steps for the example example.com:

Shodan Search Output (shodan\_results.txt):

93.184.216.34 80 [www.example.com](http://www.example.com)

93.184.216.35 443 sub1.example.com

93.184.216.36 80 sub2.example.com


Extracted Subdomains (subdomains.txt):

sub1.example.com

sub2.example.com


Live Subdomains (live\_subdomains.txt):

Tips for Bug Bounty Hunters

Cross-Check Technologies: Use tools like WhatWeb or Wappalyzer to verify if subdomains share the same tech stack as the main domain.

Expand Attack Surface: Test subdomains for misconfigurations, exposed .git directories, open ports, etc.

Automate with Shodan API: For large-scale searches, you can use the Shodan API to automate the process:

shodan download — limit 1000 search\_results “http.favicon.hash:123456789”

shodan parse — fields ip\_str,port,hostnames search\_results.json.gz > shodan\_results.txt


Combine with Other Recon Tools: Pair this method with tools like Sublist3r, Amass, or crt.sh for even more comprehensive subdomain enumeration.

Why This Works

Many organizations use the same favicon across their infrastructure, making favicon hashes a fingerprint for related subdomains. Shodan indexes these hashes, making it easier to find hidden assets that traditional enumeration tools might miss.

By following this workflow, you’ll be able to uncover related subdomains that might otherwise be hidden, offering a great advantage in bug bounty hunting. The final live\_subdomains.txt file is your goldmine for finding actionable targets for testing.

Happy Bug Bounty Hunting!
