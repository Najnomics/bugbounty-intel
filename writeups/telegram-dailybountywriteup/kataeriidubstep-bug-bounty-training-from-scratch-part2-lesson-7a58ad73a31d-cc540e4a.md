# Bug bounty training from scratch(part2->lesson

- **Source URL:** https://medium.com/@kataeriidubstep/bug-bounty-training-from-scratch-part2-lesson-7a58ad73a31d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240105163013/https://medium.com/@kataeriidubstep/bug-bounty-training-from-scratch-part2-lesson-7a58ad73a31d
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4675 (id 4675)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug bounty training from scratch(part2->lesson11):

--

**Sentinels in the Digital Realm: Decoding Intrusion Detection and Prevention Systems (IDS/IPS)**

In the ever-evolving landscape of cybersecurity, where the digital frontier is fraught with potential threats, Intrusion Detection and Prevention Systems (IDS/IPS) stand as vigilant guardians, orchestrating a delicate dance between detection and prevention. This exploration delves into the inner workings of IDS/IPS, unraveling the mechanisms by which these systems detect and thwart network attacks. Additionally, it sheds light on common evasion techniques employed by adversaries, highlighting the dynamic nature of the cybersecurity battleground.

**Understanding the Essence of IDS/IPS:**

**Intrusion Detection Systems (IDS):**

- IDS function as watchful sentinels, monitoring network and system activities for signs of malicious behavior or security policy violations. They analyze traffic patterns, logs, and event data to identify anomalies that may indicate a potential security threat.

**Intrusion Prevention Systems (IPS):**

- Building upon the capabilities of IDS, IPS go a step further by not only detecting potential threats but actively preventing them. IPS employ a range of techniques, such as blocking or modifying network traffic, to proactively thwart malicious activities before they can compromise the integrity of the network.

**Working Mechanisms of IDS/IPS:**

**Signature-Based Detection:**

- IDS/IPS use signature-based detection, where predefined patterns or signatures of known threats are compared against network traffic. If a match is found, the system triggers an alert or takes preventive action.

**Anomaly-Based Detection:**

- Anomaly-based detection involves establishing a baseline of normal network behavior. Deviations from this baseline, such as unusual traffic patterns or unexpected system activities, trigger alerts as they may indicate a potential intrusion.

**Heuristic-Based Detection:**

- Heuristic-based detection relies on rules and behavioral analysis to identify potential threats. By assessing the behavior of network traffic and system activities, heuristic approaches aim to detect novel or previously unknown threats.

**Response and Prevention:**

- IDS/IPS can respond to detected threats in real-time. Responses may include alerting administrators, blocking malicious traffic, or modifying network configurations to prevent the identified threat from causing harm.

**Common Evasion Techniques:**

**Encryption and Tunneling:**

- Attackers may encrypt or encapsulate malicious traffic to evade detection. This tactic aims to make the traffic appear benign to security systems that rely on inspecting unencrypted or unobfuscated data.

**Traffic Fragmentation:**

- Adversaries may fragment malicious payloads across multiple network packets, making it challenging for IDS/IPS to reconstruct and analyze the complete threat. This fragmentation can help attackers bypass detection mechanisms.

**Polymorphic Malware:**

- Polymorphic malware dynamically changes its code or appearance with each iteration, making it challenging for signature-based detection to identify the threat consistently. This adaptability allows the malware to evade traditional security measures.

**Zero-Day Exploits:**

- Zero-day exploits target vulnerabilities that are not yet known to the vendor or the security community. Since there are no signatures or known patterns for these exploits, they can initially evade detection by signature-based IDS.

**False Positives and Evasion of Alerts:**

- Attackers may attempt to flood IDS/IPS with false positives or generate high volumes of non-malicious traffic to distract and overwhelm the system. In the chaos of alerts, the actual malicious activity may go unnoticed.

**Conclusion: Balancing Vigilance and Adaptability**

As the digital realm continues to evolve, so do the tactics employed by cyber adversaries. IDS/IPS play a pivotal role in the cybersecurity ecosystem, acting as both sentinels and proactive defenders. However, the cat-and-mouse game between defenders and attackers underscores the need for continuous adaptation and innovation in cybersecurity strategies. Understanding the working mechanisms of IDS/IPS and the evasion techniques used by adversaries provides the foundation for a dynamic and resilient defense posture, ensuring that these digital sentinels remain effective in the face of ever-evolving cyber threats.
