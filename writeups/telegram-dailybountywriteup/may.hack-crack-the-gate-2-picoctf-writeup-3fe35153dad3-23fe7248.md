# Crack the Gate 2 — picoCTF Writeup

- **Source URL:** https://medium.com/@may.hack/crack-the-gate-2-picoctf-writeup-3fe35153dad3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260228144137/https://medium.com/@may.hack/crack-the-gate-2-picoctf-writeup-3fe35153dad3
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12971 (id 12971)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Crack the Gate 2 — picoCTF Writeup

## **Challenge Description**

The login system has been upgraded with a basic rate-limiting mechanism that locks out repeated failed attempts from the same source. We are given a known email address: ctf-player@picoctf.org

The goal is to bypass the rate-limiting restriction, successfully log in using the correct password from the provided password list, and retrieve the hidden secret.

**Initial Exploration**


When I opened the challenge website, I saw a standard login form with two fields:

- Password

I entered the provided email address and tested one password from the given password list. The login failed. After a few attempts, the application responded with a rate-limit message:

“Try again in 20 minutes.”

This confirmed that the application had implemented rate limiting to block repeated failed login attempts.

At this point, brute-forcing normally would not work because the server was blocking further attempts from the same source.

**Understanding the Weakness**


The challenge description hinted that the system might still trust user-controlled headers. This immediately suggested that the rate limiting might rely on the client IP address.

Many web applications identify users by their IP address when applying rate limits. If the server trusts headers like: **X-Forwarded-For**

and uses them to determine the client IP, then it may be possible to bypass rate limiting by modifying this header.

The X-Forwarded-For header is typically used when traffic passes through proxies or load balancers. It tells the server the original client IP address.

If the server blindly trusts this header, an attacker can spoof it.

**Approach**


Instead of using Burp Suite, I chose to use the command line with ffuf to automate the attack.

The idea was:

- Change the X-Forwarded-For header for every request.
- Try different passwords from the provided password list.
- Avoid triggering rate limiting by making each request appear as if it came from a different IP.

I ran the following command:

Explanation of the Command

- -X POST — Sends POST requests.
- -u — Target login endpoint.
- -H “Content-Type: application/json”
Specifies JSON request body.
- -H “X-Forwarded-For: FUZZ1” — Spoofs the client IP address. FUZZ1 is replaced with different values.
- -d — JSON login request body.
- -w numbers.txt:FUZZ1 — Supplies different fake IP values for X-Forwarded-For.
- -w passwords.txt:FUZZ2
Supplies passwords from the given password list.
- -mode pitchfork — Iterates both wordlists simultaneously.
- -mc all — Shows all HTTP status codes.

**numbers.txt has**

152.12.198.44

201.244.67.11

82.15.209.130

19.167.3.56

210.88.14.192

64.129.55.7

172.31.255.101

45.20.188.63

111.4.156.22

98.213.78.140

205.10.33.19

3.177.202.89

144.56.12.204

77.109.4.167

198.51.100.4

52.204.11.82

130.44.201.15

25.16.199.123

168.192.1.250

8.22.110.45

After running the command, most responses returned:

429 Too Many Requests

This confirmed that rate limiting was active.

However, one request returned: 200 OK

That meant the login was successful.

I identified the corresponding password from that request and manually logged in through the browser using:

Email: ctf-player@picoctf.org

Password: (the discovered password)

After logging in successfully, an alert box displayed the flag:

picoCTF{xff\_byp4ss\_brut3\_1c447e47}

Challenge solved.

**Why This Method Works**


The rate-limiting mechanism likely tracks login attempts based on the client IP address.

Instead of using the actual network IP, the application trusted the X-Forwarded-For header to determine the client’s source.

Because this header is user-controlled, it can be spoofed. By sending a different value in X-Forwarded-For with each request, the server believed that each login attempt came from a different IP address.

As a result:

- The rate limit was never triggered for a single consistent IP.
- The brute-force attack continued without restriction.
- The correct password was eventually found.

This is a common security mistake. Applications should never blindly trust client-supplied headers for security decisions.

**Security Lesson**


This challenge highlights an important real-world vulnerability:

- Rate limiting based only on IP is weak.
- Trusting user-controlled headers like X-Forwarded-For is dangerous.
- Proper validation should occur at the proxy or load balancer level.
- The backend should use trusted infrastructure values, not raw client headers.

Misconfigured rate limiting can completely fail if it relies on spoofable data.

**📬 Stay Connected**


If you found this helpful and want to learn more about **web security, hands-on labs**, feel free to follow me for upcoming posts.

✍️ Follow me for more cybersecurity write-ups

🔗 **LinkedIn** — [codermayank](https://www.linkedin.com/in/codermayank/)

📸 **Instagram** — [@mayhack\_](http://instagram.com/mayhack_)
