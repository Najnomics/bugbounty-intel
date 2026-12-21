# Recon Methodology

- **Source URL:** https://medium.com/@marduk.i.am/recon-methodology-subdomain-enumeration-0e0493001a03?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905193544/https://medium.com/@marduk.i.am/recon-methodology-subdomain-enumeration-0e0493001a03
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9778 (id 9778)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Recon Methodology: Subdomain Enumeration

## Tools, Tips, and Tricks

Hello everyone. Welcome to my first venture beyond the usual lab write-ups. I hope you find this useful.

This methodology is what works for me right now — it might not be a perfect fit for you, and that’s totally fine! Recon is one of those things that you’ll tweak and tailor as you go. Just like I did, you can mix and match ideas from me and from other bug hunters to build your own perfect workflow.

### Recon:

So, why is [*reconnaissance*](https://ahdictionary.com/word/search.html?q=reconnaissance) so important? In simple terms, the more recon you do, the more endpoints you’re going to find. And the more endpoints you find, the bigger the attack surface you’re working with. That means more chances that someone slipped up somewhere, giving you the perfect opportunity to find a bug and report it!

## Finding a Target:

Alright, let’s start at the beginning — finding a suitable target domain. There are a bunch of ways to go about doing this, i use a combination of the following three.

If you are just getting started, though, I would start checking out the platforms. Not only do they have a good variety of programs to choose from, you can also read reports from other hunters to get a feel of what’s being found and how.

### Platforms:

Bug bounty platforms such as *Bugcrowd, HackerOne,* and [*Intigriti*](https://www.intigriti.com/) (there are several more good ones) are great because they put loads of programs in one place.

- **Pros** — You can easily browse, filter, and search to find targets that match your skill-set or interests. Plus, they usually handle payments and help sort out any issues that might come up along the way, which can be a huge time-saver.
- **Cons** — These platforms are very popular, so there’s a lot of competition. Remember, the first one to report the bug gets the bounty!

### Google Dorking:

Then there’s good old Google dorking, which opens up a whole new world of sites that have their own security programs but aren’t necessarily listed on the big platforms. You can search for specific endpoints like *“/.well-known/security.txt”* or try out other well-known dorks.

A good list can be found on [sushiwushi’s GitHub](https://github.com/sushiwushi/bug-bounty-dorks/tree/master) repo. Here are just a few examples to get you started:

```
// Google Dork examples
inurl /bug bounty
inurl : / security
inurl:security.txt
inurl:security "reward"
inurl : /responsible disclosure
inurl : /responsible-disclosure/ reward
inurl : / responsible-disclosure/ swag
inurl : / responsible-disclosure/ bounty
inurl:'/responsible disclosure' hoodie
```
- **Pros** — You’ll find a huge variety of sites, and they’re often not as crowded as the popular platforms.
- **Cons** — It can be harder to get paid or even get your bug acknowledged. A lot of smaller sites might not have an active security team to respond and fix the issues you find.

### Personal Browsing:

Check out the sites you find yourself using everyday. If you find yourself ordering pizza from the same spot, see if they have a bounty program or a way to report bugs..

Or maybe your favorite shopping site is acting weird — dig into it a bit and see if there’s a program in place.

You don’t necessarily need to get paid money as a reward. Some places have a “Wall of Fame” or will give you some kind of professional acknowledgement. These look great in your profile and they can lead to private invites to programs not open to the public.

## Subdomains:

Now that you have your target, the first way to start expanding your attack surface is to find all of their subdomains.

I have my methodology saved to a text document where i can change my target domain all at once, then just copy and paste each line to terminal.

- **NOTE** — You can also combine several commands into one bash script to automate your process. This is a time saver. I have split things up here so you can easily follow the workflow.
- **theHarvester** — [https://github.com/laramies/theHarvester](https://github.com/laramies/theHarvester)
- **amass** — [https://github.com/owasp-amass/amass](https://github.com/owasp-amass/amass)
- **sublist3r** — [https://github.com/aboul3la/Sublist3r](https://github.com/aboul3la/Sublist3r)
- **subfinder** — [https://github.com/projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder)
- **assetfinder** — [https://github.com/tomnomnom/assetfinder](https://github.com/tomnomnom/assetfinder)
- **crt.sh** — [https://crt.sh/](https://crt.sh/)

```
### Taget domain: www.example.com
theHarvester -d example.com -b all -f theharvester.json
amass enum -d example.com -nocolor -o 0_example.com_amass.txt
sublist3r -d example.com -o 0_example.com_sublist3r.txt
subfinder -d example.com --all --recursive -o 0_example.com_subfinder.txt
assetfinder --subs-only example.com > 0_example.com_assetfinder.txt
curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | sed 's/\\n/\n/g' | grep -vF '*.' | sort -u > 0_example.com_crt.sh.txt
```
You’ll notice that I save theHarvester’s output differently. theHarvester finds more than just subdomains, which I’ll touch on in a moment.

You can change the outputs to whatever works for you, but I start each one with “0\_” to group them together for easily combining them.

```
### Takes any file that starts 0_, combines the unique one and saves to file
cat 0_*.txt | sort -u > 1_subdomain.txt
```
Earlier I mentioned theHarvester gives you much more information about a target than just the subdomains (hosts). It also gives you:

- Emails
- ASN’s
- IPs
- Interesting URLs

The output is saved as JSON and XML by default. I extract them separately using *jq.*

```
### Extracting theHarvester data
jq -r '.hosts[]?' theharvester.json | grep -E '^[^*].*\.example\.com' | cut -d ':' -f1 | sort -u > theharvester_hosts.txt
jq -r '.emails[]?' theharvester.json | sort -u > theharvester_emails.txt
jq -r '.asns[]?' theharvester.json | sort -u > theharvester_asns.txt
jq -r '.ips[]?' theharvester.json | sort -u > theharvester_ips.txt
jq -r '.interesting_urls[]?' theharvester.json | sort -u > urls_theharvester.txt
```
Then we combine theHarvester hosts with our list of subdomains into one list. This will be our complete list of found subdomains.

```
### Our final list of subdomains
cat theharvester_hosts.txt 1_subdomain.txt | sort -u > 1_subdomains.txt
```
Now you have a full list of all the subdomains of your target in one place. The next thing we need to do is find out which subdomains are live. Up and running. For this I use:

```
### Live subdomains
httpx -silent -ports 80,443,8080,8000,8888 -threads 200 < 1_subdomains.txt | sort -u > 1_subdomains_alive.txt
```
I also like to use httpx to get a little more info on each subdomain with the *title* and *tech-detect* flags:

```
### Useful information
httpx -silent -sc -title -tech-detect < 1_subdomains_alive.txt > 1_subdomains_alive-info.txt
```
That’s it for this first part of my recon workflow — finding subdomains. Hopefully, this gives you a solid starting point for expanding your target’s attack surface.

Remember, recon is an ever-evolving process, so keep experimenting with new tools and techniques to see what works best for you. In the next article, I’ll dive into how I hunt for endpoints and URLs to further broaden my attack surface and zero in on potential bugs.

Happy hacking!
