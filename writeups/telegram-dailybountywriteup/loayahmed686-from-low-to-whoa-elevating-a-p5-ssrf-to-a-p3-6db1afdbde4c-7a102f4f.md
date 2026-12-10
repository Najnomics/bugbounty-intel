# From Low to Whoa

- **Source URL:** https://medium.com/@loayahmed686/from-low-to-whoa-elevating-a-p5-ssrf-to-a-p3-6db1afdbde4c?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@loayahmed686
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 8536)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Welcome back! It hasn’t been long since my last write-up, but today I have something particularly intriguing to share. Initially, the vulnerability was accepted as an HTTP Ping back, but the triager wasn’t convinced. They closed the report and downgraded it to P5, citing that it had no real impact. To be fair, they weren’t entirely wrong at that stage, the vulnerability didn’t seem impactful. However, I wasn’t ready to give up. Instead, I decided to dig deeper and investigate further

Next, I decided to explore the application in greater depth. It turned out to be a system for uploading images or files to storage (the same area where I discovered the vulnerability in my previous write-up — highly recommend checking it out!). The application was well-secured, as it blocked attempts to use localhost, 127.0.0.1, or ::1.

All these attempts failed due to the presence of a **whitelist**, which strictly controlled the allowed addresses

I then decided to test for **SSRF Port Scanning** and service enumeration using **time delay exploitation**. That’s when I found my way in! By utilizing a local IP address, such as 192.168.1.x, I was able to successfully perform port scanning

Yet again, new challenges emerged. The triage team wasn’t convinced and argued that the time delay wasn’t necessarily a definitive indicator of **SSRF** it could simply be the server or proxy blocking the request in some way. They had a valid point, at this stage, the vulnerability wasn’t 100% clear to them. But that’s okay every problem has a solution, right ?

And that’s when the magic solution came into play: **DNS Rebinding**! If you haven’t heard of it before, I highly recommend checking it out on Wikipedia. It’s an incredibly effective technique and well worth exploring

### Detailed and Practical Explanation of DNS Rebinding:

**DNS Rebinding** is an attack technique that leverages the behavior of the DNS system to resolve a domain name to a different IP address after the initial resolution. The primary goal is to bypass browser security mechanisms, such as the Same Origin Policy, or SSRF whitelisting , enabling the attacker to access internal or restricted network resources.

#### How It Works:

1. **Set Up a Malicious DNS Server**:
The attacker creates a DNS server they control. (local host in our case)
2. **Return an External IP First**:
When the victim queries the domain, the malicious server initially resolves it to an external IP, allowing communication with the attacker’s server.
3. **Switch to an Internal IP**:
After a short delay, the DNS server changes the domain’s resolution to an internal IP, such as 127.0.0.1 or a local network address like 192.168.1.x.
4. **Launch the Attack**:
Using the victim’s browser, the attacker sends requests to internal resources through the same domain, bypassing security restrictions.

#### Practical Example:

- The victim visits a malicious website controlled by the attacker.
- JavaScript running on the site initiates requests to the attacker’s domain.
- Once the domain is rebound to an internal IP (e.g., 192.168.1.1), the attacker can exploit internal applications or perform port scans.

#### Use Cases:

- **Port Scanning**: Identifying open ports within the local network.
- **Internal Application Exploitation**: Interacting with APIs or applications that are not meant to be exposed externally (our case)

the DNS rebinding link : [https://lock.cmpxchg8b.com/rebinder.html](https://lock.cmpxchg8b.com/rebinder.html)

And so, the experiment began anew. I set localhost as the first IP, while the second IP didn’t matter much in my case. I used Facebook’s DNS as an example, as the goal was simply to trick the application.

Next, I created a DNS server based on these parameters, and the moment of truth arrived!

The attack was successful! I managed to access the internal **Squid Proxy**.

However, what limited the impact of the vulnerability was the presence of the proxy as a barrier, which I couldn’t bypass. Without it, the vulnerability could have easily been escalated to a P1 or P2 severity level.

Still, I’m satisfied with the outcome.

This experience taught me invaluable lessons and techniques that far outweigh any monetary reward

Conclusion **:**

1- Always trust your instincts and keep trying, again and again. Don’t get discouraged by a failed attempt always strive for the best.

2- Whenever possible, make your reports detailed for the platform, helping them complete the task while ensuring both your rights and their convenience.

3- And finally, never stop learning. In every situation, pick up new methods and techniques. Even if you fail or don’t earn a monetary reward, your real prize will be the knowledge you gained and your ongoing search for information.

Best regards
