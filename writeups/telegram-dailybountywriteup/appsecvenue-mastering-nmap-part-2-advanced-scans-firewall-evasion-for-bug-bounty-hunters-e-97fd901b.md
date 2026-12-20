# Mastering Nmap (Part 2)

- **Source URL:** https://medium.com/@appsecvenue/mastering-nmap-part-2-advanced-scans-firewall-evasion-for-bug-bounty-hunters-e005dcaf21a7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250824174747/https://medium.com/@appsecvenue/mastering-nmap-part-2-advanced-scans-firewall-evasion-for-bug-bounty-hunters-e005dcaf21a7
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10608 (id 10608)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mastering Nmap (Part 2) in 2025 : Advanced Scans & Firewall Evasion for Bug Bounty Hunters

If [Part 1](/p/1af4a3e451a1) showed you how to *knock on the front door* with basic host discovery and port scans, Part 2 is where we learn how to *sneak past the security guards*. But real-world security assessments don’t stop there. Whether you’re a **bug bounty hunter** probing for overlooked services or a **security engineer** validating your organization’s defenses, you’ll need more than the basics.

Modern networks aren’t defenseless. They’re armed with **firewalls, IDS/IPS systems, and logging tools** designed to flag or block obvious scans. Running a plain `nmap target.com` will often get you noticed—or worse, blocked.

That’s where **advanced Nmap scanning techniques** come into play. These aren’t just flashy tricks; they’re practical methods to:

- For **bug bounty hunters**: Evade detection, reduce noise, and uncover services admins thought were hidden.
- For **security teams**: Simulate adversarial behavior to test how well defenses hold up under stealthy scans.

In this post, we’ll cover:

- 🔹 **Stealth scanning**: SYN, FIN, NULL, and Xmas scans for slipping past defenses
- 🔹 **Timing and performance tuning**: From polite scans to ultra-aggressive sweeps
- 🔹 **Firewall/IDS evasion**: Fragmentation, decoys, spoofing, and randomization
- 🔹 **Practical bug bounty & enterprise use cases** with command examples

By the end of this guide, you’ll know how to go **beyond discovery into advanced reconnaissance**, whether you’re sharpening your bug bounty methodology or hardening your organization’s security posture.

By the end, you won’t just know *how* to scan—you’ll know how to **stay invisible while doing it**.

⚠️ **Disclaimer**: Always scan only systems you own or have permission to test. Unauthorized scanning is illegal.


# 1. Stealth Scanning Techniques

# 🔸 SYN Scan (-sS) — Half-Open Stealth

The most popular advanced scan. Instead of completing the TCP handshake, Nmap sends a **SYN** and analyzes the response.

`nmap -sS scanme.nmap.org`
📌 **How it works:**

- SYN + SYN/ACK → Port is **open**
- SYN + RST → Port is **closed**
- No response / ICMP → Likely **filtered**

**Use Case:**

- **Bug bounty**: *Quietly enumerate ports without completing connections (less likely to be logged)*.
- **Enterprise**: *Simulate an attacker performing reconnaissance*.

# 🔸 FIN, NULL, and Xmas Scans (sneaky scans)

Some firewalls and IDS primarily filter **SYN packets**. Nmap can use unusual flags to slip past:

```
# FIN scan
nmap -sF scanme.nmap.org  
# NULL scan
nmap -sN scanme.nmap.org 
 
# Xmas scan
nmap -sX scanme.nmap.org
```
📌 **Behavior:**

- If the port is **closed** → Target replies with RST.
- If the port is **open** → No response (RFC 793 quirk).

**Use Case:**

- **Bug bounty**: *Catch services admins assumed were “hidden behind a firewall.”*
- **Enterprise**: *Validate that firewalls/IDS detect and block* ***non-standard scans****.*

# 2. Firewall & IDS Evasion

Sometimes stealthy scans aren’t enough — you’ll need to trick firewalls and IDS into ignoring you.

# 🔸 Packet Fragmentation (-f)

Splits packets into tiny chunks to slip past packet filters:

`nmap -f scanme.nmap.org`
📌 Some older firewalls struggle to reassemble fragmented packets, letting your scan sneak through.

# 🔸 Decoys ( — decoy)

Make it look like multiple IPs are scanning the target, hiding your real source:

`nmap -D RND:10 scanme.nmap.org`
This adds 10 random decoys. The target will see many IPs scanning, not just you.

# 🔸 Spoofed Source IP (-S)

Fake the source IP to make scans harder to trace:

`nmap -S 192.168.1.100 scanme.nmap.org`
⚠️ Requires special conditions (e.g., root/admin privileges + routing).

# 🔸 Randomize Scan Order (-r)

Instead of scanning ports sequentially, randomize them to avoid pattern detection:

`nmap -p 1-65535 -r scanme.nmap.org`
# 3. Timing & Performance Tuning

Firewalls and IDS often flag **fast, aggressive scans**. You can tune Nmap’s speed with the `-T` option:

```
# Paranoid (extremely slow, avoids detection)
nmap -T0 scanme.nmap.org  
# Sneaky (slow but practical)
nmap -T1 scanme.nmap.org  
# Normal
nmap -T3 scanme.nmap.org  
# Aggressive (fast, noisy)
nmap -T4 scanme.nmap.org  
# Insane (very fast, triggers defenses)
nmap -T5 scanme.nmap.org
```
**Pro Tip 💡**: Start with **T2/T3** for stealth, and only use **T4/T5** in internal tests where speed matters more than stealth.

# 4. Real-World Use Cases

✅ **Bug Bounty Hunter Example**

*You’re testing an e-commerce site behind Cloudflare. A normal scan gets blocked. Using a NULL scan (-sN)with fragmentation (-f), you discover port 8080/tcp running an exposed admin panel.*


✅ **Enterprise Security Example**

*During an internal pentest, you run decoy scans ( — decoy) to simulate a distributed attack. The SOC analysts review logs to see if they can spot the real source IP.*


# 5. Best Practices for Advanced Scanning

- 🛡️ Always scan responsibly — get written permission.
- 🎯 Start with stealth scans before moving to evasions.
- 🕵️ Combine evasion techniques (e.g., SYN + fragmentation + timing).
- 📑 Document findings: Security teams need actionable evidence.

# Shell Script — stealth and evasion techniques

```
#!/bin/bash
# Advanced Nmap scanning script with stealth and evasion techniques
TARGET=$1
if [ -z "$TARGET" ]; then
  echo "Usage: $0 <target>"
  exit 1
fi
# Stealth Scanning
echo "Running SYN Scan..."
nmap -sS "$TARGET" -oN syn_scan_results.txt
echo "Running FIN Scan..."
nmap -sF "$TARGET" -oN fin_scan_results.txt
echo "Running NULL Scan..."
nmap -sN "$TARGET" -oN null_scan_results.txt
echo "Running Xmas Scan..."
nmap -sX "$TARGET" -oN xmas_scan_results.txt
# Firewall/IDS Evasion
echo "Running Fragmented Scan..."
nmap -f "$TARGET" -oN fragmented_scan_results.txt
echo "Running Scan with 10 Random Decoys..."
nmap -D RND:10 "$TARGET" -oN decoy_scan_results.txt
echo "Running Scan with Randomized Port Order..."
nmap -p 1-65535 -r "$TARGET" -oN random_port_scan_results.txt
# Timing and Performance Tuning
echo "Running Paranoid Scan (T0)..."
nmap -T0 "$TARGET" -oN paranoid_scan_results.txt
echo "Running Sneaky Scan (T1)..."
nmap -T1 "$TARGET" -oN sneaky_scan_results.txt
echo "Running Normal Scan (T3)..."
nmap -T3 "$TARGET" -oN normal_scan_results.txt
echo "All scans completed. Results saved to respective text files."
```
# Python Script — stealth and evasion techniques

```
import nmap
import time
# Initialize the PortScanner
nm = nmap.PortScanner()
# Target input
target = input("Enter the target IP/domain: ")
# Stealth Scanning
print("Running SYN Scan...")
nm.scan(target, arguments="-sS -oN syn_scan_results.txt")
time.sleep(2)
print("Running FIN Scan...")
nm.scan(target, arguments="-sF -oN fin_scan_results.txt")
time.sleep(2)
print("Running NULL Scan...")
nm.scan(target, arguments="-sN -oN null_scan_results.txt")
time.sleep(2)
print("Running Xmas Scan...")
nm.scan(target, arguments="-sX -oN xmas_scan_results.txt")
time.sleep(2)
# Firewall/IDS Evasion
print("Running Fragmented Scan...")
nm.scan(target, arguments="-f -oN fragmented_scan_results.txt")
time.sleep(2)
print("Running Scan with 10 Random Decoys...")
nm.scan(target, arguments="-D RND:10 -oN decoy_scan_results.txt")
time.sleep(2)
print("Running Scan with Randomized Port Order...")
nm.scan(target, arguments="-p 1-65535 -r -oN random_port_scan_results.txt")
time.sleep(2)
# Timing and Performance Tuning
print("Running Paranoid Scan (T0)...")
nm.scan(target, arguments="-T0 -oN paranoid_scan_results.txt")
time.sleep(2)
print("Running Sneaky Scan (T1)...")
nm.scan(target, arguments="-T1 -oN sneaky_scan_results.txt")
time.sleep(2)
print("Running Normal Scan (T3)...")
nm.scan(target, arguments="-T3 -oN normal_scan_results.txt")
time.sleep(2)
print("All scans completed. Results saved to respective text files.")
```
# What’s Next?

With stealth and evasion under your belt, you’re now thinking like an adversary — or testing like a defender.

In **Part 3**, we’ll explore **Nmap scripting (NSE)** for vulnerability detection and automation — the real power of Nmap beyond just scanning.

👉 Want to dig deeper? Visit the official docs at [nmap.org](https://nmap.org/).

💬 **Your turn**:

- **Bug bounty folks** — what’s your favorite stealth trick?
- **Security pros** — how do you train teams against evasive scans?

👏 If this helped, give it a clap (or 50)!
