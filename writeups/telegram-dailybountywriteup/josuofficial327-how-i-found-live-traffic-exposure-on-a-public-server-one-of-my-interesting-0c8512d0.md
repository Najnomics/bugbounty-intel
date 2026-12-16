# How I Found Live Traffic Exposure on a Public Server

- **Source URL:** https://medium.com/@josuofficial327/how-i-found-live-traffic-exposure-on-a-public-server-one-of-my-interesting-findings-0ecde16813a8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241122083348/https://medium.com/@josuofficial327/how-i-found-live-traffic-exposure-on-a-public-server-one-of-my-interesting-findings-0ecde16813a8
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7283 (id 7283)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found Live Traffic Exposure on a Public Server: One of my interesting finding

*Hello everyone, I am Josekutty Kunnelthazhe Binu. A security researcher and ethical hacker.*

*I am here to share how I got access to the live traffic of the web server which was exposing number of live requests, number of live connections, number of waiting connections, number of responses (200, 300, 500,..) on each status codes and lots more..*

*I was working on a target domain. I started doing subdomain enumeration with some tools and done some fuzzing using some common directory brute forcing tools but I was not able to find any interesting files.*

*Then I started checking for subdomains using shodan and censys. Shodan and censys are search engines for internet connected devices means they can be used to find more subdomains during the hunt. Don’t underestimate this process try as much as tools and find new and unique subdomains and ip which can be vulnerable. I found an ip which was hosting a subdomain of the target and I started fuzzing using dirsearch. I found an interesting 200 ok status code.*

*The url was like this : https://www.target-ip-of-subdomain.com/status.php*

*When I clicked I was surprised I was taken to the page which was showing live traffic of the server. It was an Nginx Vhost Traffic Page.*

*For specifically it was exposing these live data :*

1. *Server version: current version of the target*
2. *Uptime: this shows how long the server has been running without a reboot.*
3. *Connections: number of live connections to the website server.*
4. *Request and Response Data: number of live requests and responses with each state codes.*
5. *Traffic data: the amount of data sent and received.*

*To my surprise everything was live, I did something further to confirm it’s showing actual live details. I went to my terminal and started another directory brute forcing on the same subdomain and when I visited the vulnerable url the number of requests was increasing according to the request sent by the tool and when I stopped it was decreasing and coming to the normal numbers.*

*Sorry I have the live poc screen recording but I don’t think I can share it publicly but I will show a screenshot with redacted target details.*

*Thanks*…..

#Vulnerabilities #EthicalHacking #CyberSecurity #BugHunter #NginxVulnerability #ServerSecurity #TrafficExposure #InfoSec #WebSecurity #VulnerabilityDisclosure #HackingTips #LiveTrafficExposure #SecurityFindings #BeginnerBugHunter #PenTesting
