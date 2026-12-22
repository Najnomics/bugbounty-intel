# Investigating Nmap Scans with Wireshark

- **Source URL:** https://medium.com/@thecyberghost/investigating-nmap-scans-with-wireshark-bfe77af6441a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250314142804/https://medium.com/@thecyberghost/investigating-nmap-scans-with-wireshark-bfe77af6441a
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9042 (id 9042)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Investigating Nmap Scans with Wireshark

Imagine you’re a network administrator, sipping your coffee, when suddenly you notice an unusual spike in network activity. Could it be an innocent user browsing the web? Or is someone trying to probe your system for vulnerabilities? Enter Nmap, the hacker’s (and security researcher’s) favorite reconnaissance tool, and Wireshark, the forensic magnifying glass to dissect every packet in motion.

Let’s dive into how Nmap scans work, how they can be detected, and what they reveal in the network battlefield. Buckle up!

# 🔍 Nmap and Wireshark: A Dynamic Duo

Before we dissect the scans, let’s get the basics out of the way:

- Nmap (Network Mapper) is a powerful tool used for network discovery and security auditing.
- Wireshark is a network protocol analyzer that lets you see what’s happening on your network at a microscopic level.

When Nmap scans a target, it sends different types of packets to determine open ports, running services, and firewall defenses. Wireshark captures these packets, helping security professionals and forensic analysts detect scanning activities.

# 🚀 Let’s Catch Nmap in Action!

# 1️⃣ ARP Scan — The Network’s Handshake

💡 Ever wondered how Nmap discovers live hosts on a LAN?

Nmap’s ARP scan (-sn) broadcasts requests asking, “Hey, who’s there?”

- It sends an ARP request for a MAC address.
- If a system responds with an ARP reply, Nmap confirms, “Ah-ha! Found you!”

🕵️ Detecting ARP Scans in Wireshark:

- Apply the filter: arp
- Look for a flood of ARP requests without any prior communication.

🔍 Suspicious Behavior Alert! If multiple ARP requests are targeting different IPs within seconds, someone might be scanning your network.

# 2️⃣ ICMP Scan — The Digital Ping Pong

💡 Think of this like knocking on a door to see if someone’s home.

Nmap’s ICMP scan (-sn — disable-arp-ping) sends an ICMP Echo Request (Ping!) to a target.

- If the target responds with an Echo Reply, it’s confirmed alive.
- If there’s radio silence, the host may be down — or just ignoring pings.

🕵️ Detecting ICMP Scans in Wireshark:

- Use filter: icmp
- Look for multiple ping requests to different hosts from a single source.

🔍 Red Flag Moment! ICMP scans are common, but a rapid burst of ping requests could indicate a network reconnaissance attempt.

# 3️⃣ TCP Connect Scan — The Classic Knock

💡 This is like calling someone and waiting for them to pick up.

Using TCP Connect Scan (-sT), Nmap tries to establish a full TCP connection:

1. Sends a SYN packet (knock, knock).
2. If the port is open, the target replies with a SYN-ACK (Who’s there?).
3. Nmap completes the handshake with an ACK (It’s me, Nmap!).
4. If the port is closed, the target sends an RST (Reset) packet (No one’s home!).

🕵️ Detecting TCP Connect Scans in Wireshark:

- Filter: tcp.flags.syn == 1 and tcp.flags.ack == 0
- Look for sequential SYN requests sent to different ports.

🔍 Suspicious Alert! An attacker scanning hundreds of ports quickly is likely mapping your network. Time to check your firewall logs!

# 4️⃣ Stealth Scan — The Sneaky Intruder

💡 What if someone knocks but runs away before you answer? That’s a stealth scan!

Nmap’s Stealth Scan (-sS) works like this:

1. Sends a SYN packet (Knock, knock).
2. If the target replies with SYN-ACK, instead of completing the handshake, Nmap sends an RST packet (Never mind!).

🕵️ Detecting Stealth Scans in Wireshark:

- Filter: tcp.flags.syn == 1 and tcp.flags.ack == 0
- Look for SYN followed by RST, without an ACK.

🔍 Why is this dangerous? Since the handshake isn’t completed, stealth scans often evade logging. A sudden flood of SYN+RST packets? Someone’s being sneaky!

# 5️⃣ FIN, NULL, and XMAS Scans — The Ninja Techniques

💡 Some scans don’t even knock — they just try to slip inside unnoticed.

# 🔹 FIN Scan (-sF)

- Sends a FIN packet to a port.
- If it’s open, there’s no response (silent treatment).
- If it’s closed, it replies with RST.

# 🔹 NULL Scan (-sN)

- Sends a TCP packet with no flags set.
- Similar response pattern to a FIN scan.

# 🔹 XMAS Scan (-sX)

- Sends a TCP packet with FIN, PSH, and URG flags set (lit up like a Christmas tree 🎄).
- Same silent treatment for open ports, RST for closed ones.

🕵️ Detecting These in Wireshark:

- Filter: tcp.flags == 0x01 or tcp.flags == 0x00 or tcp.flags == 0x29
- Look for packets with unusual flag combinations.

🔍 Are You Being Probed? These scans often target Linux-based systems. If you see a wave of odd TCP packets, someone is sniffing around.

# 6️⃣ UDP Scan — The Silent Listener

💡 Not all doors have bells — UDP services don’t always reply!

Nmap’s UDP Scan (-sU) sends empty UDP packets to a port.

- If no response, the port may be open.
- If there’s an ICMP “Port Unreachable” reply, the port is closed.

🕵️ Detecting UDP Scans in Wireshark:

- Filter: udp or icmp.type == 3 and icmp.code == 3
- Look for multiple UDP packets targeting different ports.

🔍 What’s the Risk? Since UDP scans don’t always generate replies, they can be stealthier than TCP scans.

# 🛡️ Defending Against Nmap Scans

Okay, now that we know how attackers scan networks, how do we stop them?

1️⃣ Use a Firewall — Block unnecessary ports and limit ICMP responses.

2️⃣ Enable IDS/IPS — Intrusion Detection/Prevention Systems like Snort can detect scans.

3️⃣ Monitor Network Traffic — Regularly analyze logs for unusual spikes.

4️⃣ Rate-limit Pings and SYN requests — Slows down brute-force scanning.

5️⃣ Implement TCP Wrappers — Restrict access to trusted sources only.

# 🔥 Final Thoughts

Whether you’re a security researcher, pentester, or defender, understanding Nmap scanning and its detection through Wireshark is crucial. While Nmap is a fantastic tool for ethical hacking and network assessments, it’s also a favorite among attackers.

By keeping an eye on your network with Wireshark, you can spot malicious scanning activity before it escalates into an attack.

💬 What’s the most interesting scan you’ve detected? Drop a comment below! 🚀
