# RUSTSCAN

- **Source URL:** https://medium.com/@vulnhunter10/rustscan-5c2a3c1ac79b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822155212/https://medium.com/@vulnhunter10/rustscan-5c2a3c1ac79b
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10565 (id 10565)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **RUSTSCAN**

**1. Introduction**

- RustScan is the **modern-day port scanner**, designed for speed and efficiency over traditional tools like Nmap.
- It can **scan targets in less than a second**, making network reconnaissance faster than ever.
- It combines **speed, simplicity, and automation**, making it ideal for penetration testers and cybersecurity professionals.

**2.Key Features**

- **High-Speed Scanning:** RustScan leverages Rust’s performance for ultra-fast port discovery.
- **Integration with Nmap:** Automatically pipes open ports to Nmap for detailed analysis.
- **Customizable:** Supports custom scripts, flags, and automation pipelines.
- **Cross-Platform:** Works on Linux, Windows, and macOS.

**3.Why Use RustScan?**

- Scan **thousands of ports in seconds**.
- Reduce **recon time** during penetration tests.
- Seamlessly **combined with Nmap** for detailed vulnerability assessments.

**4.Learn RustScan** This session will teach you everything you need to know about

**RustScan**, from basic scanning to advanced automation with scripts.

# How to Install RustScan

**1. On Linux (Debian/Ubuntu)**

sudo apt install rustscan

**2. On macOS**

brew install rustscan

**3. From Source**

git clone [https://github.com/RustScan/RustScan](https://github.com/RustScan/RustScan)

cd RustScan

cargo build — release

**GitHub Repository**

 [https://github.com/RustScan/RustScan](https://github.com/RustScan/RustScan)

**5.Speed**

- RustScan is **ultra-fast** because it uses:
- **Low-level kernel networking**
- **Rust programming language**
- **Asynchronous scanning** (faster than multi-threading)
- Bottlenecks are often **your system, network, or target**, not RustScan.
- Speed can be **adjusted** if needed.

**6.Scripting (RustScan Scripting Engine — RSE)**

- **Languages Supported:** Python, Shell, Perl, any binary in $PATH
- **Script Config File:** $HOME/.rustscan\_scripts.toml
- **Script Arguments:**
- None — run no scripts
- Custom — run all scripts in scripts folder
- Default — run default scripts (like Nmap)

**7.Adaptive Features**

- **Adaptive Outbound SYN timing** — optimizes scanning speed.
- **Custom Top Ports** — learns commonly open ports for your environment.
- **OS Adaptation** — adjusts for Mac, Kali, Linux file limits.
- All adaptive info is stored in a **config file**, making onboarding faster.

**8.Practical RustScan Commands**

1. **Basic Scan**

**rustscan -a 10.201.100.155**

- Scans the target IP for open ports quickly.

**2.Scan + Nmap Integration**

**rustscan -a 10.201.100.155 — -A -sV**

- — passes arguments to Nmap for **detailed analysis**.
- -A : aggressive scan
- -sV : service version detection

**3.Scan a Range of IPs**

**rustscan -a 10.201.100.0/24**

- Quickly scans an entire subnet for open ports.

**4.Specify Port Range**

**rustscan -a 10.201.100.155 -p 1–5000**

- Limits scanning to ports **1 through 5000**.

**5.Scan Multiple Hosts from a File**

**rustscan -l targets.txt — -A**

- -l : reads targets from a file
- Useful for **automated scans** in penetration testing.

**6.Enable Scripting**

**rustscan -a 10.201.100.155 -b python\_script.py**

- Executes a Python script for automation after scanning.

**7.Scan Multiple IPs (Comma-Separated)**

**rustscan -a 10.201.100.155,10.201.100.156**

- Quickly scans **multiple IP addresses** in one command.

**8.Scan Hosts by Hostname**

**rustscan -a www.example.com,127.0.0.1**

- Scan **hostnames or domain names** along with IPs.

**9.CIDR/Subnet Scanning**

**rustscan -a 192.168.0.0/30**

- Scans all IPs in a **CIDR range**.

**10.Hosts File Input**

**rustscan -a ‘hosts.txt’**

- Reads a **file containing multiple hosts/IPs**.
- Format of hosts.txt:

192.168.0.1

192.168.0.2

google.com

**11.Individual Port Scanning**

**rustscan -a 127.0.0.1 -p 53**

- Scans **only specific ports**.

**12.Multiple Selected Ports**

**rustscan -a 127.0.0.1 -p 53,80,443,65535**

- Scan **specific ports** of interest simultaneously.

**13.Port Ranges**

**rustscan -a 127.0.0.1 — range 1–1000**

- Scan a **range of ports** efficiently.

**14.Random Port Order**

**rustscan -a 127.0.0.1 — range 1–1000 — scan-order “Random”**

- Helps **avoid triggering firewall rules**.

**15.Adjust Nmap Arguments**

**rustscan -a 127.0.0.1 — -A -sC**

- Pass custom Nmap arguments for **detailed scans**.

**16.Throttle Scan Speed**

**rustscan -a 127.0.0.1 — ulimit 500**

- Limit **simultaneous connections** for slower or resource-safe scans.

**17.Scan Top Ports Only**

**rustscan -a 127.0.0.1 — top-ports 100**

- Scan the **most commonly open ports**.

**18.Verbose Mode**

**rustscan -a 127.0.0.1 -v**

- **Displays scanning progress and info** in real-time.

# 9.Nmap vs RustScan — Quick Comparison

- **Nmap**: Detailed scanning, OS/service detection, vulnerability scripts. Slower on large networks.

✅ Best for deep reconnaissance.

- **RustScan**: Ultra-fast port discovery, pipes results to Nmap, supports scripting.

✅ Best for speed and initial recon.

**💡 Best Approach:** Use **RustScan** for fast port discovery, then **Nmap** for detailed analysis.

-vulnhunter
