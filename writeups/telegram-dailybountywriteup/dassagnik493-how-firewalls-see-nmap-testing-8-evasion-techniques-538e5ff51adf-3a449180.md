# How Firewalls See Nmap

- **Source URL:** https://medium.com/@dassagnik493/how-firewalls-see-nmap-testing-8-evasion-techniques-538e5ff51adf
- **Fetched from:** https://medium.com/feed/@dassagnik493
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15044 (id 15044)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Most Nmap guides treat -sS as the gold standard for stealth. In practice, running a default SYN scan against a monitored network is the fastest way to trigger an IDS alert and get your IP dropped. Real evasion isn't about one magic flag—it's about understanding how stateless packet filters, stateful firewalls, and intrusion detection systems inspect traffic, and testing where their rulesets break down.

You run nmap -sS target and every port comes back filtered. Does that mean the ports are closed, or is a firewall silently dropping your probes? Worse—did your scan just light up the blue team's dashboard?

### Some of Firewall Evasion Techniques

1. Decoy Scan (-D)
2. Fragment packets (-f)
3. Specifying MTU (--mtu)
4. MAC Address Spoofing (--spoof-mac)
5. Source Port Manipulation (-g / --source-port)
6. Nmap Delay Scan (--scan-delay)
7. Send Bad Checksums (--badsum)
8. Idle Zombie Scan (-sI)

**1. Decoy Scan**

Nmap employs decoy IP addresses to obscure the origin of a scan, complicating the identification of the actual scanner. Users can specify multiple decoy IP addresses using the -D option within the Nmap command.

nmap -D decoy1, decoy2, decoy3 …. \[Target IP\]

**This option generates a random number of decoys.**

nmap -D RND:5 \[Target IP\]

**2. Fragment packets**

IP packet fragmentation presents challenges for certain packet filters and firewalls. While firewalls could potentially reassemble fragmented packets themselves, doing so would require additional resources. Furthermore, fragments might traverse separate paths, rendering reassembly impractical. Consequently, some filters discard all fragments, while others pass all except the initial one.

**Scanning FTP Port (21) with Fragment packets option**

nmap -f -p21 \[Target IP\]

**3. Specifying MTU**

Nmap provides the capability to define a specific MTU (Maximum Transmission Unit) for packets, akin to the packet fragmentation procedure. When conducting a scan, Nmap generates packets with a size determined by the specified value, which must be a multiple of 8. For instance, if we set the value to 16, Nmap will create packets accordingly.

nmap -mtu 16 \[Target IP\]

**4. MAC Address Spoofing**

Spoofing your host’s MAC address offers another method to bypass firewall restrictions during a port scan.

MAC Spoofing using Apple Vendor

nmap -sT -PO -spoof-mac Apple -Pn IP

**5. Source Port Manipulation**

A common error system admins make is trusting traffic only based on the source port number. DNS may be damaged in particular because UDP DNS responses from external servers can no longer reach the network. Another common example is FTP. The remote server tries to establish a connection with the client to send the requested file during active FTP transfers.

To exploit these flaws, Nmap provides the **-g and -source-port** options. Provide a port number, and Nmap will send packets from that port if it is available. For specific OS detection tests to operate effectively, Nmap must use distinct port numbers. Most TCP scans, including SYN scan, and UDP scans, fully support the option.

**Nmap will scan port 21 on the target IP address but will use source port 12345 for the scan.**

nmap -g 12345 -p 21 IP

**6. Nmap Delay Scan**

This is the best parameter that can be used to control the delay between each and every request

Delay Scan for 5 millisecond

nmap -scan\_delay 5ms IP

**7. Send Bad Checksums**

Checksums are fundamental in the TCP/IP protocol for ensuring data integrity during transmission. However, deliberately sending packets with incorrect checksums can be advantageous in certain scenarios, such as uncovering information from inadequately configured systems or bypassing firewall restrictions.

**Send Bad Checksums**

nmap --badsum ip\_target

**8. Idle Zombie Scan**

The Idle Zombie Scan technique is a sophisticated method employed in network security assessments to conduct port scans on target hosts using idle hosts within the network. Its primary advantage lies in its remarkable stealthies, as it obscures the origin of the scan by attributing the IP address of the idle “Zombie” host in firewall log files, thereby concealing the identity of the actual scanner.

To execute this scan successfully, it’s necessary to locate a host on the network that is idle and utilizes IPID sequences, either Incremental or Broken Little-Endian Incremental.

This command employs the Idle Zombie Scan technique, utilizing the idle host (the zombie) to conduct a stealthy port scan on the target host.

nmap -sI 192.168.1.0 192.168.1.1
