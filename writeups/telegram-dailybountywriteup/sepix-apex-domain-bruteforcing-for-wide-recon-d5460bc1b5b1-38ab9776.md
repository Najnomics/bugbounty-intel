# Apex Domain Bruteforcing for Wide Recon

- **Source URL:** https://medium.com/@sepix/apex-domain-bruteforcing-for-wide-recon-d5460bc1b5b1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250717182749/https://medium.com/@sepix/apex-domain-bruteforcing-for-wide-recon-d5460bc1b5b1
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10240 (id 10240)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Apex Domain Bruteforcing for Wide Recon in Bug Bounty

Hello everyone! I hope you’re having a fantastic day. Today, I want to share a technique I personally use when working on targets with **very large scopes**. This approach has helped me uncover **critical bugs** on assets that I discovered using this exact technique — so let’s dive in!

The technique I want to share is especially useful when you’re targeting programs that consider **any domain they own** as an in-scope asset. Typically, when people start doing wide recon, they turn to platforms like Shodan, Censys, and crt.sh — and don’t get me wrong, these are **must-visit** resources for wide recon. But remember, hacking is all about **thinking outside the box** and being creative — **wide recon is no exception**.

You’ve probably heard of **subdomain bruteforcing** — and there are plenty of great tools for it. But have you ever thought about **domain bruteforcing**? It might sound a bit unusual at first, but hear me out!

Let’s say our target is a giant company with many subsidiaries and branches. Through some OSINT and digging into its history, you discover that there are multiple **domains owned by the target**. So, how do we go about uncovering as many of these domains as possible?

The point is: there are domains that belong to our target, are in-scope, and are just **sitting out there**, waiting to be found. But how exactly do we find them?Let me explain.

# Apex Domain Bruteforcing

Before we get to the exciting part, it’s worth noting that there are **many ways to discover a company’s apex domains**. I won’t cover each of them here, as plenty of talented hackers have already published excellent write-ups on the topic. Instead, I want to share a **lesser-known technique**, a method that’s **rarely talked about in the wild**, yet surprisingly simple and effective.

Let’s use `google.com` as an example. Suppose we want to discover the apex domains owned by Google using **domain bruteforcing**. The first thing we’ll need is a **solid wordlist**. I recommend using the **Assetnote DNS wordlists** they're comprehensive and reliable. Of course, you’re free to use any subdomain wordlist that suits you.

Before you start bruteforcing, though, make sure to **clean up the wordlist** by removing any lines that contain unwanted characters like dots (`.`) or underscores (`_`). We don’t need those when bruteforcing for apex domains.

Once we’ve prepared the wordlist, the next step is to start **appending the words to the original domain** — this is where a little Bash magic comes into play. The idea is to generate potential apex domains by prepending or appending words to the main domain (or its root brand name). Here’s how you can do it, assuming our target is `google.com`:

`cat wordlist.txt | sed 's/^/google/g' | sed 's/$/\.com/g'`
The command above generates a new wordlist containing domains where **“google” appears at the beginning**, with each word from our list **appended to it**, followed by the `.com` TLD. But of course, this is just one of many patterns we can explore. To increase our chances of finding valid apex domains, we should generate **more variations** using different combinations.

```
cat wordlist.txt | sed 's/$/google/g' | sed 's/$/\.com/g'
cat wordlist.txt | sed 's/^/google-/g' | sed 's/$/\.com/g'
cat wordlist.txt | sed 's/$/-google/g' | sed 's/$/\.com/g'
```
And if you want to **go even deeper**, you can start **fuzzing the TLDs** as well. Many large organizations own the same domain name across multiple TLDs — `.com`, `.net`, `.org`, `.co`, `.io`, and even country-specific ones like `.de` or `.jp`.

By generating combinations of your keywords with different TLDs, you can potentially uncover **region-specific** or **alternate brand** domains that are still in-scope.

```
cat wordlist.txt | sed 's/^/google/g' | sed 's/$/\.net/g'
cat wordlist.txt | sed 's/^/google/g' | sed 's/$/\.info/g'
cat wordlist.txt | sed 's/^/google/g' | sed 's/$/\.org/g'
```
By now, we’ve generated a list of potential **apex domains**, and the next step is to **validate them**. This involves two main actions:

1. **Running** **httpx**
2. **Validating the live domains** to determine whether they are truly owned by the target company.

Running `httpx` is straightforward, and to save time, you can even **pipe the output** of your domain generation commands **directly into** **httpx**

`cat wordlist.txt | sed 's/^/google/g' | sed 's/$/\.com/g' | httpx -silent`
After identifying the live domains, the next step is to **validate whether they are actually owned by the target company** — and this is where things get a bit more challenging.

One effective technique when it comes to validating the ownership of an asset is to inspect the **SSL/TLS certificates** associated with it. Specifically, if the **Issuer Organization** or **Subject Organization** in the certificate contains the company’s name, it’s a strong indicator that the domain is indeed owned by the company. Occasionally, even the **Subject Common Name (CN)** or other fields might reveal helpful clues.

But how do we automate this at scale?

That’s where **ProjectDiscovery’s tlsx tool** comes in. It’s specifically designed to **scan and extract SSL/TLS certificate information** across large sets of hosts—which makes it **perfect for our use case**.

`cat apex-domains | tlsx -silent -j | jq -r 'select(.subject_org[] | test("Target Inc"; "i") | .host' 2>/dev/null` The `tlsx` command searches through the SSL certificates of the given domains and outputs those that contain the term **"Target Inc"** in the **Issuer Organization** field of the certificate.

But is that enough? **Definitely not!**

While `tlsx` does a great job at identifying many valid domains, we **can’t underestimate the power of manual approach**. I can guarantee there are domains owned by the company that `tlsx` might miss—either because their certificates don’t clearly mention the company or they use different cert providers.

So, how do we find those elusive domains?

Before we dive into the answer, let me clarify something important:

**“No matter how thorough your recon process is, you’re always going to miss some assets. The key is to minimize that miss rate as much as possible**.”

To find more apex domains beyond what `tlsx` can reveal, you basically have two options:

# **1. Automate with a custom script**

You can write a Python or Go script that crawls the **homepage** of each domain and looks for patterns indicating ownership. For example, seeing a copyright notice at the bottom like:

`© 2016 Google, Inc.`
even when the SSL certificate doesn’t mention the company, it can be a strong signal that the domain belongs to the target.

# 2. Taking screenshots of the assets

You can use tools like **Aquatone** or **httpx** for this. However, I personally don’t recommend relying on them for large datasets, as they can sometimes be inconsistent or unreliable at scale. That said, they’re still viable options depending on your workflow and target size.

# 3. Manual inspection

Yes, this can be tedious, but **manual approach is still one of the best methods** for many challenges in hacking. Tools are great and necessary, but they can’t replace human intuition and eyeballs. By manually browsing each domain, look for any clues such as:

- Copyright statements
- Company logos
- Company-specific text or branding

Anything that suggests the domain is owned by the target and safe to test.

# A key point to remember:

No matter how carefully you validate your domains, you’ll always have some that remain ambiguous — you’re unsure if they’re officially in-scope or owned by the company.

In those cases, here are a few ways to proceed:

1. **Focus first on the confirmed safe domains.** Report your findings, then ask the company’s security or internal team about the ambiguous domains.
2. **Reach out to the security team directly** via email to clarify whether the uncertain domains are in scope.
3. **Accept the risk and test the domain anyway.** If you find a vulnerability, report it and confirm ownership through that process.

# Final thoughts

Wide recon can be messy and sometimes even boring, and everyone has their own way of approaching it. While the technique I’m discussing might seem like an extra step, it’s actually very useful in certain situations.

If you have the server capacity and resources to incorporate this method into your daily recon workflow, go for it! However, if you’re someone who doesn’t enjoy wide recon or handling large amounts of data, I recommend using this technique **only** on targets where you plan to go really deep and invest long-term effort.

Personally, I’ve made some great discoveries and found valuable bugs on assets uncovered using this approach. But as I mentioned before, unless you have the necessary infrastructure and time, this isn’t something you want to run on every wide-scope target you come across.

Alright! Thanks for sticking with me to the end, I hope you enjoyed the article and found the technique useful. Wishing you great success and awesome bug discoveries using this approach!

*Until next time — happy hacking, and peace! ✌️*
