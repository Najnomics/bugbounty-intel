# Ignoring a Firebase Public Configuration?

- **Source URL:** https://medium.com/@m0n3m/ignoring-a-firebase-public-configuration-9ccb9159abb5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261116175021/https://medium.com/@m0n3m/ignoring-a-firebase-public-configuration-9ccb9159abb5
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11484 (id 11484)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Ignoring a Firebase Public Configuration? I’ll Show You How to Turn It Into a PII Disclosure with $10K bounty

Hey everyone 👋, I’m ***m0n3m***, and today I want to take you through a story that still stings — a vulnerability that could’ve earned me **$10,000**, but instead turned into one of the most valuable lessons of my bug hunting journey.

This isn’t just a “here’s the bug, here’s the payout” story — it’s the behind the scenes of how I stumbled upon a huge Firebase misconfiguration, the steps I took, the emotions along the way, and how I lost the bounty (but gained experience that no money can buy).

So grab your coffee ☕, sit back, and let’s dive in.

### 🕵️♂️ The Beginning — A Suspicious Subdomain

It all started during one of my late-night recon sessions. 

You know that quiet moment when everyone’s asleep, and you’re just running your enumeration tools — hoping one of those subdomains pops up as something interesting?

That’s when I saw it. 

A subdomain named \`**outlet.target.com**\`.

Not the main store. Not a staging environment. Just “outlet”. 

It felt… different. Off.

And that little feeling — the one every hunter knows — said: 

> “Check it. Something’s there.” 🔍

### 🌐 Step 1: A Peek Behind the Curtain (urlscan.io)

I started with [**https://urlscan.io**](<https://urlscan.io)**>) — my go-to tool to see what files a site loads automatically. 

A few seconds in, I noticed something interesting: **a ton of JavaScript files.**

JavaScript files are goldmines. They talk to APIs, contain configurations, and sometimes… **secrets**. 🗝️ 

So naturally, I decided to go deeper.

### 🕳️ Step 2: Time Travel with WaybackURLs

Next, I fired up **WaybackURLs** to pull every URL ever indexed for that domain:

`echo "https://outlet.target.com" | waybackurls >> output.txt`
The result? A long list of historical URLs.

But I wasn’t interested in all of them — I wanted the JS files.

So I filtered them:

`cat output.txt | grep -E "\.js" >> js.txt`
Now I had a neat little list of `.js` files that might hold something juicy. 😏

### Step 3: The Secrets Within (Mantra Scan)

It was time to unleash **Mantra** — one of my favorite tools for scanning JavaScript files for secrets.

I ran:

`cat js.txt | mantra`
Mantra started doing its thing — scanning line by line, function by function — and suddenly, something caught my eye.

A **Google API key** starting with `AIza...`.

Now normally, I’d ignore that. Most of those are just harmless Google Maps keys — often out of scope.

But right next to it… I saw a file named **fire-base.js**

That name alone made my brain light up like a Christmas tree. 🎄

### 🔥 Step 4: The Firebase Discovery

I opened the `fire-base.js` file.

Inside it was a full **Firebase public configuration** — all the typical parameters:

- `apiKey`
- `authDomain`
- `projectId`
- `storageBucket`

At this point, nothing illegal or crazy — it’s common to find public Firebase configs.

But the real question was… **how permissive is it?**

Could I just *initialize* it and poke around?

Or was it locked down properly?

There was only one way to find out.

### 🧪 Step 5: Testing the Waters

First, I tried some quick checks:

- Using the key directly for basic API calls
- Running **dirsearch** against the Firebase endpoint to look for open directories

But everything returned `403 Forbidden`.

Dead ends.

## Get M0n3m’s stories in your inbox

Join Medium for free to get updates from this writer.

For a second, I almost gave up.

*“Maybe it’s nothing,” I thought. “Probably just a normal public config.”*


But something in me said:

*“You’ve come this far. Try one more thing.”*


That one decision changed everything. ⚡

### 💻 Step 6: Writing My Own Firebase Script — The Turning Point

At this stage, I realized that I’d reached the limits of simple requests. So, I decided to take a different path — to **become the client itself**.

I opened my editor, took a sip of coffee ☕, and started writing a small script using the Firebase SDK. It basically replicated how the app’s real users interacted with Firebase.

Instead of just sending raw HTTP requests, I began experimenting with how the actual client functions worked. I tested one that could list stored files and played around with the `prefix` parameter to explore how data was organized inside the storage.

And then — boom 💥 — once I ran the script, things got really interesting. I started seeing responses that weren’t visible through direct API calls. It felt like I’d just unlocked a hidden layer of the system, one that only revealed itself when I thought like the application itself.

That was the moment it all clicked: **sometimes the real breakthrough in bug hunting comes not from attacking the system, but from understanding how it truly thinks.**

## 🧱 Step 7: The Data Flood

I could see everything:

- Admin files
- Product images
- Internal documents
- And a folder named… **ShippingLabels/**

I tried checking the admin files, but unfortunately, they were all just **font files and images** — nothing related to the site itself

However, I tried checking the **shipping labels** folder,which I expected to return a **403 Forbidden** error, but I was **surprised**.

**no restrictions — everything loaded freely.**💥

Each file was a shipping label containing **real customer data**:

Names, phone numbers, addresses, order IDs, and even warehouse info.

I kept scrolling — and realized the magnitude.

More than **75,000 shipping labels** were exposed.

It wasn’t just a bug. It was a **data leak**. 😨

### 📩 Step 8: The Report

I wrote a detailed report, explaining every step:

- How I found the outlet subdomain
- The JS analysis
- The Firebase discovery
- The SDK initialization
- The exposure proof

I sent it to the company and waited.

Five days. Ten days. Fifteen.

Finally, I got a reply.

Rejected. ❌

Why? Because the Firebase project belonged to a **third-party vendor**.

It wasn’t in scope.

So even though I had proof of a massive leak — no bounty, no recognition.

Just… a lesson.

### 💬 The Ending — No Money, But a Story Worth Sharing

Yeah, losing $10K hurt.

But what I gained was far more valuable — a real reminder of why I love this field.

It’s not just about bounties; it’s about curiosity, persistence, and responsibility.

If this story helped you, share it with your hacker friends.

Give it a clap, drop a comment, or follow — it keeps me motivated to share more real stories from the trenches.

Stay curious. Stay ethical.

And remember: **sometimes the best reward isn’t money — it’s the story you get to tell.**

You can follow me on LinkedIn 👇🏻[https://www.linkedin.com/in/mon3m-rt-162933315](https://www.linkedin.com/in/mon3m-rt-162933315)

Happy hacking,

***M0n3m***.
