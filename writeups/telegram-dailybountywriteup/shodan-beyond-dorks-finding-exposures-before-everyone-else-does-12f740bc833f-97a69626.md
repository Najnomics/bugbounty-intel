# Shodan Beyond Dorks

- **Source URL:** https://hiddendomy.medium.com/shodan-beyond-dorks-finding-exposures-before-everyone-else-does-12f740bc833f
- **Fetched from:** https://hiddendomy.medium.com/feed
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15047 (id 15047)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*Recon, Pivoting, and Real-Time Monitoring for Bug Bounty*

It started with a tweet.

A single dork, posted casually:

http.html:"Congratulations, OneinStack installed successfully"

No exploit. No payload. No brute force.

Just a server that someone installed, forgot, and left sitting on the internet with the default page still showing.

That tweet made me think: **copying dorks finds what everyone else finds. Thinking in patterns finds what nobody else is looking at.**

So here is how I go beyond the dork list.

### The Pattern Behind the Dork

That OneinStack dork works because of one idea:

**Default pages mean unfinished setups. Unfinished setups mean unmanaged servers.**

**Once you see that, you can build your own:**

http.title:"Setup Wizard"

http.html:"Unlock Jenkins"

http.html:"Welcome to Grafana"

http.title:"Kubernetes Dashboard"

product:"Elastic" port:9200

http.html:"Index of /.git"

Dashboards, debug pages, setup wizards, leaked files. They are all the same story: something that was meant to be temporary stayed public.

### Origin IP Hunting Behind Cloudflare

This is one of my favourite techniques.

Companies put a WAF or CDN in front of their site, but the **real server** is often still reachable directly.

Hash the favicon:

### python

import mmh3, requests, codecs

r = requests.get("https://target.com/favicon.ico")

fav = codecs.encode(r.content, "base64")

print(mmh3.hash(fav))

Then search it:

http.favicon.hash:\<hash> -org:"Cloudflare, Inc."

ssl.cert.subject.cn:target.com -org:"Cloudflare, Inc."

If a server outside the CDN’s network is serving the same app, you may have found the origin, where WAF rules might not apply.

### JARM: Fingerprinting the Stack

JARM is a TLS fingerprint. Servers with the same stack and configuration often share the same hash.

ssl.jarm:"\<jarm hash>"

This is great for finding **shadow infrastructure**: staging clones, forgotten copies, and sibling servers.

### Forgotten Dev and Staging Environments

http.title:"staging" ssl:"target"

http.html:"target" http.title:"Dev" -hostname:target.com

The best bugs are rarely on the main site. They live on the staging server someone spun up two years ago and never shut down.

### DevOps Tools Left Open

port:5000 http.html:"Docker Registry"

port:2375 product:"Docker"

port:2379 product:"etcd"

http.title:"Argo CD"

http.title:"SonarQube"

http.title:"Swagger UI"

Swagger pages are underrated. They hand you the entire API map. And as my last blog showed, an API with a trusting parameter is all you need.😉

### Going Real-Time: Monitoring a Target

Here is where hunters separate themselves. Don’t just search once, **watch continuously**.

Shodan alerts only accept IPs and CIDR ranges, not domains. So the flow is:

Domain → Subdomains → IPs → Alert → Notifications

**Step 1: Domain to IPs**

subfinder -d target.com -silent > subs.txt

curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.\[\].name\_value' | sort -u >> subs.txt

sort -u subs.txt | dnsx -silent -a -resp-only | sort -u > ips.txt

Remove CDN IPs from the list. Alerting on a Cloudflare IP only gives you noise from thousands of other sites.

**Step 2: Create the alert**

import shodan

api = shodan.Shodan("YOUR\_API\_KEY")

```
ips = [l.strip() for l in open("ips.txt") if l.strip()]
alert = api.create_alert("target-watch", ips)
print("Alert ID:", alert["id"])
```
**Step 3: Enable triggers**

shodan alert triggers

shodan alert enable \<ALERT\_ID> new\_service

shodan alert enable \<ALERT\_ID> open\_database

shodan alert enable \<ALERT\_ID> vulnerable

shodan alert enable \<ALERT\_ID> uncommon

**Step 4: Get the data**

shodan stream --alerts \<ALERT\_ID>

Or use notifiers (Slack, Discord, Telegram, email) from monitor.shodan.io if your plan doesn't include streaming.

Then put the whole thing on a cron job so your IP list refreshes daily:

cron: subfinder + dnsx → update alert IPs

Shodan alert → notifier → Discord

new finding → httpx probe → manual verify → report

Now you hear about a new exposure while other hunters are still running the same dorks they copied last week.

### Don’t Stop at Shodan

Different engines index different things:

- **Censys:** strong on certs and ASNs
- **FOFA:** icon\_hash="...", great for Asia-hosted infrastructure
- **ZoomEye / Netlas / LeakIX:** LeakIX focuses on misconfigs and leaks
- **crt.sh:** certificate transparency reveals subdomains Shodan never saw

Cross-check everything. Each engine has blind spots, and the overlap is where the interesting finds hide.

### The Reality Check

**Automation can find patterns. Human curiosity finds logic flaws.**

Shodan tells you where to look. It doesn’t tell you what matters. A default page on an in-scope server is a lead. Understanding *why* it is exposed and what it means is the actual work.

**Some honest limits:**

- “Real time” means when Shodan’s crawlers re-scan the IP, which can take hours or days. Run your own httpx or naabu checks too.
- Alert and monitored-IP limits depend on your plan.

### Rules I Follow

- Only test assets that are **in scope** (HackerOne, Bugcrowd, Intigriti, or a VDP). A random Shodan hit is not an authorized target.
- Confirm the exposure, capture proof, and **stop**. No logging in with default creds, no browsing databases, no pulling data.
- If something is exposed outside any program, report it to the owner or to **CERT-In** instead of poking further.

The goal of recon isn’t to collect what’s exposed.

**The goal is to prove it’s exposed, then help get it closed.**

### Final Thoughts

You don’t need a zero-day to find something serious.

Sometimes it is:

One favicon hash.

One forgotten subdomain.

One default page nobody cleaned up.

And suddenly there’s a server that no one knew was public.

That’s the part that matters.

### That’s it for now.

**Cheers and peace out!**

Want to know more about me? *Read Here*

Want to know more about me? *Read Here*

Want to hack? More Follow Below:

### \_.mr.\_domy >> Eat Well → Hack Well → Snack Well

[Shodan Beyond Dorks: Finding Exposures Before Everyone Else Does](https://osintteam.blog/shodan-beyond-dorks-finding-exposures-before-everyone-else-does-12f740bc833f) was originally published in [OSINT Team](https://osintteam.blog) on Medium, where people are continuing the conversation by highlighting and responding to this story.
