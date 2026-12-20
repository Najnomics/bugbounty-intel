# Learning

- **Source URL:** https://medium.com/@vikram38503/learning-mastering-nmap-for-network-recon-78b8dbeb4568?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143443/https://medium.com/@vikram38503/learning-mastering-nmap-for-network-recon-78b8dbeb4568
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10963 (id 10963)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
🚀 Today Learning : Mastering Nmap for Network Recon 🔍

Today I focused on Nmap — one of the core tools for network reconnaissance and service discovery.Nmap helps you understand live hosts, open ports, running services, OS fingerprints, and much more.For any infrastructure-level bug bounty work, learning Nmap properly is essential.

🔧 What I Covered

🔹 Enumeration → Gather an accurate view of hosts and network layout

🔹 Host Discovery → Find which IPs are alive using ARP / TCP / UDP / ICMP probes

🔹 Port Discovery → Identify open ports and build a list of services to test further

🔹 Service & Version Detection → Detect the service running on a port and its version

🔹 OS Detection → Fingerprint the operating system to guide exploit research

🔹 Exploit Research → Once you know service & version, look for safe, authorized ways to test or report vulnerabilities

🧭 Host Discovery Commands (Examples)

Run these from a terminal (Kali / VPS / local lab). Replace target\_ip with your scope-approved IPs.

⚡ Quick Discovery → nmap -Ps -sn target\_ip — reason

📡 ARP Discovery → nmap -PR -sn target\_ip — reason

📶 ICMP Discovery → nmap -PE -sn target\_ip — reason

🔗 TCP SYN Discovery → nmap -PS -sn target\_ip — reason

📦 UDP Discovery → nmap -PU -sn target\_ip — reason

💡 — reason shows why Nmap marked a host/port as up or down.

🔎 Port & Service Discovery

🔹 Full Port Scan → nmap -p 1–65535 target\_ip

🔹 Top 100 Ports → nmap — top-ports 100 target\_ip

🔹 Service Detection → nmap -sV target\_ip

🔹 Aggressive Scan → nmap -A target\_ip

🔹 Scan from List → nmap -iL targets.txt

🧾 Port States Explained

🟢 open → Service is accepting connections

🔴 closed → Reachable but no service listening

🟡 filtered → Blocked by firewall

⚪ unfiltered → Reachable, but state unknown

🔵 open|filtered → Ambiguous (often UDP)

🟤 closed|filtered → Ambiguous

🐚 Wireshark (Capture Requests)

📡 Used Wireshark to capture and analyze requests during scans.

Super helpful for debugging and protocol analysis — but only in labs or authorized scopes.

✅ Best Practices & Ethical Notes

✔️ Always scan only in scope (your lab, your VPS, or bug bounty programs)

✔️ Start simple → Host discovery & top ports, then go deeper

✔️ Save outputs → nmap -oA scan\_results target\_ip

✔️ Use results to guide safe vulnerability testing or responsible reporting

🔭 Next Steps I’ll Take

🔹 Use -sV with NSE scripts for deeper analysis

🔹 Correlate results with DNS recon tools (like dnsx)

🔹 Match detected versions with CVEs (for responsible testing only)
