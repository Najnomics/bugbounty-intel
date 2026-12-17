# Agent Sudo Walkthrough

- **Source URL:** https://medium.com/@anubhavbali2004/agent-sudo-walkthrough-0a2954d2bb7e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240529195306/https://medium.com/@anubhavbali2004/agent-sudo-walkthrough-0a2954d2bb7e
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6263 (id 6263)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Agent Sudo Walkthrough

here is a nice machine to practice enumeration, hash cracking, steganography, and Privilege Escalation

link:- [https://tryhackme.com/r/room/agentsudoctf](https://tryhackme.com/r/room/agentsudoctf)

Let’s fire up the machine and start hacking

# **Task 1** Author note

this task does not require you to give any answer

# Task 2 enumirate

Nmap scan the open ports

`nmap -sC -sV <Ip>`
Result

now we know the number of **open ports** we can answer first question

As port 80 is open lets open the web site

result tells us to use codename as user-agent

now open burp suite to modify requests

intercept the request

we’ll have to brute force User-Agent so sent the request to intruder tab

in Intruder tab set the flags at user agent and in payload section make a simple list of A-Z and start attack

**result**

as we can see **R and C** have different content lengths

as user agent R we get a warning page like this

now let’s set the user-agent to C

in this result we get a lot of information

we know that there is a user named chris and it has a weak password

now we also know answers to question 2 and 3

# Hash cracking and Brute-force

lets try brute forcing the password

for this we can use hydra

`hydra -l chris -P /usr/share/wordlists/rockyou.txt <ip> ftp` Brute force was a success

**crystal** is the password

now let’s try logging in ftp

log in was successful

now let’s check the content content

**ftp> ls**

we get 3 files let’s download these files on our machine

**ftp>mget \***

now lets cat To\_agentJ.txt

The password for the chris is stored in the fake picture.

I tried binwalk , and we got a zip file inside the “cutie.png” file and extracted it from “cutie.png,” but it was encrypted.

`binwalk cutie.png -e`
lets crack it

use zip2john to get the password and crack it with john

`zip2john 8702.zip > output``john Output`
the password is **alien**

lets extract the zip

`7z e 8702.zip`
now lets cat **To\_agentR.txt**

`cat To_agentR.txt`
‘QXJlYTUx’ look like an encrypted text lets decode it

`echo -n 'QXJlYTUx' | base64 -d`
the only file left is cute-alien.jpg

lets use staghide to if we could find something

`steghide info cute-alien.jpg`
indeed we found something

lets extract it use the Area51 as passphrase

`steghide — extract -sf cute-alien.jpg`
steg password is Area51

now lets view message.txt

hackerrules! is the password for the user james

# capture the user flag

lets try logging in with ssh

`ssh james@<ip>`
we got the user flag and an image file

lets cat the user\_flag.txt

now we can download the photo using scp

`scp james@<ip>:Alien_autospy.jpg /home/`
now lets perform a reverse image search

the image is called **Roswell alien autopsy**

# privileges escalation

now lets escalate our privileges

lets find the version of **sudo**

`sudo -V`
upon research we found a vulnerability to escalate privileges

we found versions lower than 1.8.28 are vulnerable to **CVE-2019–14287**

and the payload is

`sudo -u#-1 /bin/bash`
so lets try that

we got the root

now lets get the root flag

and the bonus question

thank you for reading this blog. This is my first blog and i am planing to write more such blogs.
