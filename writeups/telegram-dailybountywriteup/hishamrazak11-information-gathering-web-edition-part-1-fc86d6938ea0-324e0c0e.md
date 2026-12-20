# Information Gathering (web edition part — 1)

- **Source URL:** https://medium.com/@hishamrazak11/information-gathering-web-edition-part-1-fc86d6938ea0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822051916/https://medium.com/@hishamrazak11/information-gathering-web-edition-part-1-fc86d6938ea0
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10264 (id 10264)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Information Gathering (web edition part — 1)

# Information Gathering(web)

Gathering a information about the target infrastructure is important of our penetration testing process because this helps us to know more about the target which leads us to produce more valuable results. There are two type of Information gathering

1. **Passive Reconnaissance**

Passive reconnaissance is gathering information without actively interacting with the target. for to achieve this we use publicly available data which is available to other customers and users without any advanced techniques and tools one of the example we can take is google dorking to find the subdomains and valuable documents. Passive information gathering is the first step of external penetration testing which helps us to avoid being detected

1. **Active Reconnaissance**

Active reconnaissance is basically the attackers or the penetration testers active engage with the target to find information such as open ports,services and their versions.for an example we can take tools like nmap to find the open ports and it’s corresponding services

# Goals

The most important things we have to keep in mind when we do any kind of activities to have a clear goal what we have to achieve by this. So i will list down some of the goals we have to keep in mind when we try to do information gathering on the web

- `Identifying Assets`: Uncovering all publicly accessible components of the target, such as web pages, subdomains, IP addresses,and technologies used. This step provides a comprehensive overview of the target's online presence.
- `Discovering Hidden Information`: Locating sensitive
information that might be inadvertently exposed, including backup files, configuration files, or internal documentation. These findings can reveal valuable insights and potential entry points for attacks.
- `Analysing the Attack Surface`: Examining the target's attack surface to identify potential vulnerabilities and weaknesses. This involves assessing the technologies used, configurations, and possible entry points for exploitation.
- `Gathering Intelligence`: Collecting information that can be
leveraged for further exploitation or social engineering attacks. This includes identifying key personnel, email addresses, or patterns of behaviour that could be exploited.

# WHOIS (LookUP)

As part of the Passive information gathering one of the steps we can take first is utilizing of the whois protocols.

WHOIS is database which consist of the databases that store information about registered internet resources, **this consists of details like who is the person manages this domain, their email address, where it is hosted, name servers, when the domain is registered** and many more information like this we can retrieve using the WHOIS protocol

basically it’s like phonebook of the internet which consists all the information about the domain

For this we can utilize tools like whois command line tools from linux or we can use [whoisFreaks](https://whoisfreaks.com/) tool, the one benefit of using this web based tool is it also shows historical WHOIS records of a domain

# DNS

DNS is the protocol which translate the domain name to an ip address. for an example we take [google.com](http://google.com) so what the dns do is take the domain name which is google.com and translates this to 10.10.10.8(this is not the google ip it’s for showcasing) a ip address.it’s like a giant phonebook which corresponds each domain to their respective ip address

# HOW DNS works

It is vital for us to understand how does dns works. what happends when you type [google.com](http://google.com) in your browser and how does it resolve to ip address there are few steps for happens in backstage

1. `Your Computer Asks for Directions (DNS Query)`: When you
enter the domain name, your computer first checks its memory (cache) to
see if it remembers the IP address from a previous visit. If not, it
reaches out to a DNS resolver, usually provided by your internet service provider (ISP).
2. `The DNS Resolver Checks its Map (Recursive Lookup)`: The
resolver also has a cache, and if it doesn't find the IP address there,
it starts a journey through the DNS hierarchy. It begins by asking a
root name server, which is like the librarian of the internet.
3. `Root Name Server Points the Way`: The root server doesn't know the exact address but knows who does – the Top-Level Domain (TLD)
name server responsible for the domain's ending (e.g., .com, .org). It
points the resolver in the right direction.
4. `TLD Name Server Narrows It Down`: The TLD name server is
like a regional map. It knows which authoritative name server is
responsible for the specific domain you're looking for (e.g.,
`example.com`) and sends the resolver there.
5. `Authoritative Name Server Delivers the Address`: The
authoritative name server is the final stop. It's like the street
address of the website you want. It holds the correct IP address and
sends it back to the resolver.
6. `The DNS Resolver Returns the Information`: The resolver
receives the IP address and gives it to your computer. It also remembers it for a while (caches it), in case you want to revisit the website
soon.
7. `Your Computer Connects`: Now that your computer knows the IP address, it can connect directly to the web server hosting the
website, and you can start browsing.

These are the some of key concepts of DNS

# HOST file

There are some local dns local host file which is stored in our computer. So when we type a domain name in our browser this first checks these files in our computer instead of going to dns resolver , mainly this file is used when testing website. In windows this is where it’s located `C:\Windows\System32\drivers\etc\hosts` and in linux `/etc/hosts`

# DNS RECORDS

# ZONE FILE

a `zone` is a distinct part of the domain namespace that a specific entity or administrator manages. Think of it as a virtual container for a set of domain names. For example, `example.com` and all its subdomains (like `mail.example.com` or `blog.example.com`) would typically belong to the same DNS zone.The zone file, a text file residing on a DNS server, defines the resource records (discussed below) within this zone, providing crucial information for translating domain names into IP addresses.To illustrate, here's a simplified example of what a zone file, for `example.com` might look like:

```
$TTL 3600 ; Default Time-To-Live (1 hour)
@       IN SOA   ns1.example.com. admin.example.com. (
                2024060401 ; Serial number (YYYYMMDDNN)
                3600       ; Refresh interval
                900        ; Retry interval
                604800     ; Expire time
                86400 )    ; Minimum TTL
@       IN NS    ns1.example.com.
@       IN NS    ns2.example.com.
@       IN MX 10 mail.example.com.
www     IN A     192.0.2.1
mail    IN A     198.51.100.1
ftp     IN CNAME www.example.com.
```
# Subdomain

- These subdomains are extensions of the main domain, often created to organise and separate different sections or functionalities of a website. For instance, a company might use `blog.example.com` for its blog, `shop.example.com` for its online store, or `mail.example.com` for its email services.

`Subdomain enumeration` is the process of systematically identifying and listing these subdomains. From a DNS perspective, subdomains are typically represented by `A` (or `AAAA` for IPv6) records, which map the subdomain name to its corresponding IP address. Additionally, `CNAME` records might be used to create aliases for subdomains, pointing them to other domains or subdomains

There are two type of subdomain Enumeration

1. Passive enumeration

**Passive subdomain enumeration** is the process of discovering subdomains **without directly interacting** with the target domain. Unlike active methods (such as `gobuster`, `ffuf`, or brute-force techniques), passive enumeration relies on publicly available information.

This approach is much **stealthier**, as it avoids sending requests to the target infrastructure. Instead, it gathers data from sources like:

- Google dorking
- SSL/TLS certificate transparency logs
- WHOIS records
- Public search engines and APIs (e.g., Shodan, VirusTotal, Censys)

Passive enumeration is useful when you want to **stay undetected** or during the early stages of reconnaissance.

1. **Active subdomain enumeration** is the process of discovering subdomains by directly interacting with the target’s infrastructure. This technique involves sending requests to the target server to probe for potential subdomains. Unlike passive methods, active enumeration is **noisy and more detectable**, but it’s often more effective in uncovering hidden or obscure subdomains.

Active methods typically involve:

- **Brute-forcing** subdomains using wordlists (e.g., with tools like `ffuf`, `gobuster`, or `dnscan`)
- **DNS zone transfers** (if misconfigured)
- **Permutation & mutation-based discovery** (e.g., `dnsgen`, `massdns`)
- **DNS resolution of large domain lists**

While active enumeration can reveal more subdomains, it also increases the risk of detection and may trigger security alerts. It’s commonly used during more aggressive phases of reconnaissance or when passive methods yield limited results.

# Virtual Hosting

**Virtual hosting** is a technique used by web servers to host multiple websites on a single physical server. This allows different domain names (like `example.com` and `testsite.org`) to share the same IP address and server resources.

virtual hosting can configured using server’s like apache and nginx which support different domain has their on root document folder

```
# Example of name-based virtual host configuration in Apache
<VirtualHost *:80>ServerName www.site1.com
    DocumentRoot /var/www/site1
</VirtualHost><VirtualHost *:80>ServerName www.site2.org
    DocumentRoot /var/www/site2
</VirtualHost><VirtualHost *:80>ServerName www.testingwebiste.org    
    DocumentRoot /var/www/tesingwebsite
 </VirtualHost>
```
When we talk about virtual hosting there are different types of virtual hosting i have listed below the different types

1. Name-Based Virtual Hosting: This method relies solely on the HTTP Host header to distinguish between websites. It is the most common and flexible method, as it doesn’t require multiple IP addresses. It’s cost-effective, easy to set up, and supports most modern web servers. However, it requires the web server to support name-based virtual hosting and can have limitations with certain protocols like SSL/TLS.
2. IP-Based Virtual Hosting: This type of hosting assigns a unique IP address to each website hosted on the server. The server determines which website to serve based on the IP address to which the request was sent. It doesn’t rely on the Host header, can be used with any protocol, and offers better isolation between websites. Still, it requires multiple IP addresses, which can be expensive and less scalable.
3. Port-Based Virtual Hosting: Different websites are associated with different ports on the same IP address. For example, one website might be accessible on port 80, while another is on port 8080. Port-based virtual hosting can be used when IP addresses are limited, but it’s not as common or user-friendly as name-based virtual hosting and might require users to specify the port number in the URL.

# Discovering virtual hosts

We can use tools like gobuster and ffuf to fuzz for the virtual hosts

- gobuster

`gobuster vhost -u http://sitename.com -w /path/to/wordlist --append-domain`
- ffuf

`ffuf -w /path/to/wordlist -u http://sitename.com -H "HOST: FUZZ.sitename.com"`
