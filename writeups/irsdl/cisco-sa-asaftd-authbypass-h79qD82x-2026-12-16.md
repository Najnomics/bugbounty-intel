# cisco-sa-asaftd-authbypass-h79qD82x-2026-12-16

- **Source URL:** https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x
- **Fetched:** 2026-12-17
- **Researcher:** irsdl
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Cisco Security Advisory

# Cisco Secure Firewall Adaptive Security Appliance and Secure Firewall Threat Defense Software SSL VPN Vulnerabilities

[Base 7.4](https://sec.cloudapps.cisco.com/security/center/cvssCalculator.x?version=3.1&vector=CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N)

**Click Icon to Copy Verbose Score**

CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N/E:X/RL:X/RC:X

- Multiple vulnerabilities in the remote access SSL VPN feature of Cisco Secure Firewall Adaptive Security Appliance (ASA) Software and Cisco Secure Firewall Threat Defense (FTD) Software could allow an unauthenticated, remote attacker to bypass authentication and obtain a valid VPN connection. For more information about these vulnerabilities, see the [Details](#details) section of this advisory.
Cisco has released software updates that address these vulnerabilities. There are no workarounds that address these vulnerabilities. This advisory is available at the following link:
[https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x)
This advisory is part of a group of advisories. For a complete list of the advisories and links to them, see [Cisco Advance Notification for Publication of December 16, 2026, Security Advisories](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-notice-j8koP0jH).

- ## Vulnerable Products These vulnerabilities affect Cisco devices if they are running a vulnerable release of Cisco Secure Firewall ASA Software, Cisco Secure FTD Software, or Cisco Secure Access that is configured for remote SSL VPN and a tunnel group with an authentication method that requires interactive follow-up steps, such as LDAP, RADIUS, or LOCAL authentication. For information about which Cisco software releases are vulnerable, see the [Fixed Software](#fs) section of this advisory.
### Determine the SSL Remote Access VPN Configuration If the running configuration contains the **webvpn** keyword and remote SSL VPN is enabled on at least one interface, the configuration is vulnerable, as shown in the following table:
Cisco Secure Firewall ASA Software and Secure FTD Software Feature Vulnerable Configuration SSL Remote Access VPN <sup>1</sup> webvpn 
enable \<*interface\_name*>1. For Cisco Secure FTD Software, remote access VPN features are enabled from**Devices > VPN > Remote Access** in Cisco Secure Firewall Management Center (FMC) Software or from **Remote Access VPN** in Cisco Secure Firewall Device Manager (FDM).
## Products Confirmed Not Vulnerable Only products listed in the [Vulnerable Products](#vp) section of this advisory are known to be affected by these vulnerabilities.
Cisco has confirmed that these vulnerabilities do not affect Cisco Secure Firewall ASA Software or Secure FTD Software if all tunnel groups, including **DefaultWEBVPNGroup**, are configured for authentication using digital certificates with Simple Certificate Enrollment Protocol (SCEP) enrollment disabled.
Cisco has also confirmed that these vulnerabilities do not affect the following Cisco products: 
  - Cloud-delivered Firewall (CDFW)
  - Cloud-delivered Firewall Management Center (cdFMC)
  - Secure FMC Software


- The vulnerabilities are not dependent on one another. Exploitation of one of the vulnerabilities is not required to exploit another vulnerability. In addition, a software release that is affected by one of the vulnerabilities may not be affected by the other vulnerabilities. Details about the vulnerabilities are as follows: **CVE-2026-131525: Cisco Secure Firewall ASA Software and Secure FTD Software Remote Access SSL VPN Authentication Bypass Vulnerability**
A vulnerability in the remote access SSL VPN user authentication process of Cisco Secure Firewall ASA Software and Cisco Secure FTD Software could allow an unauthenticated, remote attacker to obtain a remote VPN SSL connection with no authentication required. This vulnerability is due to a logic error during user authentication. An attacker could exploit this vulnerability by authenticating with a password that could be rejected and leave a stale remote access VPN authentication handle. A successful exploit could allow the attacker to reuse the remote access VPN authentication handle and connect with no authentication. Cisco has released software updates that address this vulnerability. There are no workarounds that address this vulnerability. Bug ID(s): [CSCww34305](https://bst.cloudapps.cisco.com/bugsearch/bug/CSCww34305)
CVE ID: CVE-2026-131525
Security Impact Rating (SIR): High
CVSS Base Score: 7.4
CVSS Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N
**CVE-2026-131527: Cisco Secure Firewall ASA Software and Secure FTD Software Remote SSL VPN Login Hijack Vulnerability**
A vulnerability in the remote access SSL VPN login process of Cisco Secure Firewall ASA Software and Cisco Secure FTD Software could allow an unauthenticated, remote attacker to hijack an in-progress login attempt by another user and successfully connect with no password. This vulnerability is due to incorrect generation and validation of the login request. An attacker could exploit this vulnerability by generating a login request that refers to a previously staged remote access SSL VPN authentication handle. A successful exploit could allow the attacker to hijack the connection of another user without authentication. Cisco has released software updates that address this vulnerability. There are no workarounds that address this vulnerability. Bug ID(s): [CSCwu42507](https://bst.cisco.com/bugsearch/bug/CSCwu42507)
CVE ID: CVE-2026-131527
Security Impact Rating (SIR): Medium
CVSS Base Score: 6.8
CVSS Vector: CVSS:3.1/AV:N/AC:H/PR:N/UI:R/S:U/C:H/I:H/A:N
**CVE-2026-131526: Cisco Secure Firewall ASA Software and Secure FTD Software Remote Access SSL VPN Login Cancellation Denial of Service Vulnerability**
A vulnerability in the remote access SSL VPN login process of Cisco Secure Firewall ASA Software and Cisco Secure FTD Software could allow an unauthenticated, remote attacker to cancel the in-progress multifactor authentication or password challenge login of another user. This vulnerability is due to predictable fields in the authentication request. An attacker could exploit this vulnerability by starting a malicious remote access SSL VPN login for reconnaissance purposes. A successful exploit could allow the attacker to predict login authentication fields and cancel future login requests, resulting in a denial of service (DoS) condition for the targeted user. Cisco has released software updates that address this vulnerability. There are no workarounds that address this vulnerability. Bug ID(s): [CSCwu42507](https://bst.cisco.com/bugsearch/bug/CSCwu42507)
CVE ID: CVE-2026-131526
Security Impact Rating (SIR): Medium
CVSS Base Score: 5.3
CVSS Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:L
**CVE-2026-131529: Cisco Secure Firewall ASA Software and Secure FTD Software Invalid VPN Username Match Vulnerability**
A vulnerability in the remote access SSL VPN authentication feature of Cisco Secure Firewall ASA Software and Cisco Secure FTD Software could allow an unauthenticated, remote attacker to hijack a pending VPN session of another user. This vulnerability is due to an insufficient string comparison. An attacker could exploit this vulnerability by sending crafted HTTP traffic to an affected device. A successful exploit could allow the attacker to hijack a pending VPN session of another user. Cisco has released software updates that address this vulnerability. There are no workarounds that address this vulnerability. Bug ID(s): [CSCwx84192](https://bst.cisco.com/bugsearch/bug/CSCwx84192)
CVE ID: CVE-2026-131529
Security Impact Rating (SIR): Medium
CVSS Base Score: 5.3
CVSS Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N

- There are no workarounds that address these vulnerabilities.


- Cisco considers any workarounds and mitigations (if applicable) to be temporary solutions until an upgrade to a fixed software release is available. To remediate these vulnerabilities and avoid future exposure as described in this advisory, Cisco strongly recommends that customers upgrade to the fixed software indicated in this advisory. ### Fixed Releases In the following tables, the left column lists Cisco software releases. The right column indicates whether a release is affected by the vulnerabilities that are described in this advisory and the first release that includes the fix for these vulnerabilities. Customers are advised to upgrade to an appropriate [fixed software release](https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html#fixes) as indicated in this section.
Cisco Secure Firewall ASA Software Release First Fixed Release 9.18 and earlier Migrate to a fixed release. 9.20 9.20.4.54 9.22 9.22.3.50 9.23 Migrate to a fixed release. 9.24 9.24.10.3 
Cisco Secure FTD Software Release First Fixed Release 7.2 and earlier Migrate to a fixed release. 7.4 Hot fix: 7.4.12-HZ-3 
7.4.13 (Jan 2027)7.6 Hot fix: 7.6.10-ES-1 
7.6.11 (Jan 2027)7.7 Migrate to a fixed release. 10.0 Migrate to a fixed release. 10.1 Hot fix: 10.1.1-F-2 for Secure Firewall 200 Series platforms 
Hot fix: 10.1.1-E-1 for all other platforms The Cisco Product Security Incident Response Team (PSIRT) validates only the affected and fixed release information that is documented in this advisory. **Secure Access**
Cisco has addressed these vulnerabilities in Cisco Secure Access, which is cloud based. No user action is required. ### Cisco Secure Firewall ASA, Secure FMC, and Secure FTD Software To help customers determine their exposure to vulnerabilities in Cisco Secure Firewall ASA, Secure FMC, and Secure FTD Software, Cisco provides the [Cisco Software Checker](https://sec.cloudapps.cisco.com/security/center/softwarechecker.x). This tool identifies any Cisco security advisories that impact a specific software release and the earliest release that fixes the vulnerabilities that are described in each advisory (“First Fixed”). If applicable, the tool also returns the earliest release that fixes all the vulnerabilities that are described in all the advisories that the Software Checker identifies (“Combined First Fixed”).
To use the tool, go to the [Cisco Software Checker](https://sec.cloudapps.cisco.com/security/center/softwarechecker.x) page and follow the instructions. Alternatively, use the following form to search for vulnerabilities that affect a specific software release. To use the form, follow these steps:
  1. Choose which advisories the tool will search-all advisories, only advisories with a Critical or High [Security Impact Rating (SIR)](https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html#asr), or only this advisory.
  2. Choose the appropriate software.
  3. Choose the appropriate platform.
  4. Enter a release number-for example, **9.20.3.4** for Cisco Secure Firewall ASA Software or **7.4.2** for Cisco Secure FTD Software.
  5. Click **Check**.
For instructions on upgrading a Cisco Secure FTD device, see the appropriate [Cisco Secure FMC upgrade guide](https://www.cisco.com/c/en/us/support/security/defense-center/products-installation-guides-list.html).
### Additional Resources For help determining the best Cisco Secure Firewall ASA, Secure FMC, or Secure FTD Software release, see the following Recommended Releases documents. If a security advisory recommends a later release, Cisco recommends following the advisory guidance. [Cisco Secure Firewall ASA Compatibility](https://www.cisco.com/c/en/us/td/docs/security/asa/compatibility/asamatrx.html)
[Cisco Secure Firewall ASA Upgrade Guide](https://www.cisco.com/c/en/us/td/docs/security/asa/upgrade/asa-upgrade/planning.html)
[Cisco Secure Firewall Threat Defense Compatibility Guide](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/compatibility/threat-defense-compatibility.html)

- The Cisco PSIRT is not aware of any public announcements or malicious use of the vulnerabilities that are described in this advisory.

- Cisco would like to thank the following people for reporting these vulnerabilities: 
  - Ilyass El Hadi of Armadin: CVE-2026-131525
  - Ilyass El Hadi of Armadin and Himanshu Anand of watchTowr: CVE-2026-131526 and CVE-2026-131527
  - Himanshu Anand of watchTowr: CVE-2026-131529

- To learn about Cisco security vulnerability disclosure policies and publications, see the [Security Vulnerability Policy](http://www.cisco.com/web/about/security/psirt/security_vulnerability_policy.html). This document also contains instructions for obtaining fixed software and receiving security vulnerability information from Cisco.
For additional information on Cisco's vulnerability management, disclosure cadence, and software patching strategy, see [Cisco's Transition to a Risk-Based Vulnerability Disclosure Model](https://sec.cloudapps.cisco.com/security/center/resources/risk-based-disclosure).

- Version Description Section Status Date 1.0 Initial public release. - Final 2026-DEC-16 [Show Less]

- ### SOFTWARE DOWNLOADS AND TECHNICAL SUPPORT The [Cisco Support and Downloads](https://www.cisco.com/c/en/us/support/index.html) page on Cisco.com provides information about licensing and downloads. This page can also display customer device support coverage for customers who use the My Devices tool. Please note that customers may download only software that was procured from Cisco directly or through a Cisco authorized reseller or partner and for which the license is still valid.
Customers who purchase directly from Cisco but do not hold a Cisco service contract and customers who make purchases through third-party vendors but are unsuccessful in obtaining fixed software through their point of sale should obtain upgrades by contacting the [Cisco Technical Assistance Center (TAC)](https://www.cisco.com/c/en/us/support/web/tsd-cisco-worldwide-contacts.html). Customers should have the product serial number available and be prepared to provide the URL of this advisory as evidence of entitlement to a free upgrade.
When [considering software upgrades](https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html#fixes), customers are advised to regularly consult [the advisories](https://www.cisco.com/go/psirt) for the relevant Cisco products to determine exposure and a complete upgrade solution. In all cases, customers should ensure that the devices to be upgraded contain sufficient memory and confirm that current hardware and software configurations will continue to be supported properly by the new release. If the information is not clear, customers are advised to contact the [Cisco Technical Assistance Center (TAC)](https://www.cisco.com/c/en/us/support/web/tsd-cisco-worldwide-contacts.html) or their contracted maintenance providers.
### LEGAL DISCLAIMER DETAILS CISCO DOES NOT MAKE ANY EXPRESS OR IMPLIED GUARANTEES OR WARRANTIES OF ANY KIND, INCLUDING THE WARRANTIES OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR USE. WITHOUT LIMITING THE GENERALITY OF THE FOREGOING, CISCO DOES NOT GUARANTEE THE ACCURACY OR COMPLETENESS OF THIS INFORMATION. THIS DOCUMENT IS PROVIDED ON AN "AS IS" BASIS. YOUR USE OF THE INFORMATION ON THE DOCUMENT OR MATERIALS LINKED FROM THE DOCUMENT IS AT YOUR OWN RISK. CISCO RESERVES THE RIGHT TO CHANGE OR UPDATE THIS DOCUMENT AT ANY TIME. Copies or summaries of the information contained in this Security Advisory may lack important information or contain factual errors. Customers are advised to visit the [Cisco Security Advisories](https://www.cisco.com/go/psirt) page for the most recent version of this Security Advisory. The Cisco Product Security Incident Response Team (PSIRT) assesses only the affected and fixed release information that is documented in this advisory. See the [Cisco Security Vulnerability Policy](https://sec.cloudapps.cisco.com/security/center/resources/security_vulnerability_policy.html#fixes) for more information.
