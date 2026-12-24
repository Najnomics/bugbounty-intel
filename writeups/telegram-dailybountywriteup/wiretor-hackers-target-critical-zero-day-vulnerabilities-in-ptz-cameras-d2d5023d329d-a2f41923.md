# Hackers Target Critical Zero-Day Vulnerabilities in PTZ Cameras

- **Source URL:** https://medium.com/@wiretor/hackers-target-critical-zero-day-vulnerabilities-in-ptz-cameras-d2d5023d329d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241104121937/https://medium.com/@wiretor/hackers-target-critical-zero-day-vulnerabilities-in-ptz-cameras-d2d5023d329d
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7734 (id 7734)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 📸 Hackers Target Critical Zero-Day Vulnerabilities in PTZ Cameras 📸

# [WIRE TOR — The Ethical Hacking Services](https://www.linkedin.com/company/wiretor/)

In a concerning trend, hackers are actively exploiting two zero-day vulnerabilities in PTZOptics pan-tilt-zoom (PTZ) live streaming cameras, commonly used across industrial, healthcare, business conferences, government, and courtroom settings. 💼🏥🏛️

# 🚨 What Are the Vulnerabilities?

Vulnerabilities CVE-2024–8956 and CVE-2024–8957 allow unauthorized access and command injection via the camera’s CGI-based API.

- CVE-2024–8956: Weak authentication in the camera’s lighthttpd web server exposes sensitive information, including usernames and MD5 password hashes. 🔑
- CVE-2024–8957: Insufficient input sanitization allows attackers to execute remote commands, risking complete camera takeover and disruption of video feeds. 📡

# 💥 Potential Impact

Exploitation of these flaws can lead to:

- Complete control over the camera 🎥
- Bot infections 💻
- Pivoting attacks on other devices in the network 🌐
- Disruption of critical video feeds 📉

# 🔧 Fixing the Vulnerabilities

GreyNoise has collaborated with VulnCheck for responsible disclosure. While PTZOptics released a security update, some older models have not received the necessary firmware updates, leaving them vulnerable. 🛠️

# ⚠️ Stay Vigilant!

Users are urged to check with their device vendors for the latest firmware updates to mitigate risks associated with these vulnerabilities. Protect your networks and devices to prevent potential cyber-attacks. 🛡️

[Stay informed about the latest cybersecurity threats and ensure your devices are secure!](https://www.linkedin.com/company/wiretor) [At](https://www.linkedin.com/company/wiretor) [Wire Tor](https://www.linkedin.com/company/wiretor), we specialize in cybersecurity solutions that keep your systems safe from vulnerabilities. 💪🔒
