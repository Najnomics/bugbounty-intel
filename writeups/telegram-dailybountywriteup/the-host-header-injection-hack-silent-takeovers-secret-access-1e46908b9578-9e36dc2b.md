# The Host Header Injection Hack — Silent Takeovers & Secret Access

- **Source URL:** https://su6osec.medium.com/the-host-header-injection-hack-silent-takeovers-secret-access-1e46908b9578?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905222049/https://su6osec.medium.com/the-host-header-injection-hack-silent-takeovers-secret-access-1e46908b9578
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10159 (id 10159)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🧠 The Host Header Injection Hack — Silent Takeovers & Secret Access

Hey Hackers 🫡

Let me ask you something:

Have you ever scanned a target, everything looks perfect, no errors… but something inside you whispers:

“What if they’re trusting the wrong thing?”


You’ve fuzzed all the inputs. You’ve poked every endpoint. But… have you ever tested the Host header?

If not, you might be missing one of the most dangerously quiet attack vectors in modern web applications.

## 🔍 What is Host Header Injection? 🧩

The Host header is part of every HTTP request. It tells the server which domain you’re trying to reach.

**Example**:

```
GET /login HTTP/1.1  
Host: example.com
```
Sounds innocent, right?

But what if you changed it to:

`Host: evil.com`
Or even:

`Host: attacker.yourdomain.com`
If the backend app uses this header to build links, send emails, redirect users, or verify internal logic… congratulations — you’re in.

Why? Because many developers trust this header blindly, assuming it always comes from their infrastructure.

That’s a trap. And that’s where we strike.

## Why It Matters: High-Impact, Low-Noise Vulnerabilities 💣

This isn’t about crashing stuff.

This is about quietly inserting yourself into trusted flows — password resets, internal API calls, admin redirects — and turning the app **against itself**.

Here’s what Host Header Injection enables:

- **Password Reset Poisoning**
→ Trick the system into sending your domain in reset emails.
- **SSRF (Server-Side Request Forgery)**
→ Backend fetches Host headers? You may trigger internal requests.
- **Open Redirects**
→ Redirect users to phishing sites, with the app’s blessing.
- **Cache Poisoning**
→ Different hosts = different cache keys = poisoned content.
- **Bypass Access Control**
→ If Host is used in access logic (very rare but gold).

## Real-Life Examples from the Bug Bounty World 🧠

Let’s break down a few killer bugs that earned real bounties and respect:

### Bugcrowd Hall of Fame — Password Reset Hijack

A researcher found a site sending reset links using the Host header:

`Host: attacker.com`
The email arrived with:

`https://attacker.com/reset?token=abcd1234`
Impact? 🤑 User clicks the link — attacker captures token. Account takeover.

**Pro Tip**: Use [requestbin.net](https://requestbin.net) or [Burp Collaborator](https://portswigger.net/burp/documentation/collaborator) to receive those poisoned links.


## SSRF via Avatar Fetch

A site allowed users to upload profile pictures **by URL**.

When you submitted this:

`http://yourtoken.canarytokens.com/pic.png`
The system fetched it… and included your Host header.

Combine that with X-Forwarded-Host: internal-system?

Boom: SSRF + data leakage.

**Pro Tool**: Use [Interactsh](https://github.com/projectdiscovery/interactsh) to get DNS + HTTP callbacks for this trick.


## Tools & Techniques for Real Bug Bounty Hunts 🛠️

Here’s how the pros hunt Host Header Injection quietly but effectively:

### 📍 Burp Suite Match & Replace

Automatically inject custom Host headers into every request.

**Steps:**

1. Open Burp → “Match and Replace”
2. Set rule to match “Host” and replace with “your.evilhost.com”
3. Start browsing the site — Burp does the rest.

Perfect for detecting:

- Poisoned reset emails
- Phishing link vectors
- SSRF attempts

### Custom Headers: Test These Too

- X-Forwarded-Host
- X-Host
- Forwarded
- X-Forwarded-Server

Why? Because **reverse proxies and load balancers** often use these to decide how to route traffic.

### 📍 Monitor Responses & Behavior

Look for:

- Absolute URLs with your domain
- Error messages mentioning your host
- DNS pings or HTTP calls to your server
- Behavior changes across different domains

**Realistic Payload to Try:**


```
Host: evil.com
X-Forwarded-Host: evil.com
```
## 🧠 The Psychology Behind This Attack 🧠

Most developers **never consider headers as attack surface**. They focus on:

- Input fields
- Forms
- URLs
- Files

This creates a **blind spot** — a security vacuum — where headers like Host can wreak silent havoc.

As a hacker, your goal is to **think differently**:

Instead of attacking the frontend, influence how the **backend sees the world**.


That’s how pros slip past detection and catch high-severity bugs.

## Final Advice for Hackers in the Arena 🎯

- Don’t fuzz blindly. **Think like the app**: “Where is this value being reused or echoed?”
- Always test for **context**: Is this reflected in emails? Links? Redirects?
- Combine this with **Canary Tokens** to track invisible hits.
- Mix headers + payloads for hybrid attacks:

```
Host: yourtoken.interact.sh
Referer: evil.com
X-Forwarded-For: 127.0.0.1
```
- Read real reports on platforms like HackerOne and Bugcrowd to see **how top hunters think**.

## Over to You, Hackers 🚀

Have you ever caught a Host Header injection bug? Or poisoned a password reset link silently?

Share your story in the comments below — and tag a friend who needs to **stop ignoring headers**.

The next time the app responds perfectly, ask yourself: *“Is it trusting me too much?”*

Silence is not safety.

Silence might be your invitation.

Plant the header. Let it sit.

### **Watch the system betray itself.**

See you in the next hack — quietly climbing the leaderboard.

— 🫡
