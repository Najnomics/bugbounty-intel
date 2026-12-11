# csn-apache-httpd-14-flaws

- **Source URL:** https://cybersecuritynews.com/apache-http-server-discloses-14-flaws/
- **Fetched:** 2026-12-11
- **Researcher:** irsdl
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

The Apache Software Foundation released Apache HTTP Server 2.4.72 on December 9, 2026, fixing 14 vulnerabilities that could enable remote code execution, [expose client addresses through reverse DNS lookups](https://cybersecuritynews.com/apache-zookeeper-vulnerability/), bypass authentication, or crash web server processes.

The Apache HTTP Server advisory lists one critical, four important, four moderate, and five low-severity flaws, with exposure depending on the affected version, enabled modules, and server configuration.

The critical flaw, CVE-2026-137827, affects Apache HTTP Server 2.4.17 through 2.4.71 when HTTP/2 and client reverse DNS lookups are both in use. A reverse DNS lookup checks which hostname is linked to an IP address.

[Apache advises administrators](https://httpd.apache.org/security/vulnerabilities_24.html) to check the `Require host` directive and `HostnameLookups On` setting. The flaw can cause memory corruption and crash child processes, with potential for remote code execution.

A separate important flaw, CVE-2026-130807, affects the same version range. It is a use-after-free bug in mod\_ssl, meaning the server may try to use memory it has already released.

## **Apache HTTP Server Discloses 14 Flaws**

The flaw occurs during HTTP/2 connection shutdown and may let an unauthenticated client crash a child process or run code. The December flaws are [distinct from CVE-2026-119618](https://cybersecuritynews.com/apache-http-server-rce-exploitation/), which Apache fixed in November.

Cyber Security News previously covered the [Apache HTTP Server 2.4.71 patch](https://cybersecuritynews.com/apache-patches-critical-http-2-flaw/) and later reported on attacks targeting that earlier HTTP/2 flaw. Those reports do not establish that the newly disclosed flaws have been exploited.

CVE-2026-121991 affects versions 2.4.26 through 2.4.71. It can cause mod\_ssl to accept an unverified client certificate where Apache requires one to access a directory.

Another flaw, CVE-2026-106165, affects versions 2.4.23 through 2.4.71 and can bypass certificate checks for a directory or URL on servers using HTTP/2 with TLS 1.2.

The update also fixes CVE-2026-128881 in the mod\_authn\_socache authentication cache. On servers using affected cache providers, the flaw can crash worker processes.

It may allow access to resources protected by Basic or Digest authentication. Other fixes cover HTTP/2 crashes, [incorrect LDAP access checks](https://cybersecuritynews.com/apache-derby-bypass-authentication/), certificate chain limits, and a Unix cache cleanup flaw.

Apache recommends upgrading to 2.4.72. Prioritize internet-facing servers, especially those that use HTTP/2 with client hostname lookups or rely on Apache to enforce certificate or password checks.

If Apache came from an operating system vendor, check whether the vendor’s package includes the fixes rather than relying on its version number alone. Red Hat tracks affected packages in its CVE-2026-137827 notice.

| CVE | Affected versions | Potential impact | 
|---|---|---|
| CVE-2026-137827 | 2.4.17–2.4.71 | Memory corruption, a child-process crash, or possible remote code execution on servers using HTTP/2 with client reverse DNS lookups. | 
| CVE-2026-121991 | 2.4.26–2.4.71 | A child process may crash, or the server may accept an unverified client certificate and bypass directory-level access controls. | 
| CVE-2026-130807 | 2.4.17–2.4.71 | A memory-handling flaw during HTTP/2 connection shutdown can crash a child process or possibly allow remote code execution. | 
| CVE-2026-138782 | 2.4.47–2.4.71 | An HTTP/2 request-handling flaw can crash a child process, causing a denial of service. | 
| CVE-2026-141404 | 2.4.55–2.4.71 | An HTTP/2 stream-handling flaw can stop a child process and drop other active connections. | 
| CVE-2026-106165 | 2.4.23–2.4.71 | On HTTP/2 connections using TLS 1.2, clients may bypass certificate checks for a directory or URL location, or cause a denial of service. | 
| CVE-2026-128881 | 2.4.0–2.4.71 | On servers using certain authentication cache providers, the flaw can crash workers or sometimes bypass Basic or Digest authentication. | 
| CVE-2026-136280 | 2.4.28–2.4.71 | A memory-handling flaw in connection cleanup can crash a child process. | 
| CVE-2026-137884 | 2.4.55–2.4.71 | A memory-handling flaw involving output filters can crash a child process on certain configurations. | 
| CVE-2026-58577 | 2.4.58–2.4.71 | Incomplete cleanup can leave an invalid memory reference after an HTTP/2 stream is reset. | 
| CVE-2026-130902 | 2.4.0–2.4.71 | On Unix, a local user with write access to the cache directory may delete files outside it if `htcacheclean` runs as root. | 
| CVE-2026-135118 | 2.4.0–2.4.71 | The server may make an incorrect LDAP access decision when specific authorization settings are enabled. | 
| CVE-2026-138785 | 2.4.55–2.4.71 | A flaw in HTTP/2 worker memory handling can corrupt memory and crash a child process. | 
| CVE-2026-140065 | 2.4.20–2.4.71 | A client with a certificate from a trusted authority may bypass the certificate chain length limit set for a protected directory. | 

After updating, confirm that the running service uses the patched build and that protected URLs still reject clients without valid credentials or certificates. The release announcement on oss-security gives administrators the full list of fixes and affected versions to check against their deployments.

[Provide SOC With the Latest Threat Context from 16K Sources to Quickly Stop Incidents](https://any.run/threat-intelligence-lookup/?utm_source=csn&utm_medium=link+placement&utm_campaign=week+26-31&utm_content=ti+lookup+sales&utm_term=1026#contact-sales)
