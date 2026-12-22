# Find Subdomains Like a Pro!

- **Source URL:** https://medium.com/@dharineeshj2/find-subdomains-like-a-pro-df2c169ce153?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250331212302/https://medium.com/@dharineeshj2/find-subdomains-like-a-pro-df2c169ce153
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9216 (id 9216)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Why is Subdomain Enumeration Important?

Subdomain enumeration falls under **active reconnaissance** and plays a key role in security research. Hidden subdomains often host outdated or misconfigured services, making them **prime targets for exploitation**. Finding these can give you a strategic edge in ethical hacking and bug bounty hunting.

# Method 1: Using Online Resources

Some online tools make subdomain hunting super easy:

# 1. Shodan and Censys

These powerful search engines can help you find subdomains linked to a target.

Shodan Command:


`hostname:"*.example.com"`
Censys Command:


`subdomains example.com`
# 2. Certificate Transparency Logs

Check [**crt.sh**](https://crt.sh/) for subdomains associated with SSL/TLS certificates:

Query URL:


`https://crt.sh/?q=%25.example.com`
# 3. Google Dorking

Use Google search to find hidden subdomains:

# 📌 Steps:

1. Use the below goole dorking command for searching the subdomain

`site:*.example.com`
2\. Remove the known subdomains to faster the search by using -\<domain> with the above dork. For example if the domain is [www.example](http://www.example).com we can filter out that specific subdomain with the following dork,

`site:*.example.com -www -mail -service`
The above dork removes common subdomains like `www`, `mail`, and `service`, helping you uncover lesser-known ones. You can refine your search further using `-<domain>` filters!

# Method 2: Brute Forcing

When online resources don’t cut it, brute-forcing comes in handy. Grab a subdomain wordlist and start brute-forcing!

# 🛠 Tools to Use:

Gobuster:


`gobuster dns -d example.com -t 30 -w subdomain_wordlist.txt -o output.txt`
dnscan:


```
git clone https://github.com/rbsec/dnscan.git  
cd dnscan  
python3 dnscan.py -d example.com -w subdomain_wordlist.txt -R 8.8.8.8
```
Other Tools:


Subfinder, Amass, Knockpy, and MassDNS.

🔗 **Get Wordlists:** [Assetnote Wordlists](https://wordlists.assetnote.io/)

# Method 3: Reverse DNS Lookup

This technique helps uncover subdomains by identifying associated IP addresses and performing reverse DNS for that IP.

# 📌 Steps:

1\. Find the IP of the main domain.

2. Get its subnet mask.

3. Generate a range of IPs within the subnet.

4. Perform a reverse lookup to find associated domain names.

Command:


```
sudo apt install prips 
prips 192.168.1.0/24 > ip.txt
while read ip; do nslookup "$ip"; done < ip.txt | grep "<domain>"for ip in $(seq 1 254); do host 192.168.1.$ip | grep "example.com"; done > domain.txt
```
# Final Thoughts

Subdomain enumeration is a **game-changer** in security research. Whether you’re using **online tools, brute-force methods, or reverse DNS lookups**, the goal is to **uncover the unseen**.
