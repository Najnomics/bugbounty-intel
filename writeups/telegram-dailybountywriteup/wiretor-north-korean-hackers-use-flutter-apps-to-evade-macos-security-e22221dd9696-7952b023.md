# North Korean Hackers Use Flutter Apps to Evade macOS Security

- **Source URL:** https://medium.com/@wiretor/north-korean-hackers-use-flutter-apps-to-evade-macos-security-e22221dd9696?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241112211347/https://medium.com/@wiretor/north-korean-hackers-use-flutter-apps-to-evade-macos-security-e22221dd9696
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7843 (id 7843)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🚨 North Korean Hackers Use Flutter Apps to Evade macOS Security 🚨

# [WIRE TOR — The Ethical Hacking Services](https://www.linkedin.com/company/wiretor/)

# 🔍 What Happened?

North Korean threat actors are targeting Apple macOS systems with trojanized apps, using Flutter, Google’s popular cross-platform development framework. These apps, disguised as Notepad tools and Minesweeper games, are designed to bypass macOS security checks by obtaining a legitimate Apple developer ID, allowing them to pass through Apple’s notarization process. 🍏

# 🧩 The Strategy

In a creative twist, the hackers used cryptocurrency-themed app names, aligning with North Korea’s financial theft motivations. The apps temporarily passed Apple’s security scans, making them appear as verified, trusted software.

Key highlights of this sophisticated campaign:

- Malware disguised as common apps (Notepad, Minesweeper) 📝🎮
- Built with Flutter for cross-platform compatibility
- Uses AppleScript for remote script execution 📜
- Makes network requests to North Korean servers 🌐

The malware embedded within dynamic libraries (dylib) is loaded by the Flutter engine at runtime, making it harder to detect by macOS security systems.

# ⚙️ Flutter-Powered Malicious Apps

Researchers at Jamf Threat Labs identified these apps in VirusTotal, where they exhibited “stage one” capabilities by connecting to DPRK-controlled servers. Although the apps were not aggressively targeting specific users, this activity seems to be an experiment in bypassing macOS defenses.

Popular Flutter apps involved include:

1. Crypto-themed trojanized apps
2. “New Updates in Crypto Exchange (2024–08–28).app”
3. Minesweeper game for macOS

Despite appearing benign, these apps harbored obfuscated code and featured AppleScript execution capabilities for receiving and executing commands from a command and control (C2) server.

# 💡 The Implications

This development is significant as it:

- Demonstrates macOS vulnerabilities in notarization processes.
- Shows state-sponsored threat actors using innovative methods to bypass security measures.
- Indicates a rising trend of malicious cross-platform apps exploiting single codebase frameworks like Flutter.

For businesses and individuals alike, this highlights the importance of staying updated on cybersecurity threats and ensuring your systems are protected against such advanced threats.

# 🎉 Wire Tor’s Black Friday & Cyber Monday Special: 50% Off on Penetration Testing Services! 🎉

With cyber threats evolving rapidly, like North Korean hackers targeting macOS, it’s time to [strengthen your security](https://www.linkedin.com/company/wiretor)! At [Wire Tor](https://www.linkedin.com/company/wiretor), we’re offering a [50% discount on penetration testing services](https://www.linkedin.com/company/wiretor) until [December 2, 2024](https://www.linkedin.com/company/wiretor). Don’t miss this opportunity to protect your business from advanced threats!

# 🔍 Wire Tor’s Comprehensive Services:

- [Network and Web Penetration Testing](https://www.linkedin.com/company/wiretor)
- [Mobile and Cloud Security Assessments](https://www.linkedin.com/company/wiretor)
- [IoT and Social Engineering Simulations](https://www.linkedin.com/company/wiretor)
- [Specialized Malware Analysis](https://www.linkedin.com/company/wiretor)

💼 Ready to secure your systems? [Reach out to Wire Tor](https://www.linkedin.com/company/wiretor) for a full-scale [security assessment](https://www.linkedin.com/company/wiretor) to prevent breaches like this from affecting your organization!

# 🌐 Take Action: Protect Against Emerging Threats

This latest macOS attack reminds us that [no system is invulnerable.](https://www.linkedin.com/company/wiretor) Whether you’re an individual or a business, ensuring strong cyber defenses and regularly updating your security protocols is critical.

🔐 Secure your data and systems now with Wire Tor’s expert services and safeguard against future threats.
