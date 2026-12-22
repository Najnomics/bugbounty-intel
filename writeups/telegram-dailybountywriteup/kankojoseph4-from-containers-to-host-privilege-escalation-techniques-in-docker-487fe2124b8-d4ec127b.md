# From Containers to Host

- **Source URL:** https://medium.com/@kankojoseph4/from-containers-to-host-privilege-escalation-techniques-in-docker-487fe2124b8e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250120150832/https://medium.com/@kankojoseph4/from-containers-to-host-privilege-escalation-techniques-in-docker-487fe2124b8e
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8468 (id 8468)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From Containers to Host: Privilege Escalation Techniques in Docker

Imagine yourself as a pentester on a mission on a classic-looking website, secure on the surface but with a **vulnerability** that you managed to exploit. You’ve successfully logged in via a web **shell — limited access**, yes, but enough for the doors to this system to begin to crack open.

At this point, one question obsesses you: how to achieve full control? Peering deeper, you understand that your current access is locked in a **Docker container**. Your target is within reach, but to carry out your mission, you need root privileges on the main server, **the host**. So the challenge is clear: escape the confines of the container and escalate your privileges to reach the host system.so lets go!!!!!!!

PART 1 : AUTOMATED TOOLS


a. **Deepce**

This tool not only offers Nmap scanning on container and host, dumping \`**/etc/shadow**\` file, and creating root users, but also has many other options to enforce privilege escalation by Docker pentest.

**b. Docker-escape-tool**

This tool provides a set of powerful options for Docker privilege escalation, including: detection of mounted Docker sockets (UNIX and network on ports **2375/2376**), access to mountable devices, exploitation of **CVE- 2019–5736**, **CVE-2019–14271**, and **CVE-2020–15257**, as well as capability-based circumvention techniques (such as **CAP\_SYS\_ADMIN** and **CAP\_SYS\_MODULE**). It also allows quick port scanning on network interfaces shared with the host and enumeration of containers in the same Docker network to pivot.

**c. Linpeas**

**LinPEAS** is a powerful security auditing tool that can also enumerate **Docker containers**. In addition to its core functionality of finding vulnerabilities and security holes on Linux systems, **LinPEAS** helps identify running containers and analyze their configuration. This makes it particularly useful for pentesters looking to understand the attack surface in a containerized environment.

**d. CDK**

This tool is extremely useful for enumerating the container you are in and can even attempt an automatic escape, making it easier to explore and privilege escalate in Docker environments.

**e. amicontained**

This container introspection tool helps identify the container runtime in use as well as available features, providing deep insight into the execution environment to guide escalation techniques.

**f.grype**

This vulnerability scanner for container images and file systems installs easily as a binary. It works with Syft, a powerful Software Bill of Materials (**SBOM**) tool for in-depth analysis of **container** and **file components**.

**PART 2 : DOCKER EVASION ARTICLES**

**a.Hack-Tricks**

a very good article which shows here all the best known techniques to allow docker escape within our container

**b. WizardCybers**

another golden nugget in which she shows us how to exploit a capability to **inject** code into a process and have a **shell** on the host machine

[https://wizardcyber.com/escaping-docker-container-an-attackers-perspective/](https://wizardcyber.com/escaping-docker-container-an-attackers-perspective/)

**c. Cybereason**

this blog shows us how to exploit each of the capacities that can give to a container during its initialization

**d. Payload All The Things**

**e. panoptica**

There you go, you now have an overview of the techniques to move from the Docker container to the host manually. Whether you’re seeking knowledge or want to strengthen your pentesting skills, exploring these methods will give you a valuable edge. Remember, the world of containers is big and ever-changing, so stay curious and keep experimenting. After all, every container has its secrets to discover!

Bye Bye👽👽👽.

References :
