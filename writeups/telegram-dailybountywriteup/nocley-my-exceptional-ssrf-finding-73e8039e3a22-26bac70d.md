# My Exceptional SSRF Finding

- **Source URL:** https://medium.com/@nocley/my-exceptional-ssrf-finding-73e8039e3a22?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@nocley
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 9629)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
There’s always a first time for everything, right? Well, let me tell you about my very first time scoring an **Exceptional** rating for an SSRF vulnerability. It was a wild ride, filled with excitement, frustrations, and a couple of *a-ha* moments. If you’re a bug hunter or just someone who loves a good adventure, stick around — I promise this will be worth it!

### What is SSRF?

Server-Side Request Forgery (SSRF) is a security vulnerability that allows an attacker to exploit a server to send requests to internal systems or external services that would normally be inaccessible.

Typically, SSRF occurs when a web application allows users to input a URL to fetch data from an external source without properly validating or filtering the input. Attackers can take advantage of this flaw to:

- **Scan internal networks** and discover services running on open ports.
- **Access internal APIs or administrative systems.**
- **Exploit services running on localhost**, such as Redis, Memcached, or cloud metadata services (http://169.254.169.254).
- **Leverage SSRF to perform advanced attacks** like Remote Code Execution (RCE) or exfiltrate sensitive information.

Here’s a simple example of a request that could lead to SSRF:

GET /fetch?url=http://localhost:8080/admin HTTP/1.1

Host: vulnerable-website.com

If the server does not properly validate the input URL, an attacker can modify the URL to access internal resources or perform other types of attacks.

### The Journey Begins

About two months ago, I met [Tuan](https://app.intigriti.com/researcher/profile/ngosytuan), a Top Hunter on Intigriti. After chatting for a while, we decided to team up for the last week of March. I told him I had never found an **Exceptional** bug before. He simply said, “Believe in yourself, let’s go for it.”

And so, we did.

### Hunting Together

We divided our tasks: I handled exploit, while Tuan focused on identifying viable targets. One evening, I stumbled upon an interesting target with many features exposed. It seemed like the perfect starting point. I told Tuan, and we both dove right in.

In just 15 minutes of poking around and examining logs in Burp Suite, I found a peculiar request:

POST /care/doc/pdf HTTP/2

Host: www.redact.com

Cookie: lang=en

Content-Type: application/x-www-form-urlencoded

Id=311251316629&inline=true&DocumentUrl=\<@base64>a very long base64 string\</@base64>&CSRFToken=123ea9af-1701-4b46-9a83-40bys285d45d

The parameter DocumentUrl instantly caught my eye—there it was, Url, practically waving a flag saying, "Attack me!" I initially considered an IDOR vulnerability, but it didn’t work out. When I decoded the Base64 string, I found a URL beginning with http://172.x.x.x:xxxx. My instincts screamed **SSRF**.

I quickly deployed Collaborator to test for callbacks, and sure enough, I got a pingback. I knew I was on the right path.

### The Attack Begins

I immediately called Tuan to join the hunt. We hit a small snag trying to access it via HTTP. Our initial ideas like RFI and LFI all failed since the header’s content type was set to PDF.

Even when we tried to hit common APIs, it returned 500 errors and caused the API to DOS for a while. It was nearly midnight, and we were both exhausted. But suddenly, it hit me — why only try HTTP? What about file://?

I tested it:

file:///

And it worked!

Success! I began listing files and directories. To automate, I wrote a script with the help of AI to brute-force directories and files:

def download\_file(remote\_path)"

time.sleep(DELAY)

status, response\_text = send\_ssrf\_request(remote\_path)

if status is None:

return False

if status == 200 or ("jpg" not in remote\_path and "png" not in remote\_path and "svg" not in remote\_path):

if not is\_directory\_listing(response\_text):

save\_file(remote\_path, response\_text.encode('utf-8'))

return True

else:

print(f"\[!\] {remote\_path} found!")

return False

elif status == 500:

parent\_path = '/'.join(remote\_path.rstrip('/').split('/')\[:-1\])

print(f"\[!\] Found: {parent\_path} (status 500 from {remote\_path})")

status\_parent, content\_parent = send\_ssrf\_request(parent\_path)

if status\_parent == 200 and content\_parent:

save\_file(parent\_path, content\_parent.encode('utf-8'))

return True

else:

print(f"\[!\] {parent\_path}: (HTTP {status\_parent})")

return False

else:

print(f"\[!\] {remote\_path}: {status}")

return False

In just a few moments, I had practically cloned the server’s directory. I found out the current user was **www-data** and there were no other users with SSH access.

### Taking It to the Next Level

This was my first chance to get an **Exceptional** finding, so I wanted to make it count. It was already past 1 AM, but I kept going. With Tuan’s help, we mapped out the server, found the folders, and began reading configuration files to extract credentials. We downloaded JAR files and analyzed their contents, bit by bit.

Eventually, I called it a night. But the next morning, the triage team confirmed the vulnerability as **Exceptional**. DOS, SSRF, and credential exposure — it all checked out.

### Conclusion

This was my first collaboration, and it was wildly successful. Since then, Tuan and I have found a few more Critical and Exceptional vulnerabilities. Maybe I’ll write about them next time.

**Pro Tip:** A good friend in bug hunting is worth more than gold. And always — always — follow your instincts.

Cheers to many more finds ahead!

fatman & ngosytuan

nocley Team
