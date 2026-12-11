# cert-eu-2026-024-iis-dotnet-httpsys

- **Source URL:** https://www.cert.europa.eu/publications/security-advisories/2026-024/
- **Fetched:** 2026-12-11
- **Researcher:** irsdl
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

## Critical Vulnerabilities in Microsoft IIS, .NET Framework and HTTP.sys

*History:*

- *09/12/2026 --- v1.0 -- Initial publication*
- *10/12/2026 --- v1.1 -- Add information about the new vulnerability CVE-2026-105519*

## Summary

On 8 December 2026, Microsoft released security updates addressing two critical vulnerabilities affecting web servers running **Microsoft Internet Information Services (IIS)** \[1, 4, 6\]:

- **CVE-2026-142748** (dubbed **NemesIIS**), a critical remote code execution vulnerability in **ASP.NET** on **.NET Framework**
- **CVE-2026-145705** (dubbed **iis2bleed**), a high severity information disclosure vulnerability in **HTTP.sys** that can leak `web.config` contents.

When Microsoft published its advisory, CVE-2026-142748 was not known to be exploited \[4\]. Searchlight Cyber, which discovered the vulnerability, has since reported that a proof-of-concept exploit was published by VulnCheck and that GreyNoise recorded in-the-wild exploitation \[3\].

**\[New\]** On 10 December 2026, Microsoft released an out-of-band IIS security update addressing the vulnerability CVE-2026-105519. This flaw allows an unauthenticated attacker to bypass certain application access restrictions, possibly leading to remote code execution. Microsoft reports active exploitation of the vulnerability \[7\].

CERT-EU strongly recommends applying both the .NET Framework and the Windows security updates as soon as possible, prioritising internet-facing IIS servers, then checking for compromise and rotating machine keys and other secrets where exposure cannot be excluded.

## Technical Details

The vulnerability **CVE-2026-142748**, with a CVSS score of 9.8, is a code injection vulnerability in the ASP.NET dynamic compilation pipeline \[4\]. Specially crafted characters in the URL path, such as encoded quotation marks or line separators, can break out of compiler directives in the source code that ASP.NET generates, allowing attacker-controlled code to be compiled and executed on the server \[1\]. The vulnerability does not depend on a specific application \[2\]: the exploit chain uses `.aspx` files present on every standard Windows installation, so a server does not need to run a custom ASP.NET site to be affected \[3\].

The vulnerability **CVE-2026-145705**, with a CVSS score of 7.5, is an out-of-bounds read in the handling of HTTP/2 and HTTP/3 range requests by HTTP.sys, allowing an unauthenticated attacker to read past the end of files held in the IIS file cache \[5, 6\]. Leaking `web.config` requires HTTP/2 or HTTP/3 to be enabled (HTTP/2 is enabled by default for HTTPS sites on IIS 10), an [8.3 short name](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/18e63b13-ba43-4f5f-a5b7-11e871b71f14) to exist for `web.config`, and `runAllManagedModulesForAllRequests` not to be set to `true` \[5\]. If `web.config` also contains an explicit `machineKey`, the leaked key can be used to execute code with the identity of the application pool; auto-generated keys are not exposed \[5\]. The researchers also report that the over-read can crash the system \[5\].

**\[New\]** The vulnerability **CVE-2026-105519**, with a CVSS score of 8.1, is due to improper resolution of path equivalence in Microsoft Internet Information Services (IIS) allows an unauthorised attacker to execute code over a network. It allows an unauthenticated attacker to bypass certain application access restrictions. Depending on how an application is configured, exploitation could expose sensitive information, allow access to protected functionality, cause a denial of service, or lead to remote code execution \[7, 8\].

## Affected Products

The **CVE-2026-142748** affects .NET Framework 3.5 and 4.6.2 to 4.8.1 on supported versions of Windows 10, Windows 11 and Windows Server 2016 to 2025 \[4\].

The researchers report that IIS with ASP.NET Framework is vulnerable from Windows Server 2012 to Windows Server 2025 \[2\]; no fix is listed for Windows Server 2012 and 2012 R2 (End-of-Life products) \[4\]. The researchers confirmed exploitation on a default IIS installation with ASP.NET enabled \[2\]. Applications built on ASP.NET for .NET Framework, including Microsoft Exchange Server and SharePoint Server, run on the affected platform and are protected by the .NET Framework update. ASP.NET Core is not affected \[3\].

**CVE-2026-145705** affects Windows 10 versions 1809, 21H2 and 22H2, Windows 11 versions 24H2, 25H2, 26H1 and 26H2, and Windows Server 2019, 2022 and 2025, including Server Core installations \[6\]. Windows Server 2016 and Windows 11 23H2 are not listed; the researchers state that versions they did not examine should not be considered cleared \[5\]. Any application serving HTTP/2 or HTTP/3 through HTTP.sys may be affected, not only IIS \[5\].

**\[New\] CVE-2026-105519** affects Windows 10, Windows 11 and Windows Server 2022 and 2025. Successful exploitation requires an affected application to use ASP.NET Forms authentication and configuration-based access restrictions on a protected endpoint. These administrator-controlled settings are not present in every deployment \[8\].

Fixed builds and update packages for each platform are listed in the vendor advisories \[4, 6, 8\].

## Recommendations

CERT-EU strongly recommends:

- **\[Updated\]** Installing the latest Windows and .NET Framework security updates applicable to the host configuration, regardless of the applications hosted, and restarting the affected servers \[1, 4, 7\].
- Applying vendor updates for third-party ASP.NET-based applications, where applicable \[1\].

After patching, on servers that were reachable from untrusted networks (e.g. the internet) before the updates were applied, the following actions must be conducted:

- **check for signs of compromise** (such as web shells, new files or unexpected child processes of `w3wp.exe`) before relying on key rotation alone, as code execution may have been obtained through CVE-2026-142748;
- **rotate ASP.NET machine keys**, as well as connection-string passwords and other secrets stored in `web.config` or readable by the application pool, after the updates are applied. A leaked key remains usable until it is replaced \[5\]. Rotation invalidates existing sessions and may make data encrypted with the old key unreadable; on web farms, the same new key must be set on all nodes.

CERT-EU also recommends isolating or decommissioning IIS servers running on platforms for which no fix is listed or that are no longer supported by the vendor, such as Windows Server 2012 and 2012 R2.

### Temporary Mitigation

If patching cannot be performed immediately:

- For CVE-2026-142748, Microsoft has published Azure Web Application Firewall custom rules for Azure Front Door and Azure Application Gateway, intended to complement patching, not to replace it \[1\]. The researchers also shared mitigation options with Cloudflare and Akamai \[2\]; customers should check with their provider whether these are enabled. WAF rules target known exploitation patterns and may miss variants. Where ASP.NET on .NET Framework is not needed, removing it from IIS removes the exposure.
- For CVE-2026-145705, disabling HTTP/2 and HTTP/3 in HTTP.sys is the only measure that stops both the over-read and the crashes. It applies to all HTTP.sys services on the host, forces clients back to HTTP/1.1, breaks gRPC and requires a reboot \[5\]. Denying the `~` character in URLs or stripping existing 8.3 short names only closes the route to `web.config`, and leaves the over-read in place \[5\].
- **\[New\]** For CVE-2026-105519, Microsoft advises to use Azure Front Door as an interim mitigation and to add a custom Web Application Firewall (WAF) rule designed to block exploitation of CVE-2026-105519 \[7\].

### Detection

For CVE-2026-142748, the published exploit chain suggests hunting leads rather than validated indicators: unusually long URL paths containing `/.../` or `\..\` sequences, cookieless tokens such as `(X(A))`, or encoded Unicode quotation marks and line separators (e.g. `%E2%80%A8`) in IIS and HTTP.sys logs \[3\]. Variants and false positives should be expected; unexpected child processes of `w3wp.exe` in EDR telemetry are a stronger signal.

For CVE-2026-145705, the researchers suggest looking in IIS logs for `404` responses to 8.3 short names such as `WEB~1.CON`, followed by `206` responses to the same client \[5\]. Short-name `404` responses alone are common from scanners and do not prove exploitation.

## References

\[2\] [https://www.slcyber.io/research/nemesiis](https://www.slcyber.io/research/nemesiis)

\[3\] [https://www.slcyber.io/research/nemesiis-writeup](https://www.slcyber.io/research/nemesiis-writeup)

\[4\] [https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)

\[6\] [https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705)

\[8\] [https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519)
