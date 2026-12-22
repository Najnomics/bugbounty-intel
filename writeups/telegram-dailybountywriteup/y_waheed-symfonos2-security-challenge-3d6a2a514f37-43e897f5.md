# Symfonos2 Security Challenge

- **Source URL:** https://medium.com/@Y_Waheed/symfonos2-security-challenge-3d6a2a514f37?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250220030704/https://medium.com/@Y_Waheed/symfonos2-security-challenge-3d6a2a514f37
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8811 (id 8811)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ**

In our previous writeup “ [https://medium.com/@Y\_Waheed/](/@Y_Waheed/بِسْمِ-اللَّهِ-الرَّحْمَنِ-الرَّحِيمِ-0080b6f96e47) ” , we solved Symfonos 1 step-by-step. Now, we’ll take our skills to the next level and analyze Symfonos 2 in detail

In this write-up, I’ll be exploring the Symfonos:2 virtual machine from Vulnhub. This machine is designed to simulate an OSCP-style environment, offering a challenging yet rewarding opportunity to learn how vulnerabilities can be identified and exploited by an attacker.

# Reconnaissance

First thing first, we run a quick initial nmap scan to see which ports are open and which services are running on those ports.

`nmap -sC -sV -p- 192.168.86.130`
- **-sC**: run default nmap scripts
- **-sV**: detect service version
- -p- : Scans all ports (1–65535)

Before we move on to enumeration, let’s make some mental notes about the nmap scan results.

Port 21 (FTP — ProFTPD 1.3.5):

Check for known vulnerabilities. Attempt anonymous login.

Port 22 (SSH — OpenSSH 7.4p1):

Investigate version-specific exploits. Attempt user enumeration and brute-forcing.

Port 80 (HTTP — WebFS 1.21):

Enumerate directories, check for web app vulnerabilities. The older software could offer an easier path to exploit.

Ports 139 & 445 (SMB — Samba 4.5.16):

Enumerate shares and misconfigurations. Try guest access. Test known Samba exploits for this version. Note: Message signing is disabled, allowing potential MiTM attacks.

# Enumeration

My initial focus was on SMB services (ports 139/445). Using `smbclient`

then i tied this

`smbclient //192.168.86.130/anonymous`
the result is

after that i go to make 

cat log.txt and i found that

`cat /etc/shadow > /var/backups/shadow.bak:`
\### This command takes the contents of the /etc/shadow file (which contains the hashed passwords for all users on the system) and copies it to /var/backups/shadow.bak. Essentially, they created a backup of the password hashes.

\### Along with that there was shared path

With knowledge of the shadow.bak file’s location and the existence of an accessible anonymous share, I employed FTP commands to copy the sensitive file into the publicly accessible directory

`site cpfr /var/backups/shadow.bak`
is where you intend to copy the file FROM.

`site cpto /home/aeolus/share/shadow.bak`
is where you intend to copy the file TO.

now we can go again to the anonymous and access the stored hashes in shadow.bak file

and then write that commad to get the file on your device

`get shadow.bak`                     The shadow file revealed three user accounts of interest: root, aeolus, and cronus, each secured with a password

I used ***john*** to crack the hash with the *rockyou.txt*

I got *aeolus*:*sergioteamo*

and I tried to log in using ssh and booooom I got successful logged in

i was low previlage user after i log in so, i started diving in more to get root access, the first thing i tried is sudo privilege and after the suid.

With no progress made, I decided to investigate the listening ports. The presence of a service running on local port 8080 triggered a strong feeling that something was amiss

To determine the service associated with port 8080, I used systemctl and discovered that an internal Apache2 web server was running

I again tried to dig more by exploring the **/etc/apach2/sites-available** path & I found that all the files are located in the **/opt/librenms/html**.

To remotely access the file hosted on a local machine, I utilized SSH port forwarding on the attacker’s machine (Kali Linux) to tunnel traffic through an open SSH connection, bypassing network restrictions.

I accessed the web application through the browser and found that LibreNMS was hosted. Using the previously discovered credentials, I attempted to log in and successfully gained access.

I researched exploits for LibreNMS and found **CVE-2018–20434**, a Remote Code Execution vulnerability in the `addhost` function. Below, I provide the payload, the injection point, and the method to trigger the exploit.

Let’s attempt to add a new device and inject the payload by specifying the attacker’s IP and listening port.

It’s time to inspect the added device and capture data.

To get the reverse , I listened using ***pwncat-cs*** on port 9999.

Let’s try triggering the payload injection by clicking the Run button in SNMP. After clicking it, the injection succeeds, and we obtain a reverse shell.

**Technical Lessons Learned:**

- Thorough enumeration is critical; don’t overlook seemingly minor services.
- SMB misconfigurations (anonymous access, sensitive files) are valuable targets.
- Master SSH port forwarding for accessing internal services.
- Regularly patch known vulnerabilities in software.
- Defense in depth is essential for mitigating the impact of successful attacks.
