# When Industrial IoT Devices Are Left Open

- **Source URL:** https://medium.com/@hacker_might/when-industrial-iot-devices-are-left-open-my-cybersecurity-research-on-red-lion-g3-web-server-a910d242d6b0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250715224236/https://medium.com/@hacker_might/when-industrial-iot-devices-are-left-open-my-cybersecurity-research-on-red-lion-g3-web-server-a910d242d6b0
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10207 (id 10207)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# ***When Industrial IoT Devices Are Left Open: My Cybersecurity Research on Red Lion G3 Web Server Vulnerabilities***

Industrial systems running without authentication? What could possibly go wrong — apart from unauthorized access, misconfigurations, or, say, production sabotage? While scanning with Censys, I found Red Lion G3 Web Servers wide open to the internet. No login screens, just pure, industrial hospitality. Welcome to the softer side of critical infrastructure.

**Red Lion Controls** is a well-known manufacturer of operational technology (OT) devices used in industrial automation and control systems. Their products, including the **G3 Web Server**, are commonly deployed in sectors like manufacturing, energy, transportation, and utilities to monitor and manage programmable logic controllers (PLCs), sensors, and SCADA systems. These devices play a key role in real-time data visualization, remote configuration, and control of industrial processes.

## Technical Discovery and Proof of Concept (PoC):

Using the query “**G3 Web Server**”, I identified exposed Red Lion industrial devices across multiple internet-wide search engines:

**• Censys:** 129 devices publicly accessible

• **FOFA**: 216 devices exposed

• **MODAT**: 106 devices found

These devices were accessible over standard HTTP without any form of authentication. The vulnerability is not complex — the exposure is due to complete lack of access control on the web interface.

## Proof of Concept (PoC):

1\. Take any IP address from the results of the above queries.

2. Open the IP in a browser: http://\<IP>

**Observed Characteristics Across Exposed Devices:**• No login prompt or access control on the web interface

• System configurations, logs, and operational data fully visible

• Some interfaces allow configuration changes directly through the browser

This widespread lack of enforced authentication represents a serious misconfiguration pattern across industrial deployments — one that could easily be avoided with secure-by-default design principles.

## Impact:

The exposed Red Lion G3 Web Servers create serious risks for industrial control systems:

**• Unauthorized Access:** Anyone can view or modify device settings without login.

**• Data Exposure:** Internal IPs, logs, and system details are visible — aiding targeted attacks.

**• Operational Disruption:** Misconfigurations can lead to downtime or system failure.

**• Reputation & Financial Loss:** Exploitation could lead to real-world disruption and brand damag

**Responsible Disclosure Summary:**• Reported to

**CISA**as part of standard ICS vulnerability reporting.

•

**Red Lion**reviewed the case and stated it’s a misconfiguration, not a product flaw.

• I fully agree — the issue stems from insecure deployments by system integrators.

• Permission granted for public disclosure to raise awareness.

• The goal is to highlight real-world risks in OT security and promote secure-by-default deployment practices.

## Conclusion:

Misconfigured industrial IoT devices continue to pose serious risks to critical infrastructure security. This research highlights the urgent need for secure-by-default practices in operational technology (OT) deployments.
