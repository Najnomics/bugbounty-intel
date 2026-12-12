# How I Solved All Challenges in the CloudSEK Hiring CTF (Round 1)

- **Source URL:** https://medium.com/@an.anonymous.school/how-i-solved-all-challenges-in-the-cloudsek-hiring-ctf-round-1-a-complete-walkthrough-7d75a9b84c28?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251231141911/https://medium.com/@an.anonymous.school/how-i-solved-all-challenges-in-the-cloudsek-hiring-ctf-round-1-a-complete-walkthrough-7d75a9b84c28
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12146 (id 12146)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Solved All Challenges in the CloudSEK Hiring CTF (Round 1): A Complete Walkthrough

*From Python automation to PHP Type Juggling and JWT Forgery — here is how I cleared the board.*

Recently, I participated in the **CloudSEK CTF (Round 1)**, a capture-the-flag event designed as part of their hiring process. The event featured four distinct challenges testing Scripting, Web Exploitation, Code Review, and Mobile/API Security.

I am happy to share that I managed to solve **4/4 challenges**, securing a total score of **400 points**.

In this write-up, I will break down every single challenge, explaining not just the *solution*, but the *thought process* that led me there. Let’s dive in.

## 1. Nitro (Scripting) — 100 Points

**Objective:** Beat the clock using automation.

The first challenge was a classic “sanity check” for scripting skills. The target URL (`http://15.206.47.5:9090`) presented a simple premise: **"Only automation will beat the clock."**.

## The Logic

Upon investigating the `/task` endpoint, the server provided a random string inside a small HTML snippet. The instructions were specific:

1. Fetch the random string.
2. Reverse it.
3. Base64 encode the reversed value.
4. Wrap it in a specific format: `CSK__{payload}__2025`.
5. POST the result to `/submit` before the timer expires.

Manual attempts were impossible because of the strict per-session timer7.

## The Solution

I wrote a Python script using `requests` and `re` (regex) to automate the loop. The script fetched the token, performed the transformations, and submitted it instantly until the flag was returned.

```
import requests
import base64
import re
import time
url = "http://15.206.47.5:9090"
s = requests.Session()
while True:
    # 1. Fetch the Task
    r = s.get(url + "/task")
    text = re.sub(r'<.*?>', '', r.text).strip()
    words = re.findall(r'\w+', text)
    
    # 2. Extract Token (Logic to find the longest word)
    if not words: continue
    token = sorted(words, key=len, reverse=True)[0]
    
    # 3. Process: Reverse -> Base64
    rev = token[::-1]
    enc = base64.b64encode(rev.encode()).decode()
    final = f"CSK__{enc}__2025"
    
    # 4. Submit
    res = s.post(url + "/submit", data=final)
    print(token, "->", final)
    
    # 5. Check for Flag
    if "Flag" in res.text:
        print(res.text)
        break
    time.sleep(0.05)
```
**Flag:** `ClouDsEk_ReSeArCH_tEaM_CTF_2025{ab03730caf95ef90a440629bf12228d4}`

## 2. Bad Feedback (Web) — 100 Points

**Objective:** Exploit a feedback form to read files from the root directory.

The target was a simple “Feedback Portal” accepting a **Name** and a **Message**. The description hinted: *“Every feedback is accepted at face value, no questions asked.”*

## The “Aha!” Moment

I initially tested for SSTI (Server-Side Template Injection) using `{{7*7}}` and HTML injection using `<h1>hello</h1>`. The HTML injection worked, but didn't reveal anything sensitive.

The breakthrough came when I sent a malformed payload. The server responded with a very specific error:

`Invalid XML: Opening and ending tag mismatch`.

This confirmed that the backend was parsing my input as **XML**, not JSON or plain text. This is the hallmark of an **XXE (XML External Entity)** vulnerability.

## The Exploit

I intercepted the request in Burp Suite and changed the `Content-Type` to `application/xml`. I injected a malicious DOCTYPE to define an external entity that points to `file:///flag.txt` (since the hint said the flag is in the root).

**Payload:**

The server processed the XML, retrieved the contents of `flag.txt`, and reflected it in the "Name" field of the "Thank you" response.

**Flag:** `ClouDsEk_ReSeArCH_tEaM_CTF_2025{b3e0b6d2f1c1a2b4d5e6f71829384756}`

## 3. Triangle (Code Review/Web) — 100 Points

**Objective:** Bypass a 3-step OTP verification.

This challenge presented a login page asking for a Username, Password, and **three** sequential One-Time Passwords (OTPs). The security level claimed to be “Zero Trust”.

## Reconnaissance & Source Code Review

Viewing the HTML source code revealed a crucial comment left by a developer: *“googledream for auth and forget to clean the .bak files”*.

This hint led me to discover backup files:

- `/google2fa.php.bak`
- `/login.php.bak`

Analyzing `login.php.bak` revealed hardcoded credentials:

- **User:** `admin`
- **Password:** `admin`

However, the OTP keys (`key1`, `key2`, `key3`) were generated randomly on every page load using `Google2FA::generate_secret_key()`, making them impossible to predict.

## The Vulnerability: PHP Type Juggling

I analyzed the `verify_key` function in `google2fa.php.bak`. The validation logic contained a fatal flaw:

```
if (self::oath_hotp($binarySeed, $ts) == $key)
    return true;
```
The developer used the **Loose Comparison operator (==)** instead of the Strict Comparison operator (`===`). In PHP, if you compare a String (the generated OTP) with a Boolean `true`, the result is `TRUE`.

## The Exploit

I intercepted the login request and changed the data format to JSON. I set the username/password to admin and forced the OTP parameters to be boolean `true`.

**Payload:**

```
{
"username": "admin",
"password": "admin",
"otp1": true,
"otp2": true,
"otp3": true
}
```
Because `"AnyOTPString" == true` evaluates to true in PHP, the server bypassed the check and returned the flag.

**Flag:** `ClouDsEk_ReSeArCH_tEaM_CTF_2025{474a30a63ef1f14e252dc0922f811b16}`

## 4. Ticket (Mobile/API) — 100 Points

**Objective:** Investigate an Android app report to compromise a customer portal.

This challenge was a treasure hunt that started with OSINT and ended with JWT Forgery.

## Step 1: OSINT & Recon

The challenge pointed to a BeVigil report for `com.strikebank.netbanking`. Scrolling through the report, I found the target IP address: `15.206.47.5.nip.io`.

Even more importantly, the “Possible Secret Detected” section of the report leaked critical data:

- **Encoded JWT Secret:** `c3RyIWszYjRua0AxMDA5JXN1cDNyIXMzY3IzNw==`
- **Username:** `tuhin1729`
- **Password:** `123456`

## Step 2: Port Scanning

The main URL didn’t load, so I ran an Nmap scan (`nmap -Pn`). It revealed port **8443** was open. Visiting `http://15.206.47.5:8443` revealed the "Strike Bank Employee Portal".

## Step 3: JWT Forgery

I logged in using the leaked credentials (`tuhin1729` / `123456`). I was authenticated, but I was just a standard user. To get the flag, I needed to be Admin.

- **Decode the Secret:** I Base64 decoded the secret from the BeVigil report to get: `str!k3b4nk@1009%sup3r!s3cr37`.
- **Forge the Token:** I utilized `jwt.io` to modify my session token. I changed the `"username"` to `"admin"`.
- **Bypass Expiry:** During my first attempt, the server rejected the token. I realized the `exp` (expiry) time was very short. I generated a new token with a future timestamp to ensure it wouldn't expire before I sent it.

I replaced my session cookie with the forged Admin JWT, refreshed the page, and the dashboard welcomed me as “Admin” with the final flag.

**Flag:** `ClouDsEk_ReSeArCH_tEaM_CTF_2025{ccf62117a030691b1ac7013fca4fb685}`

## Conclusion

This CTF was a brilliant mix of challenges that mirror real-world security assessments. It required a diverse skill set:

- **Automation** (Nitro)
- **Input Validation Testing** (Bad Feedback/XXE)
- **Source Code Review & Language Quirks** (Triangle/PHP Type Juggling)
- **Reconnaissance & Cryptography** (Ticket/JWT)

Solving these challenges confirmed the importance of “looking deeper” — whether it’s checking `.bak` files, reading full scan reports, or understanding how a backend parses XML.

*Thanks for reading! If you enjoyed this walkthrough, follow me for more CTF write-ups and security research.*

**If you want orginal report pdf, then please comment your email.**
