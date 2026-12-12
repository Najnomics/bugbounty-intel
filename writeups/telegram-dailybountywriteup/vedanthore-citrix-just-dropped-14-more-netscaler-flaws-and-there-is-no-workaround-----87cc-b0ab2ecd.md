# Citrix Just Dropped 14 More NetScaler Flaws — And There Is No Workaround ️

- **Source URL:** https://medium.com/@vedanthore/citrix-just-dropped-14-more-netscaler-flaws-and-there-is-no-workaround-%EF%B8%8F-87ccb41dcafc
- **Fetched from:** https://medium.com/feed/@vedanthore
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15046 (id 15046)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Citrix disclosed 14 more NetScaler flaws on December 10 — six critical, no workarounds, and it came nine days after attackers were already exploiting the last batch. Here is what changed, and what bounty hunters should take from it.

Your VPN gateway is supposed to be the front door with the strongest lock in the building.

Every remote worker, every partner, every admin session passes through it. It is the one box whose entire job is to decide who gets in and who stays out. So what happens when that box itself can be owned by a stranger with no login, no password, and no user clicking anything - and this time, there is not even a workaround to buy yourself time?

On **December 10, 2026**, Citrix admitted exactly that. Twice over, in two bulletins published the same day: **14 new vulnerabilities** across NetScaler ADC, NetScaler Gateway, NetScaler SVM, NetScaler Console, and Console Agent. **Six of them are critical, CVSS 9.3 to 9.4.** And Citrix lists **no workarounds**. Patching is the only remediation.

And here is the part that should make everyone uncomfortable: this came **nine days after** Citrix and CISA confirmed attackers were already actively exploiting three *earlier* NetScaler zero-days - dropping web shells, stealing credentials, and getting root. The December 10 batch has no confirmed exploitation yet. But NetScaler has earned its reputation the hard way, and every defender who has watched this product knows what usually comes next.

Let me break down what Citrix just disclosed, why the pattern keeps repeating, and what bounty hunters should take from it.

### 🔍 #1 — What Citrix Just Disclosed

Two bulletins, one day, fourteen CVEs.

**Bulletin CTX697390** covers 12 CVEs (CVE-2026-141110 through CVE-2026-141121) in NetScaler ADC, NetScaler Gateway, and the SDX management VM (SVM). **Bulletin CTX697402** covers 2 more CVEs (CVE-2026-141122 and CVE-2026-141123) in NetScaler Console and Console Agent.

The six criticals, all CVSS v4.0 9.3 to 9.4:

- **CVE-2026-141110 (9.4) — unauthenticated authentication bypass on the SVM.** No authentication, no privileges, no user interaction. All it takes is access to the SVM management interface.
- **CVE-2026-141111 (9.3) - memory overflow in Gateway and AAA virtual server handling.** Covers SSL VPN, ICA Proxy, clientless VPN, and RDP Proxy. No authentication required. Citrix lists the impact as denial of service and potential remote code execution. Any Gateway or AAA deployment meets the conditions.
- **CVE-2026-141112 (9.3) — memory overflow in load balancing and content switching**. Any appliance running load balancing or content switching virtual servers meets the preconditions.
- **CVE-2026-141122 and CVE-2026-141123 (9.4 each) - NetScaler Console flaws** enabling remote code execution and privilege escalation to root. CVE-2026-141123 additionally requires low-level privileges, but the Console is the management plane - root there is game over.
- **CVE-2026-141113 (9.3) - out-of-bounds write in feature data**paths. Large-scale NAT, NAT64, IP-in-IP/GRE/VXLAN/Geneve tunnels, the DHCP client, LLDP and high availability - memory-safety issues that can lead to information disclosure, denial of service and potential remote code execution.

One more deserves attention even though it is not rated critical: **CVE-2026-141120 affects every appliance regardless of configuration** and lets an attacker cause a denial of service or disclose limited memory contents. There is no deployment shape that escapes it.

**Fixed builds:** NetScaler ADC and Gateway **14.1-73.64** and **13.1-64.4**3 (plus FIPS builds), NetScaler Console **14.1-74.36.** Citrix also upgraded its own managed cloud services (Secure Private Access, Gateway Service, Adaptive Authentication, NetScaler Console Service), so those need no customer action. Customer-managed appliances are the ones at risk.

**What we do not know yet:** Citrix has published no additional technical details beyond the bulletins, and as of this writing there is **no public proof-of-concept and no confirmed exploitation** of this batch. Four national bodies responded the same day - the Netherlands NCSC, the Canadian Centre for Cyber Security, NHS England Digital, and CERT-EU - but none of them reports exploitation either. That is genuinely good news. It is also exactly what the last round looked like right before it turned bad.

### 🕸️ #2 — Nine Days Earlier, The Same Product Was Already Burning

To understand why defenders are not relaxing, rewind nine days.

On **December 1, 202**6, Citrix and CISA jointly confirmed **active exploitation** of three critical NetScaler zero-days: CV**E-2026-88771 (9.5), CVE-2026-88772 (**9.5**), a**nd CVE**-2026-88779 (**8.7). Two of them (CVE-2026-88771 and CVE-2026-88772) had been on CISA's Known Exploited Vulnerabilities catalog since September 27; CVE-2026-88779 joined on October 4.

**CVE-2026-88771** is a pre-authentication remote code execution flaw in the management interface. Attackers poison log handling through the authentication endpoint, and a maintenance script then executes their commands **as ro**ot. Researchers later showed attackers had exploited it as a zero-day for **at least two weeks before disclosure.**

**CVE-2026-88772** is a memory-corruption bug that triggers when DTLS is enabled on a VPN virtual server — an option that ships **enabled by default.**

**CVE-2026-88779** targets NetScaler deployments acting as SAML Service Providers or Identity Providers, and can take down SSO for an entire organization.

The observed impact was not theoretical. Threat reporting described attackers deploying **custom web shells and tunnelling malware,** gaining root access, **stealing credentials,** and spreading into internal networks. Patches shipped - CVE-2026-88771 and CVE-2026-88772 in the September 27 bulletin, the SAML fix following - but the exploitation had started weeks before disclosure, so patched appliances could still be carrying implants.

Now put the two rounds side by side. December 1: three criticals, actively exploited, web shells, root. December 10: fourteen more, six critical, no workarounds, no exploitation *ye*t. The gap between "no confirmed exploitation" and "actively exploited" has, for this product, repeatedly turned out to be days - and the December 1 round proves attackers were already inside before the first advisory existed.

This is also not a new pattern. **CitrixBleed (CVE-2023-4966)** in October 2023 was mass-exploited the same way: a session-hijacking flaw in the same gateway, the same internet-facing position, the same race between disclosure and exploitation**. CVE-2023-35**19 a few months earlier was the same story again. NetScaler is not uniquely badly written software. It is uniquely well-positioned software: internet-facing, high-privilege, and trusted by everything behind it. That combination is what makes every new NetScaler CVE a race.

### 📡 #3 — Why The Gateway Is The Juiciest Target Imaginable

A NetScaler Gateway sits in the worst possible place to be vulnerable and the best possible place to be attacked.

It terminates **VPN sessions, SSO flows, and application delivery** for the whole organization. Compromise it and you inherit authenticated sessions, credentials in transit, and a trusted position inside the perimeter. A web shell on a gateway is not a foothold on a random server - it is a foothold on the device that decides who is allowed inside.

That is why the December 10 criticals are shaped the way they are. The SVM bypass (CVE-2026-141110) targets the **management VM** - the **t**hing that manages the appliances. The Console flaws (CVE-2026-141122, CVE-2026-141123) target the **management plan**e - the thing that configures all of them. Attackers do not need to break the front door when the bulletin hands them the keys to the building manager's office.

And the Gateway memory overflows (CVE-2026-141111, CVE-2026-141112) need **no authentication at a**ll. The preconditions are just "runs Gateway or AAA" and "runs load balancing or content switching" - which is to say, nearly every production deployment. The one flaw that hits every appliance regardless of configuration (CVE-2026-141120) means there is no safe shape to hide in while you schedule the patch window.

For bug bounty hunters, this is the strategic takeaway, and it is the same one the FortiMail zero-day taught**: perimeter appliances are a high-value hunting ground.** VPN concentrators, email gateways, WAFs, firewalls, SSO portals, ADCs - internet-facing, high-privilege, and historically generous with unauthenticated remote code execution. CISA's KEV catalog is free reconnaissance: every entry is a bug class proven valuable against real targets, in a product category that keeps paying out.

### 🛡️ #4 — “No Workaround” Changes The Math Completely

Most vulnerability bulletins give defenders a ladder: disable a feature, block a port, restrict an interface, buy a week. This one does not.

Citrix lists n**o workarounds** for the December 10 batch. No configuration change mitigates these flaws. The only remediation is the patch. That matters for three reasons.

First, **the patch window is the exposure window.** Every day an internet-facing Gateway or Console sits unpatched is a day an unauthenticated attacker can reach a 9.3 memory overflow with no login. There is no “we disabled the feature” middle ground.

Second, **patching is step one, not the finish line** - and the December 1 round is the proof. CVE-2026-88771 was exploited for at least two weeks before disclosure. Any appliance that was internet-reachable in that window may already have a web shell, stolen credentials, or a persistence mechanism that survives the patch. The patch closes the door. It does not escort out whoever already walked through it. For anything exposed before the fix, you hunt - web shells, unexpected accounts, tunnelling processes, lateral movement - *before* you declare victory.

Third**, the Console flaws change the blast radius of a single patch cycl**e. If the management plane is compromised, every appliance it manages is suspect. Patching the ADCs while the Console that configures them is still vulnerable is patching the locks while someone else holds the master key.

For hunters, it is a reporting lesson too: when you find a memory corruption or auth bypass on an appliance-class target, the impact section should spell out the position, not just the bug. "Unauthenticated memory overflow" undersells it. "Unauthenticated memory overflow on the device that terminates every VPN session and SSO flow in the organization, with no workaround available" is the report that gets the bounty it deserves.

### 🎯 #5 — The Bug-Bounty Playbook For This Bug Class

This batch is a textbook example of a bug class that pays. Here is how to hunt it:

**Memory corruption on the gateway, tested where the trust is thinnest.** Gateway, AAA, and load balancing virtual servers parse attacker-controlled input before authentication. Fuzz the pre-auth surface: DTLS handling on VPN virtual servers (that is where CVE-2026-88772 lived), SAML request handling (CVE-2026-88779), and the login and authentication endpoints (CVE-2026-88771 was log handling, of all things). The pre-auth parsers are where the memory bugs live.

**Authentication bypass, tested on the management plane. Th**e SVM and Console flaws are the reminder that the management interfaces are their own attack surface. Test them as a separate target: session handling, authentication checks on management APIs, and every endpoint that assumes "only admins reach this." Management interfaces that were never supposed to be internet-facing often are - Shodan and Censys will tell you in minutes.

**Hunt the pattern, not the CVE.** When a KEV drops for one NetScaler flaw, the pattern is often portable: the same memory handling, the same auth check, the same log pipeline frequently exists in sibling features and sibling products. The December 10 batch has twelve CVEs in one bulletin - that is a vendor finding a bug class, not a single bug. Read the bulletin as a map of where the class lives.

**Watch KEV like a feed.** Every CISA KEV addition is a signal: this bug class, in this product category, is being exploited *right now.* When the December 1 KEV landed, the correct move was not just to patch NetScaler - it was to ask which other appliances in your scope share the same shape. KEV is not just a defender's list. It is a hunter's reading list.

**Scope discipline stays non-negotiable.** None of this is permission to spray payloads at random NetScaler boxes. Test in your lab, test in-scope targets, and report the sink even before you have proven full RCE - a confirmed unauthenticated memory corruption on a gateway is already a critical finding.

### 🛠️ Testing Checklist — Unauthenticated Gateway Flaws

Here is my checklist for this bug class:

**Finding the sink:**

- Which virtual servers are exposed, and what do they parse before authentication? (Gateway, AAA, load balancing, content switching.)
- DTLS enabled on VPN virtual servers? SAML SP or IdP configured? Management interfaces reachable from the internet?
- Fuzz pre-auth inputs: login endpoints, SAML requests, DTLS handshakes, and any handler that writes attacker input into logs.

**Proving the impact:**

- Can you crash the service remotely with no credentials? (That is the DoS primitive — and usually the first sign of a memory bug.)
- Can you control the crash — length, content, offset? (Control is what turns a crash into code execution.)
- What runs with the privileges of the vulnerable process? (On NetScaler, the answer has repeatedly been root.)

**Appliance-specific:**

- Is the management plane (SVM, Console) exposed to the internet? (Shodan/Censys check — it should never be, and often is.)
- Are there legacy features or old admin panels with their own parsers and auth checks?
- After any finding: check for persistence mechanisms, not just the initial crash — web shells, rogue accounts, tunnelling processes.

**Impact framing for the report:**

- Do not write “memory corruption.” Write what it *becomes*: unauthenticated RCE on the VPN gateway, root on the management plane.
- Name the blast radius: what traffic flows through this box? What trust does it hold? What sessions does it terminate?
- Include the “patch is not clean” note: recommend hunting for prior compromise, not just the fix — especially given the December 1 zero-days were exploited for weeks before disclosure.

### 🏁 Final Thoughts

The Citrix story is unsettling for the same reason every appliance zero-day is unsettling: the attack does not come through the front door. There is no phishing email to spot, no credential to steal, no user to trick. A stranger sends a crafted request to the box that is supposed to keep strangers out - and gets to run code on it.

And the timeline is the real story. September 27: patches ship for the first two zero-days - weeks after exploitation began. December 1: a joint Citrix-CISA advisory confirms the exploitation, web shells and stolen credentials and all. December 10: fourteen more flaws, six critical, no workarounds, no confirmed exploitatio*n ye*t. The defenders who handle this well will not win with speed - the last round was already automated before the advisory existed. They will win with structure: management interfaces that were never on the internet, patch windows measured in hours rather than quarters, and the discipline to hunt for compromise *after* patching, not instead of it.

Test the pre-auth surface. Question the appliances. And remember: when the box that guards the perimeter falls, it falls with all of its trust intact. Verify first, trust later. 🔒

*Found this useful? Follow for more real-world vulnerability breakdowns and bug bounty content. 🙌*

*Thanks for reading! If this breakdown helped you understand how appliance zero-days actually work, consider supporting the work:*

☕ **Buy me a Coffee**: [https://ko-fi.com/loopxvedant](https://ko-fi.com/loopxvedant)

*Every coffee keeps the deep-dives coming.*

**⚠️ Ethical Disclaimer:** This article is for educational purposes only. The techniques and vulnerabilities discussed here are explained to help defenders and bug bounty hunters understand real attack chains. Never test systems you don't own or lack explicit written permission to test. Unauthorized access is illegal - hack ethically, report responsibly, and stay on the right side of the law.
