# TO BECOME A SOC EXPERT(DAY-8)

- **Source URL:** https://medium.com/@VulnHunt3r/to-become-a-soc-expert-day-8-f7bd3b16287f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251007225937/https://medium.com/@VulnHunt3r/to-become-a-soc-expert-day-8-f7bd3b16287f
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11193 (id 11193)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# TO BECOME A SOC EXPERT(DAY-8)

2 min read1 day ago

## Day 8: SIEM Correlation Rules & Alert Tuning

## 1. What is a SIEM Correlation Rule?

A **correlation rule** in a SIEM (like Splunk, QRadar, or Wazuh) detects patterns that indicate potential attacks by **connecting multiple events together**.

Example:

- A single failed login = not suspicious.
- 20 failed logins + 1 successful login = **possible brute-force attack** ⚠️

Correlation rules make this link automatically.

## 2. Why Correlation Rules Are Critical for SOC Analysts

- **Detect real threats** from thousands of logs.
- **Reduce false positives** (avoid alert fatigue).
- **Speed up detection & response** — before attackers cause damage.
- **Automate detection of complex attack patterns.**

## 3. Real-World Example Scenarios

### 🧠 Example 1: Brute-Force Login Detection

**Rule Logic:**

```
IF
   (Failed login attempts > 10 from same IP within 5 minutes)
THEN
   Trigger alert: "Possible brute-force attack"
```
**SOC Action:** Block IP, reset password, and investigate source.

### 🧠 Example 2: Privilege Escalation

**Rule Logic:**

```
IF
   (User account creates new admin account)
AND
   (Process execution from cmd.exe or PowerShell)
THEN
   Trigger alert: "Suspicious privilege escalation"
```
**SOC Action:** Disable new account, check logs for persistence or lateral movement.

### 🧠 Example 3: Data Exfiltration

**Rule Logic:**

```
IF
   (User uploads large amount of data to unknown IP/domain)
AND
   (Data transfer happens outside office hours)
THEN
   Trigger alert: "Possible data exfiltration"
```
**SOC Action:** Isolate host, review logs, and block the external connection.

## 4. Common SIEM Tools Used

- **Splunk Enterprise Security (ES)**
- **IBM QRadar**
- **Elastic SIEM / Wazuh**
- **Azure Sentinel**
- **ArcSight / LogRhythm**

## 5. How SOC Analysts Tune Alerts

Alert tuning = **reducing noise** and **improving accuracy**.

**Steps:**

1. **Review false positives** regularly.
2. **Whitelist known IPs/domains/users** (e.g., internal scanners).
3. **Adjust thresholds** (e.g., 3 failed logins → 10 failed logins).
4. **Add context** (match logs with threat intel or user behavior).
5. **Test new rules** in a staging environment before production.

## 6. SOC Workflow Example

1. SIEM raises alert → “Multiple failed logins from 203.0.113.10.”
2. Analyst checks context → IP belongs to a **known attacker** (via Threat Intel).
3. Correlation rule confirms: failed → success → privilege change.
4. SOC executes playbook → isolate system, block IP, escalate to IR team.

## 7. Skills You Learn Here

- Writing **custom correlation rules** in SIEM.
- **Analyzing logs** from Windows/Linux/Network devices.
- **Tuning alerts** to focus on high-value events.
- Understanding **MITRE ATT&CK mapping** for detection logic.

Tomorrow, we’ll move to **Day 9: Log Analysis and Event Correlation**

**happy learning :) from vulnhunt3r**
