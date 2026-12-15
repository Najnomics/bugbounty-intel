# NemesIIS

- **Source URL:** https://medium.com/@vedanthore/nemesiis-one-request-took-over-3-000-iis-servers-and-patching-is-not-enough-63be5a15f844
- **Fetched from:** https://medium.com/feed/@vedanthore
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15049 (id 15049)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
A CVSS 9.8 IIS flaw hit thousands of servers in days. Here is why the patch alone will not kick attackers out.

One web request. No username. No password. No user clicking anything.

That is all it took to run code on thousands of Microsoft IIS servers this week. The flaw is called NemesIIS, it carries a CVSS score of 9.8 out of 10, and by the evening of December 10, 2026, Huntress had already seen it exploited on 3,247 servers across about 2,945 organizations. That is one vendor's visibility alone, not the whole internet.

Then Microsoft found a second critical, exploited IIS flaw while investigating NemesIIS, and shipped an emergency patch for that too.

Here is the part most headlines miss: the patch closes the front door, but it does not kick out an attacker who already copied the server’s master key.

🔍 #1 - What Actually Happened This Week

The speed is the story:

- **Reported:** On December 2, 2026, Searchlight Cyber and OpenAI reported the flaw to Microsoft, according to Tenable's FAQ. The researcher who discovered it is Adam Kues of Searchlight Cyber, who says OpenAI models such as Daybreak heavily assisted the work, with a lot of human guidance.
- **Patched:** On December 8, 2026, Microsoft patched the flaw in its December Patch Tuesday release and Searchlight announced it under the name NemesIIS, holding back technical details to give defenders time. The bug is tracked as CVE-2026-142748.
- **Exploited:** On December 9, 2026, exploitation was recorded in the wild, Searchlight published its full technical writeup after a proof of concept became public, and CISA added NemesIIS to its Known Exploited Vulnerabilities catalog, with a December 12 deadline for US federal agencies.
- **Mass exploitation:** On December 10, 2026, the count exploded. Huntress reported 3,157 servers across about 2,863 organizations impacted as of 17:00 UTC, including a wave of roughly 100 newly compromised hosts in a single 10-minute window. Later that evening the count reached 3,247 servers in about 2,945 organizations.
- **Second flaw:** Also on December 10, 2026, Microsoft disclosed a second IIS flaw, CVE-2026-105519, released an out-of-band emergency update for it, and confirmed active exploitation. CISA added it to the Known Exploited Vulnerabilities catalog the same day, with a December 13 deadline for federal agencies.

Patch on Tuesday. Mass exploitation by Wednesday. A second exploited IIS zero-day by Thursday. That is a fire drill for every Windows web server on the internet.

And the exposed population is huge. Censys told Dark Reading its public scans showed approximately 1.49 million internet-facing IIS hosts running classic ASP.NET, about 75 percent of the IIS servers it sees. Patch level cannot be read from a scan, but the target pool was enormous and the exploit needed almost nothing from the victim.

#### 🧩 #2 - How One Request Becomes Code Execution

Think of IIS as the receptionist of a hotel, and classic ASP.NET as a translator who works behind the desk. When a guest asks for a page, the translator sometimes has to write a fresh instruction sheet on the spot and hand it to the kitchen - that is runtime compilation. The translator takes the page, generates source code from it, compiles it, and runs it.

NemesIIS is a flaw in how that instruction sheet gets written. Part of the attacker's request path ends up inside the generated source code without being made safe first. So the attacker is not really asking for a page at all. They are slipping their own lines into the instruction sheet, and the translator faithfully compiles and runs them.

That is why Microsoft and CISA classify it as code injection, and why the impact is so severe:

- **No login needed:** It is a pre-authentication flaw. The attacker does not need an account, a session, or any interaction from a real user.
- **One crafted request:** Searchlight Cyber says an unauthenticated attacker can trigger it with one HTTP request against a default installation of IIS with ASP.NET enabled.
- **Code runs as the application:** The injected code executes with the permissions of the web application’s app pool - which is often enough to read configuration files, connection strings, and secrets the application can reach.
- **Even default sites are exposed:** CISA warns the flaw can be triggered against affected IIS and ASP.NET servers including default applications. You did not need a custom, buggy app. The bug is in the platform itself.

Who is affected? Classic ASP.NET on .NET Framework 3.5 and 4.6.2 through 4.8.1, on Windows 10, Windows 11, and Windows Server 2016 through 2025, per Microsoft's advisory as summarized by Tenable. Searchlight Cyber says Windows Server 2012 is also vulnerable, though it does not appear in Microsoft's advisory and its Extended Security Updates ended in October 2026 - which makes any surviving 2012 server a problem with no patch coming.

ASP.NET Core and modern .NET (.NET 5 and later) are not affected. The danger lives in the old stack - the one still running banks, hospitals, government portals, and forgotten internal tools.

The vulnerable technology is not exotic. It is boring, trusted, and everywhere.

#### 💥 #3 - What Attackers Did Once They Got In

This was not quiet espionage. Vendors describe widespread, opportunistic exploitation across industries and geographies, with multiple campaigns and likely multiple actors. Everybody piled in at once.

Here is what Huntress, Sophos, Rapid7, Cisco Talos, and others reported seeing after the initial request:

- **Web shells:** Small malicious files, often unexpected .aspx files in web directories, that give the attacker a permanent back door they can revisit through a browser.
- **Cryptominers:** Payloads that turn the victim’s server into someone else’s money printer, including XMRig miners reported by several teams.
- **Privilege escalation:** Tools used to climb from the app pool’s limited permissions up to full SYSTEM-level control of the machine.
- **Credential harvesting:** Searches for passwords, database connection strings, API keys, and cloud credentials stored in configuration files.
- **Cobalt Strike beacons:** Rapid7 reported that in some environments attackers used PowerShell to deploy a Cobalt Strike beacon - a sign that at least some intrusions were preparing for deeper, hands-on activity.
- **Persistence:** Unfamiliar scheduled tasks and newly created accounts, the classic ways to survive a reboot and a patch.

CISA also flags NemesIIS as known to be used in ransomware campaigns, per Tenable’s December 10 update. The catalog names no campaign, so I will not invent one.

The first request gets the attacker in. Everything after that is about staying in and stealing things that remain valuable after the patch.

#### 🔑 #4 - The Machine Key Trap: Why Patching Is Not Enough

Classic ASP.NET uses a secret called the machine key to sign and encrypt things like ViewState and authentication data. Think of it as the hotel's master key plus the wax seal on every official letter. If the seal matches, the server trusts the letter. If someone copies the master key and the seal, they can forge letters the server will accept as genuine.

Attackers knew this. Huntress, Sophos, and other teams observed scripts and web shells injected into IIS instances that searched configuration directories, memory, and other locations specifically for ASP.NET machine keys. In one case reported by Rapid7, the output file of a command searching for machine keys contained a full ASP.NET machine key.

Now the trap: the December updates do not invalidate existing machine keys. Blackpoint Cyber flagged this, Field Effect said the same, and Huntress put it plainly - with a stolen machine key, an attacker could potentially get back into an environment even after a patch has been applied, by forging ViewState data the server trusts.

Real remediation is a sequence, not a single click:

- **Patch both flaws:** Install the December 8 .NET Framework update for NemesIIS and the December 10 out-of-band Windows update for CVE-2026–105519. They are separate fixes - one does not cover the other.
- **Restart the server:** Microsoft and CISA both stress that systems are not protected until the restart completes. Vulnerable code can stay loaded in memory on a patched-but-not-restarted box.
- **Rotate the machine keys:** CISA urges organizations to rotate ASP.NET machine keys on internet-facing or potentially exposed IIS servers after patching, then restart IIS or the host. Sophos adds the easy-to-miss detail: rotate both explicitly configured keys and automatically generated ones.
- **Rotate everything else the app could read:** App pool and service account passwords, database connection strings, API keys, and any cloud identity attached to the server.
- **Hunt before you declare victory:** Preserve logs, isolate suspected servers before rebooting where possible, and look for unexpected .aspx files, web shells, unfamiliar scheduled tasks, and newly created accounts.

And what about that second flaw? CVE-2026-105519 scores 8.1, is rated Critical by Microsoft, and is an improper resolution of path equivalence bug in IIS. CISA describes it as allowing unauthenticated attackers to bypass certain application restrictions, allowing for remote code execution. Microsoft told The Register it uncovered this vulnerability while investigating NemesIIS. ThreatLocker's CEO told The Register it does not seem nearly as widespread as NemesIIS, but the post-exploitation activity will look very similar - because once code runs on IIS, the playbook converges.

Miss any step and the incident is not actually over.

#### 🎯 #5 - The Bug-Bounty Playbook For This Bug Class

You will not get paid for firing a public exploit at production - and you must never try. The value is in finding exposed, forgotten, and incompletely remediated corners.

**Hunt the forgotten IIS surface.** In scope, inventory every IIS host, not just the main website. The dangerous ones are the side doors: Remote Desktop Web Access portals, Exchange and SharePoint front ends, WSUS servers, and legacy ASP.NET applications nobody has touched since 2016. Tenable notes Horizon3.ai confirmed exploitation against a default IIS site, WSUS, Remote Desktop Web Access, DotNetNuke, and an Exchange Server back end. If it speaks classic ASP.NET and faces the internet, it belongs on the list.

**Hunt the patch gaps, not the exploit.** Your report does not need a shell. It needs evidence: an internet-facing IIS server still running an affected .NET Framework version, a server patched but never restarted, or a Windows update installed while the separate .NET Framework update was missed. That last one is the trap of this incident - a dashboard can show Windows as up to date while NemesIIS remains open, because the fixes ship in different packages.

**Hunt the incomplete remediation.** This is the finding most teams will miss. A server that was exposed and unpatched between December 8 and its patch date, but whose machine keys were never rotated, is still carrying risk. So is a server restored from an old backup with the same keys and credentials. Frame it exactly that way: patching closed the entry point, but stolen keys and persistence were never addressed.

**Hunt the adjacent path bugs.** CVE-2026-105519 is a reminder that path handling in IIS - how the server decides whether two different-looking paths are the same resource - is a rich bug class. In your own lab, study how path equivalence, encoding, and normalization interact with access restrictions. Authorization bypass through path confusion pays across many programs, not just Microsoft's.

**Scope discipline stays non-negotiable.** Never send exploitation attempts at systems you do not own or lack explicit permission to test. A confirmed affected version on an internet-facing, in-scope host, documented with timestamps and exposure evidence, is already a critical report. You do not need to prove code execution on someone else's production server - and trying to can end your bounty career and create legal trouble.

#### 🛠️ Testing Checklist - IIS and Classic ASP.NET Exposure

Here is my checklist for this bug class:

**Finding the exposed surface:**

- Which IIS servers are internet-facing, including RD Web Access, Exchange, SharePoint, WSUS, and legacy portals? (The forgotten host is the finding.)
- Which of them run classic ASP.NET on .NET Framework 3.5 or 4.6.2 through 4.8.1? (ASP.NET Core and .NET 5 and later are not affected by NemesIIS.)
- Are any Windows Server 2012 machines still exposed? (Searchlight says vulnerable, Microsoft’s advisory does not list it, and no patch is coming.)

**Proving the patch state:**

- Is the December 8, 2026 .NET Framework update installed - not just the Windows cumulative update? (They are different packages.)
- Is the December 10, 2026 out-of-band Windows update for CVE-2026–105519 installed?
- Has every patched server actually been restarted since? (No restart, no protection.)

**Proving the remediation is complete:**

- Were ASP.NET machine keys rotated after patching, including auto-generated keys, followed by an IIS or host restart?
- Were app pool passwords, connection strings, API keys, and cloud credentials rotated on any server exposed while unpatched?
- Has someone checked web directories for unexpected .aspx files and web shells, plus scheduled tasks and new accounts, in logs from December 8 onward?

**Impact framing for the report:**

- Do not write “outdated IIS.” Write what it becomes: unauthenticated remote code execution with one request, mass-exploited within a day of the patch, with thousands of servers hit.
- Name the blast radius: what does this server host, what secrets can its app pool read, and where can an attacker pivot from here?
- Include the machine key note: if keys were not rotated, patching alone does not evict an attacker who already copied them.

#### 🏁 Final Thoughts

NemesIIS is a perfect storm in a boring costume: an old, trusted platform, a flaw in the platform itself, one unauthenticated request, and attackers who understood that the machine key was worth more than the initial access.

The numbers tell the speed story: patched December 8, exploited December 9, thousands of servers across thousands of organizations by December 10, and a second exploited IIS flaw patched out of band before the week ended. The defenders who come out of this clean will not be the ones who patched fastest on paper. They will be the ones who patched both flaws, restarted, rotated the keys and credentials, and hunted for persistence before declaring the incident closed.

For bounty hunters, the highest-value finding is probably not a clever new exploit. It is the forgotten IIS portal, the missed .NET update behind a green Windows dashboard, and the patched server whose machine keys were never changed.

Patch both. Restart. Rotate the keys. And remember: closing the door means nothing if the attacker already copied the master key. Verify first, trust later. 🔒

*Found this useful? Follow for more real-world vulnerability breakdowns and bug bounty content. 🙌*

*Thanks for reading! If this breakdown helped you understand how NemesIIS actually works, consider supporting the work:*

☕ [**Buy me a Coffee**](https://ko-fi.com/loopxvedant) (ko-fi.com)

*Every coffee keeps the deep-dives coming.*

**⚠️ Ethical Disclaimer:** This article is for educational purposes only. The techniques and vulnerabilities discussed here are explained to help defenders and bug bounty hunters understand real attack chains. Never test systems you don't own or lack explicit written permission to test. Unauthorized access is illegal - hack ethically, report responsibly, and stay on the right side of the law.
