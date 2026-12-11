# How I found my first bug in 2 hours

- **Source URL:** https://arcy-02.medium.com/how-i-found-my-first-bug-in-2-hours-blind-sqli-time-based-sql-injection-cb31b95eb7ac?source=rss------bug_bounty-5
- **Fetched from:** https://arcy-02.medium.com/feed
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 13874)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How I found my first bug in 2 hours:(Blind SQLi)Time based SQL Injection.

Hello Guys,

I’m Arcy a cyber security researcher and a bug bounty hunter.

In this write-up, I want to share my first bug hunting experience with you. I discovered a time-based SQL injection vulnerability on a target. I’ll refer to as **brekke.com**, from basic recon techniques to a whole database dump.

Our target was a private program, so I altered the target name to **brekke.com**.

Before we dive into the bug bounty POC, let’s briefly understand SQL injections.

### What is SQL Injection?

SQL(Structured Query Language) Injection (SQLi) is a type of cyberattack where an attacker manipulates a website’s database query by inserting malicious SQL code into input fields such as login forms, search bars, or URL parameters.

It happens when an application does not properly validate or sanitize user input before sending it to the database.

### 1. Bug Bounty Begins…..

When I started testing the target, the first thing I focused on was reconnaissance, since that’s usually where every bug bounty hunt begins. My goal was to understand how the application worked and identify anything that looked unusual or exposed.

For recon this target , I normally use tools like:

- Burp Suite
- Subfinder
- Gobuster
- Google Dorking
- sqlmap

But interestingly, for this finding, Burp Suite alone turned out to be enough.

I began by routing the application traffic through Burp Suite and casually exploring the website like a normal user. As I navigated through different pages and features, I captured every request and response to better understand the application.

This is something I always do during bug hunting because even small details in requests can sometimes lead to interesting findings. While reviewing the captured traffic, I came across a few endpoints that looked sensitive and were worth investigating further.

I tested those sensitive endpoints again, and finally I ended up with this one that led me to the exploitation.

https://brekke.com/BRK\_Website/CMS/tag/tag\_detail.php?page\_name=demo-page

That was a “.php” endpoint that took input via the “page\_name” parameter and did not check for any input validation.

### 2. Testing Phase

Here you think guys how this above URL endpoint looks vulnerable, so i will show you here.

First i send that normal request with quote mark at end

https://brekke.ru/BRK\_Website/CMS/tag/tag\_detail.php?page\_name=demo-page'

Here is the request showing the server error.

Then I tested some payloads, and this one was accepted on the server side. This is the time-based SQL injection.

Payload : '+(select\*from(select(sleep(20)))a)+'

The request i send to the server.

The response I got from the server shows a response time of 21 seconds, which we injected in the payload.

Although it looks too easy in this write-up, it actually takes a lot of time, patience, and testing to expose this vulnerability. I had to test multiple endpoints and modify requests in different ways before finally confirming the issue. Most findings usually come after a lot of failed attempts, and this was one of them.

### Not done yet

This is not the end of this write-up.

After confirming this vulnerability, the black hat hacker inside me woke up, and unethical thoughts made me want to exploit it.

Note: After confirming the vulnerability, I talked to the client and got their consent for exploitation.

### 3. Exploitation

I pulled out my arsenal (Kali Linux) and started the attack using the sqlmap tool.

I used sqlmap to see whether I could gain database access.

Here what found , i got 50+ database tables and too many sensitive data. 

I show you some glimpse of it.

Note: The representation of exploited database is not same as original and i have altered it and the solely purpose of this write-up is to spread the knowledge of the security concepts.

Finally here is the end of the write-up.

Stay curious. Stay ethical. And never stop hacking.

Good By………
