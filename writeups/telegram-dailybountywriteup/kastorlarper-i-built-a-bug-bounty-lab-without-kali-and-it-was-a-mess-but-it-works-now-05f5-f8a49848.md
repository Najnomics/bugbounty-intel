# I Built a Bug Bounty Lab Without Kali and It Was a Mess (But It Works Now!)

- **Source URL:** https://medium.com/@kastorlarper/i-built-a-bug-bounty-lab-without-kali-and-it-was-a-mess-but-it-works-now-05f5828c1c41
- **Fetched from:** https://medium.com/feed/@kastorlarper
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15048 (id 15048)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*This was my first ever security lab and I was completely lost af!!!.*

Okay so I’ve been going through the TCM Practical Bug Bounty course and at some point you need a lab to actually practice on right?. The course tells you to install Kali Linux in a VM and do all the stuff from there.

I didn’t want to do that.

I’m already on Arch Linux(i use arch btw {huss ,huss,huss}. I have Docker. Why would I install a whole VM and a whole distro just to run a few PHP apps? So I decided to set it up directly with Docker on my machine and use my other high-end laptop as the attacking machine.

Here’s everything that went wrong and how I fixed it.

### What the Lab Actually Is

The TCM course comes with a Docker-based vulnerable web app called bugbounty-v1.1. It has:

- A **main lab** running PHP 7.4 + Apache + MySQL with labs for SQLi, XSS, LFI, CSRF, SSRF, file uploads, IDOR and more
- A **SSTI lab** running Twig template engine for Server-Side Template Injection practice

The whole thing is meant to spin up with docker compose up and run on localhost:80 and localhost:81.

Simple right? fuh nah 🥀.

### Problem 1: I Wasn’t in the Docker Group

First error:

permission denied while trying to connect to the docker API

Classic. I had Docker installed but my user wasn’t in the docker group so every command needed sudo. Fixed it with:

sudo usermod -aG docker $USER

newgrp docker

The newgrp docker part applies it in your current session without needing to log out. After this, docker ps just worked.

### Problem 2: veth Pairs Not Supported — Bridge Networking Completely Broken

This one was actually painful. Every time a container tried to start I got:

Warning: mysqli::\_\_construct(): php\_network\_getaddresses: getaddrinfo failed:

Name or service not known in /var/www/html/db.php on line 8

After digging into it — my kernel (7.2.14-arch1-1) doesn't have the veth module. And br\_netfilter wasn't there either. Docker's default bridge networking literally cannot work without veth.

The fix was switching everything to network\_mode: host in docker-compose.yml. With host networking the containers share the host's network stack directly — no veth pairs needed. The key thing most people miss is you need network: host on the **build section too**, not just the runtime, because even the RUN apt-get install steps during the build need network access.

yaml

services:

web:

build:

context: .

dockerfile: Dockerfile

network: host # ← this is the important one most tutorials miss

network\_mode: host

### Problem 3: Debian Bullseye is EOL and the Packages are Gone

PHP 7.4 uses Debian Bullseye as its base. Bullseye hit end-of-life and a bunch of packages got pulled from the security mirror. So when the Dockerfile tried to install libpng-dev it got:

E: Failed to fetch http://deb.debian.org/debian-security/pool/updates/main/libp/

libpng1.6/libpng16-16\_1.6.37-3+deb11u4\_amd64.deb 404 Not Found

The packages moved to archive.debian.org. So I added this to the Dockerfile before any apt-get:

RUN sed -i 's|http://deb.debian.org/debian-security|http://archive.debian.org/debian-security|g' \

/etc/apt/sources.list && \

apt-get update && \

apt-get install -y --fix-missing libpng-dev libjpeg-dev

### Problem 4: Twig and PHP Version Conflict (The Annoying Loop)

The SSTI lab uses Twig. The Dockerfile had:

composer require "twig/twig:^3.0"

Twig ^3.0 now resolves to v3.27+ which requires **PHP 8.1**. The container is running PHP 7.4. So it fails.

I tried pinning it to twig/twig:^3.11.0 \<3.12 which is the last version with PHP 7.4 support — but then Composer blocked it because those versions have known security advisories and it refuses to install them by default.

I was stuck in a loop. Every version I tried, something was wrong.

The actual solution was just to **upgrade the SSTI container to PHP 8.2**. The SSTI lab only needs Twig + Apache. It doesn’t depend on any old PHP quirks. So switching to php:8.2-apache as the base image fixed everything — no archive mirror hacks, no Composer blocks, latest Twig just installs and works.

FROM php:8.2-apache   # just do this instead of fighting 7.4

The main lab stays on PHP 7.4 because those labs are meant to demonstrate old PHP vulnerabilities.

### Problem 5: MySQL Service Name Doesn’t Resolve on Host Network

After all that the lab finally built. But when I opened localhost:80 I got:

Warning: mysqli::\_\_construct(): php\_network\_getaddresses: getaddrinfo failed:

Name or service not known in /var/www/html/db.php on line 8

Preview unavailable *Yep, this exact screen greeted me after thinking I was done building.*

The PHP code in db.php had:

$servername = "bb-db";

That’s the Docker **service name**. It works fine with Docker bridge networking because Docker has an internal DNS that resolves service names. But with host networking there’s no Docker DNS — bb-db doesn't mean anything to the host system.

Since MySQL is also running in host mode it’s literally just on 127.0.0.1. One character change:

$servername = "127.0.0.1";

Because the files are volume-mounted this change reflects immediately in the container. No rebuild needed.

### Problem 6: SSTI Port Conflict

With host networking both Apache containers (main lab and SSTI) would try to bind to port 80. That’s obviously not going to work. I changed the SSTI container to use port 8081.

And when I visited localhost:8081, it literally just rendered the word "ssti" as plain text with zero links or exercises:

Preview unavailable *A blank white page just saying “ssti”. Peak web development.*

I replaced ssti-labs/index.php with a clean dashboard linking directly to ssti0x01.php, ssti0x02.php, and the test sandbox.

In Dockerfile-SSTI:

RUN sed -i 's/^Listen 80$/Listen 8081/' /etc/apache2/ports.conf && \

echo '\<VirtualHost \*:8081>...' > /etc/apache2/sites-available/000-default.conf

### Final Setup

After all of this, the final setup looks like:

Preview unavailable *Seeing this dashboard actually load on localhost after hours of fighting Docker errors was pure euphoria.*

**To start the lab every time:**

cd \~/bugbounty-lab

docker compose up -d

**To check it’s running:**

docker ps

**To stop before shutting down:**

docker compose stop

### Practicing From Another Laptop on the Same Network

I actually do my attacking from a different laptop that has all my tools — Burp Suite, wordlists, nuclei, ffuf etc. Since both are on the same Wi-Fi this is easy.

Find this machine’s local IP:

hostname -I

Then on your attacking machine just point everything at that IP instead of localhost:

http://10.x.x.x:80   → main lab

http://10.x.x.x:8081 → ssti lab

Your browser will say “Not Secure” because it’s plain HTTP. That’s fine. Just click through the warning or type http:// explicitly in the URL bar.

### Honestly()

If you’re on a standard Ubuntu or Kali install with a normal kernel this setup probably just works out of the box with the original docker-compose. Most of the issues I hit were specific to my Arch setup and kernel version.

But if you’re on Arch or a custom kernel and you’re seeing veth errors — host networking mode is the fix. Everything else flows from that one decision.

The lab is solid though. Good coverage of all the major vuln classes. Proper walkthrough videos for each one. Worth the setup pain.

*If this helped you or you’re hitting different errors feel free to drop a comment. Still going through the course myself …*
