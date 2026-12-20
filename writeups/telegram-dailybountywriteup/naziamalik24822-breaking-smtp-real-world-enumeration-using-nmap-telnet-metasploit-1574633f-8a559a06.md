# Breaking SMTP

- **Source URL:** https://medium.com/@naziamalik24822/breaking-smtp-real-world-enumeration-using-nmap-telnet-metasploit-1574633f4f52?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822042615/https://medium.com/@naziamalik24822/breaking-smtp-real-world-enumeration-using-nmap-telnet-metasploit-1574633f4f52
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10245 (id 10245)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🧠 Breaking SMTP: Real-World Enumeration Using Nmap, Telnet & Metasploit

By Nazia Mobeen

“Breaking things to make them stronger — one vulnerability at a time.”

🧩 Introduction

SMTP, or Simple Mail Transfer Protocol, is a vital service in any network — but also one that’s frequently overlooked in security hardening. During a recent hands-on assessment on a test machine (150.1.7.104), I conducted SMTP enumeration using Nmap, Telnet, and Metasploit Framework, revealing how exposed this protocol can be if misconfigured.

🔍 Step 1: Nmap SMTP Enumeration

I began with Nmap to check open ports and extract supported SMTP commands.

🔹 Command:

🔹 Result:

Port 25 was open

Detected service: Postfix (Ubuntu).

Supported commands: PIPELINING, SIZE, VRFY, ETRN, STARTTLS, ENHANCEDSTATUSCODES.

This confirms that the SMTP server accepts commands that could potentially be abused for user enumeration.

🔍 Step 2: SMTP User Enumeration with Nmap

Next, I tried an NSE script for user enumeration.

🔹 Command:

🔹 Result:

The script was triggered but returned an unhandled status code.

This means the server responds — but not in a standard way that the script expects.

💡 Interpretation: Even if NSE scripts don’t return full results, they reveal how the server reacts — which is useful during manual testing.

🛠 Step 3: Manual SMTP Interaction via Telnet

Using Telnet, I connected directly to the SMTP server.

🔹 Command:

After connecting, I manually issued:

HELO kali.local

VRFY root

RCPT TO:user@localdomain

💡 Observation: Some queries triggered different responses, hinting at whether usernames exist — an important clue for user enumeration.

💣 Step 4: Metasploit Framework — SMTP Enumeration

I automated enumeration using Metasploit modules.

🔹 SMTP Version Detection:

✔ Response:

🔹 User Enumeration Module:

🎯 Valid Users Found:

📌 These are real Linux system accounts, often reused in various services. An attacker could use these for brute-force or lateral movement attempts.

🛡️ Takeaway for Defenders

✅ Disable or limit VRFY/EXPN commands in your Postfix or Sendmail config.

✅ Use firewall rules to limit access to port 25.

✅ Enable logging and alerts for unusual SMTP behavior.

✅ If SMTP isn’t required externally — don’t expose it publicly.

🎯 Conclusion

Enumeration is the foundation of ethical hacking — and as this exercise shows, SMTP services can reveal a goldmine of information if not carefully hardened.

📚 I hope this practical example inspires others learning offensive security to go beyond theory and dive deep into real-world protocols.

Let’s keep breaking things — to build them stronger.

Follow me on Medium and LinkedIn for more hands-on cybersecurity walkthroughs.

#SMTP #Metasploit #Nmap #Telnet #EthicalHacking #PenetrationTesting #Linux #InfoSec #SMTPEnumeration #Cybersecurity #NaziaMobeen
