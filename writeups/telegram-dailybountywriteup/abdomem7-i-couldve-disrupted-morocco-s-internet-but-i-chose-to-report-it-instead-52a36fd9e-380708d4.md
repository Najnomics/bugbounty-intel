# I Could’ve Disrupted Morocco’s Internet — But I Chose to Report It Instead

- **Source URL:** https://medium.com/@abdomem7/i-couldve-disrupted-morocco-s-internet-but-i-chose-to-report-it-instead-52a36fd9efb2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821182401/https://medium.com/@abdomem7/i-couldve-disrupted-morocco-s-internet-but-i-chose-to-report-it-instead-52a36fd9efb2
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10193 (id 10193)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I Could’ve Disrupted Morocco’s Internet — But I Chose to Report It Instead

# **Introduction:**

One command. That’s all it would take to hijack hundreds of servers — and the company running them didn’t even care. This is what happens when you find critical vulnerabilities, report them responsibly… and get ignored.

# The Discovery

It started, like most questionable decisions, at 3 A.M.

I wasn’t some elite hacker probing hardened networks — just a guy running `masscan` out of sheer boredom, watching IP ranges blink into existence like a digital campfire. My goal? Nothing noble. No bug bounties, no research papers. Just the dumb curiosity of seeing what outdated garbage was still clinging to the internet. Lame hobby for sure, but you find crazy stuff from time to time.

Then I hit Morocco.

A `/16` block responded with a grotesque lineup of ancient services:

- OpenSSH 4.3 (released when YouTube was still in beta).
- BIND 9.3.6-P1 (a DNS server older than some cybersecurity professionals).
- An SMTP service that returned errors like a broken vending machine.

I expected *some* vulnerabilities. What I got was a CVSS 10.0 goldmine — hundreds of exploits, many with public PoCs so reliable you could weaponize them by accident. GitHub repos with shit names like `ssh-4.3-pwner.py`, Metasploit modules flagged as *"100% reliable"*, and CVE writeups that basically said *"yes, this still works in 2024."*

The craziest part? Nobody seemed to care. These weren’t abandoned test boxes — they routed real traffic. ISPs, businesses, maybe even hospitals or government systems. All one `curl` command away from becoming someone’s botnet zombie.

This didn’t stop here, I found the thing that made me stay all night: they are building an ENTIRE IP block on an outdated vulnerable RedHat distro, The systems were running **Red Hat Enterprise Linux 5**, an operating system so ancient it should be in a cybersecurity museum behind bulletproof glass.

To put you in scale, here is what someone can do with this:

## Why RHEL 5 Is a Catastrophe

This wasn’t just “old.” This was “the entire Linux kernel is a vulnerability” territory:

- End-of-Life Since 2017 (no security patches for 7+ years)
- Contains Multiple 10.0 CVSS Vulnerabilities with weaponized exploits
- Every Component Was Rotten:
- Kernel exploits (`SSV-93135`) → Full system takeover
- Privilege escalation (`SSV-89724`) → User to root in one command
- Memory corruption (`SSV-88877`) → Remote code execution via network services

## The “Kill Chain” Waiting to Happen

An attacker could have:

1. Used OpenSSH/BIND exploits to get a foothold
2. Escalated privileges via RHEL 5 kernel flaws
3. Installed persistent rootkits that would survive reboots
4. Pivoted to other systems on the internal network

## The Truly Terrifying Part

These weren’t obscure research vulnerabilities — Metasploit had ready-to-use modules for many of these flaws. A script kiddie could have turned this ISP’s infrastructure into his personal botnet.

While the individual service vulnerabilities were bad, RHEL 5 meant the entire operating system was a liability. Even if they patched one service:

- The kernel itself was hackable
- Core system libraries had unpatched flaws
- No amount of service-level fixes could fully secure these systems

This wasn’t just “patch a few CVEs” — it needed **complete system replacement**.

# The Report & The Runaround: How They Pretended to Care

On June 3rd, 16:26, I sent them a polite, detailed email — the kind you’d hope would trigger alarms in any competent IT department.

## What I Included:

✔ Full vulnerability report (100KB text log file)

✔ CVSS 10.0 risks highlighted

✔ Links to public exploits (GitHub, Metasploit, ExploitDB)

✔ Step-by-step breakdown of how RHEL 5 could be weaponized

I wasn’t asking for money, a bounty, or even a thank-you. Just: *“Hey, your house is on fire. Maybe put it out?”* — -

# Their Response: Corporate Fluff Edition

Two days later, I got this masterpiece of negligence:

“Hello, We have planned corrective actions to resolve this issue in the coming days. Thank you for reporting your findings. Best regards,”


*Translation:* “We’ll pretend to care until you go away.

# My Follow-Up: Breaking It Down for Them

I figured maybe they didn’t grasp the severity, so I replied:

- Explained how RHEL 5 kernel exploits could chain with SSH/BIND flaws
- Mentioned Metasploit modules by name
- Warned about botnet recruitment potential Their response? Even more insulting:

*“Hello, yes we have taken down that server in the mean time.*

*Thanks again.”*


The Lie:

- The server was still online.
- Pingable, scannable, and still vulnerable.
- Their “fix” was a fictional shutdown. — -

# Why This Matters

1. They knew. The evidence was undeniable.
2. They lied. Claimed action while doing nothing.
3. They gambled. With their users’ security, not theirs. This wasn’t incompetence — it was willful negligence. — -

# The Aftermath (Or Lack Thereof)

Weeks later:

- Same vulnerabilities.
- Same exploits.
- Same risk to citizens. I stopped checking. Some orgs won’t fix things until they’re burned to the ground by an actual attack. — -

# The Ugly Truth

- Bug bounty? I’d have settled for a *“We fixed it”* email.
- Recognition? They couldn’t even give me honest feedback.
- Moral victory? Only if “being right while everything burns” counts.

# Final Thoughts: The Silent Epidemic of Digital Negligence

This isn’t just about one Moroccan ISP. This is about a global pattern of apathy — where those responsible for critical infrastructure treat security reports like spam emails.

## The Hall of Shame (Just My Personal Submissions Folder)

1\. Nigerian University Admin Panels

- Exposed student records (SQLi + default creds)
- Response: *Silence*

2\. Myanmar ISP Hardware

- Factory-default passwords on backbone routers
- Response: *Radio silence for 18 months*

3\. “Crypto-Savvy/ AI” Influencer Platforms

- Storing API keys in public GitHub repos or leaked with JS bundles
- Response: *Blocked me on Twitter*

The common thread? Silence. Denial. Inertia.

# What This Means for Me (And Why I Keep Doing It)

I didn’t expect a trophy. Not even a *“thanks.”* But here’s the ugly truth:

1. The Public Pays the Price

- When a hospital’s DNS gets hijacked because of BIND 9.3.6, patients don’t know it was preventable
- When a student’s data leaks, they’ll blame hackers — not the admins who ignored warnings

2\. We’re the Unpaid Janitors of the Internet

- Reporting vulns is like cleaning up trash in a park while others keep littering
- No glory, just the quiet knowledge that *maybe* you spared someone harm

3\. The Disappointment Never Stings Less

- Every *“we’ve taken corrective actions”* lie still feels like a punch
- But I’d rather be the fool who tries than the cynic who shrugs

# A Message to Those in Charge

To the admins, CEOs, and “IT guys” reading this:

- Your indifference has victims — they just don’t know it’s you they should blame
- “Nobody attacked us yet” isn’t a strategy — it’s dumb luck
- When researchers report flaws for free, the least you owe is honesty

# Why I’m Not Quitting

Because somewhere:

- A grandmother’s pension data is on that outdated server
- A small business relies on that unpatched DNS
- Someone’s life could get worse because of this

And if my 3 A.M. masscan sprees catch even one disaster before it happens? Worth it.

# Last Line (For the Silent Defenders Like Us)

*“The internet is held together by duct tape and the stubborn few who keep reporting flaws — knowing most will be ignored. Do it anyway.”*

# Epilogue: How to Stay Sane

1. Document everything (CYA for when they get hacked)
2. Lower expectations (Assume they’ll ignore you)
3. Focus on the rare wins (The 1% who actually fix things)

*“I did my part. Their negligence is their legacy.”*
