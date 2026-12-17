# How  I Discovering the Origin IP In Bug Bounty — Bug Bounty Tuesday

- **Source URL:** https://medium.com/@kerstan/hou-i-discovering-the-origin-ip-in-bug-bounty-bug-bounty-tuesday-47fa16c4ef34?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240229145256/https://medium.com/@kerstan/hou-i-discovering-the-origin-ip-in-bug-bounty-bug-bounty-tuesday-47fa16c4ef34
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5345 (id 5345)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How I Discovering the Origin IP In Bug Bounty** — Bug Bounty Tuesday

**Subscribed to:** [https://medium.com/@kerstan](/@kerstan)

Hello everyone, I’m Kerstan.

Today is Bug bounty Tuesday, I will share with you how to find your target’s Origin IP during bug bounty hunting.

So, let’s dive right in.

# 1. Intro

During pentesting, we may encounter different WAFs (Web Application Firewalls) that prevent us from finding the accurate target IP. I am going to share how to find your target’s Origin IP during bug bounty hunting.

When you’re hunting on a bug bounty target and WAF stands in your way, here’s a powerful technique to uncover the Origin IP by scanning the target’s IP range.

I’ll be using a simple yet effective tool called **hakoriginfinder** by hakluke! Get it!!!

# 2. methodology

Here’s my methodology to find the Origin IP using this tool and technique:

1. Discover your target’s **ASN and check** : [https://bgp.he.net/AS33848#\_prefixes](https://bgp.he.net/AS33848#_prefixes)

2\. Make a note of the target’s IP range.

3\. Assuming you have a WAF-protected domain called example\[.\]com. Use this command with the IP range Identified in step 1 and pass your target host against the -h parameter: \`prips 93.184.216.0/24 | hakoriginfinder -h example\[.\]com\`

**If you receive a “MATCH” output,** there’s a strong likelihood that you’ve successfully identified the Origin IP. Now, you can send requests with the same Host header to bypass WAF or for whatever your mission requires.

# 3. Sub

Check ASN

Note target IP range

Use HakOriginFinder


If this writing has been helpful to you, please consider giving it a clap and following…
