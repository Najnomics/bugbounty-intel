# Mastering Nmap (Part 1) in 2025

- **Source URL:** https://medium.com/@appsecvenue/mastering-nmap-part-1-in-2025-host-discovery-recon-for-bug-bounty-hunters-1af4a3e451a1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250819190956/https://medium.com/@appsecvenue/mastering-nmap-part-1-in-2025-host-discovery-recon-for-bug-bounty-hunters-1af4a3e451a1
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10563 (id 10563)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mastering Nmap (Part 1) in 2025: Host Discovery & Recon for Bug Bounty Hunters

**Ever wondered how professional bug bounty hunters map entire attack surfaces before finding vulnerabilities?**

It starts with one skill: *host discovery*. Before you look for exposed services, SQLi, or misconfigurations, you need to know **which hosts are alive and worth testing**.

That’s where **Nmap** comes in — not just as a scanner, but as a *reconnaissance framework*.

*🔒 Disclaimer: Only scan networks you have permission to test. Unauthorized scanning can get you banned or worse. Use safe targets like scanme.nmap.org or your lab setup.*


# Why Host Discovery Matters in Recon

In bug bounty and red team ops, *time is money*. You don’t want to spend hours scanning dead IPs or firewalled systems. Host discovery helps you:

- **Filter noise** → Identify only active, responding systems in large IP ranges.
- **Prioritize scope** → Target the most responsive assets for deeper scans.
- **Stay stealthy** → Use lighter probes instead of blasting full TCP connections.

Imagine you’ve got a **/22 range from a bug bounty program** (1,024 IPs). Instead of running a full scan on all, you first sweep for live hosts, cutting that list down to maybe 50 active systems.

# Installing Nmap (Quick Ref for Pros)

- **Linux**: `sudo apt install nmap` or `sudo dnf install nmap`
- **macOS**: `brew install nmap`
- **Windows**: Download from [nmap.org](https://nmap.org/) (include Npcap).

Verify with:

`nmap --version`
# Host Discovery Techniques for Security Pros

Nmap offers multiple ways to check if a host is alive. Each method has pros/cons for **stealth, reliability, and evasion**.

# 1. ICMP Echo Scan (Ping Sweep)

`nmap -sn 192.168.1.0/24`
- Sends ICMP Echo requests to find live hosts.
- Fast but easily blocked by firewalls.

🔹 **Pro Tip**: Many enterprise networks block ICMP. Don’t rely only on this.

# 2. TCP SYN Ping

`nmap -PS80,443 10.10.0.0/24`
- Sends SYN probes to specific ports (e.g., 80, 443).
- More likely to bypass ICMP restrictions.

Use Case: Check if web servers are alive in scope.

# 3. TCP ACK Ping

`nmap -PA80,443 10.10.0.0/24`
- Sends ACK packets to test if a firewall allows return traffic.
- Good for environments with strict filtering.

# 4. UDP Ping

`nmap -PU53,161 10.10.0.0/24`
- Sends UDP probes (e.g., DNS on port 53, SNMP on 161).
- Useful for catching UDP services often missed in bug bounties.

# 5. Combining Multiple Methods

`nmap -PE -PS80,443 -PA3389 -PU53 10.10.0.0/24`
- Layered approach: ICMP + SYN + ACK + UDP.
- Increases detection rate when firewalls are unpredictable.

# Beyond “Is Host Up?” — Smarter Recon

When you’ve identified live hosts, go beyond just “up/down.”

- **Save results for chain tools**:

```
nmap -sn -oG livehosts.txt 192.168.1.0/24
grep Up livehosts.txt | cut -d " " -f2 > alive.txt
```
Now you have a clean list of targets to feed into **HTTP probing tools** (`httprobe`, `httpx`) or **subdomain enumeration pipelines**.

- **Stealthier Sweeps for Bounties**

`nmap -sn --max-retries 1 --host-timeout 5s 10.10.0.0/24`
→ Keeps scans fast, avoids tripping IDS.

# Practical Bug Bounty Use Case

Scenario: You’re in a program with the scope `*.target.com`, and you’ve resolved 5,000 subdomains. Now you want to know which ones actually respond.

Pipeline:

1. Resolve subdomains → list of IPs.
2. Run Nmap host discovery with SYN ping.
3. Pipe alive IPs to port scan (`-sS -p-`).
4. Focus testing only on confirmed live hosts.

This approach saves **hours of wasted scans** and helps you go straight for exploitable targets.

# Best Practices for Recon with Nmap

✅ Always start with host discovery → then escalate to service/version scans.

✅ Use `-oA` (output in all formats) for clean reporting.

✅ Blend techniques (ICMP + TCP + UDP) to avoid blind spots.

✅ For stealth: randomize scan order (`--randomize-hosts`).

✅ Respect rate limits: don’t flood bug bounty targets.

# Automating Host Discovery for Bug Bounty Recon

# 🐚 Shell Script — Bug Bounty Recon with Nmap

```
#!/bin/bash
# bugbounty-recon.sh
# Advanced Nmap Host Discovery for Bug Bounty Recon
if [ $# -ne 1 ]; then
    echo "Usage: $0 <target-subnet or IP list>"
    echo "Example: $0 10.10.0.0/24"
    exit 1
fi
TARGET=$1
OUTPUT_DIR="recon_results"
mkdir -p $OUTPUT_DIR
echo "[*] Running advanced host discovery on $TARGET..."
nmap -PE -PS80,443 -PA3389 -PU53 --max-retries 1 --host-timeout 5s -sn -oG $OUTPUT_DIR/hosts.gnmap $TARGET
echo "[*] Extracting alive hosts..."
grep "Up" $OUTPUT_DIR/hosts.gnmap | awk '{print $2}' > $OUTPUT_DIR/alive_hosts.txt
echo "[+] Alive hosts saved to $OUTPUT_DIR/alive_hosts.txt"
# Optional: Feed into httpx/httprobe for bug bounty recon
if command -v httpx &> /dev/null; then
    echo "[*] Probing alive hosts for HTTP services..."
    cat $OUTPUT_DIR/alive_hosts.txt | httpx -title -status-code -o $OUTPUT_DIR/http_hosts.txt
    echo "[+] HTTP results saved to $OUTPUT_DIR/http_hosts.txt"
fi
```
🔹 **Workflow**:

- Runs ICMP + SYN + ACK + UDP discovery in one sweep.
- Extracts alive hosts to `alive_hosts.txt`.
- If `httpx` is installed, it auto-probes alive hosts for web services.

# 🐍 Python Script — Advanced Recon with Nmap

```
#!/usr/bin/env python3
# bugbounty_recon.py
# Python script to automate Nmap host discovery for bug bounty recon
import subprocess
import sys
def run_nmap(target):
    print(f"[*] Running Nmap host discovery on {target}...")
    cmd = [
        "nmap", "-PE", "-PS80,443", "-PA3389", "-PU53",
        "--max-retries", "1", "--host-timeout", "5s",
        "-sn", "-oG", "hosts.gnmap", target
    ]
    subprocess.run(cmd)
def extract_alive_hosts():
    print("[*] Extracting alive hosts...")
    alive_hosts = []
    with open("hosts.gnmap", "r") as f:
        for line in f:
            if "Up" in line:
                ip = line.split()[1]
                alive_hosts.append(ip)
    with open("alive_hosts.txt", "w") as f:
        f.write("\n".join(alive_hosts))
    print(f"[+] {len(alive_hosts)} alive hosts saved to alive_hosts.txt")
    return alive_hosts
def probe_http(alive_hosts):
    print("[*] Probing alive hosts for HTTP services with httpx (if available)...")
    try:
        with open("alive_hosts.txt", "w") as f:
            f.write("\n".join(alive_hosts))
        subprocess.run(["httpx", "-title", "-status-code", "-o", "http_hosts.txt"])
        print("[+] HTTP results saved to http_hosts.txt")
    except FileNotFoundError:
        print("[!] httpx not installed. Skipping HTTP probing.")
if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python3 bugbounty_recon.py <target-subnet>")
        sys.exit(1)
    target = sys.argv[1]
    run_nmap(target)
    alive_hosts = extract_alive_hosts()
    if alive_hosts:
        probe_http(alive_hosts)
    else:
        print("[-] No alive hosts found.")
```
🔹 **Workflow**:

- Performs advanced discovery scan.
- Parses results into `alive_hosts.txt`.
- If hosts are found, it optionally pipes them into **httpx**.
- Easy to extend (e.g., add masscan, service scans, screenshots).

# What’s Next

Now that you know how to find live hosts, in **Part 2** we’ll dive into:

- Scanning for open ports (`-sS`, `-sU`, `-p-`)
- Detecting services (`-sV`)
- Exporting results for vulnerability tools

Stay tuned 👀

👉 If you found this guide useful, drop a **clap** and share your **favorite Nmap recon trick** in the comments.
