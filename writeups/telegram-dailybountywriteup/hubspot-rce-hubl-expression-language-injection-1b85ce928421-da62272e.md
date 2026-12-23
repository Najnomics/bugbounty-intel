# HubSpot RCE

- **Source URL:** https://masimshahzad.medium.com/hubspot-rce-hubl-expression-language-injection-1b85ce928421
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15057 (id 15057)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a customer-editable template language exposed Java reflection, and why blocking one method was only the first layer of the fix.

A HubSpot RCE disclosed in 2018 started with a feature marketers use every day: custom templates. Researcher Aditya Gujar, working in HubSpot’s bug bounty program, found that HubL, the expression language customers use to build email and blog templates in the design manager, evaluated server-side expressions without hiding the Java objects underneath. That gap turned a design tool into remote code execution on HubSpot’s servers.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Server-side template / expression language injection leading to remote code execution
- **CWE (analytical mapping, not source-reported):** CWE-1336 (Improper Neutralization of Special Elements Used in a Template Engine), CWE-94 (Code Injection)
- **CVE:** CVE-2018–18893 (Jinjava before 2.4.6 did not block getClass; GitHub advisory GHSA-45r8–3495-x6rm)
- **CVSS / Severity:** 5.3 Moderate (CVSS 3.0, GitHub advisory for the Jinjava library)
- **Bounty:** Not reported

### How the HubSpot RCE Worked

HubL borrows its syntax from Jinja and is rendered by Jinjava, HubSpot’s open-source Java template engine. A simple arithmetic probe inside double curly braces came back evaluated, confirming that template source supplied by the user was executed on the server. Engine fingerprinting did not match ordinary Jinja behaviour, so Gujar read the HubL documentation and started probing built-in variables.

An undocumented request variable printed a Java-style object description, and calling getClass() on a string returned its Java class. From a class object, reflection could load and instantiate other classes. The class name led Gujar to the public Jinjava repository.

Direct routes to command execution were closed: instantiating java.lang.Runtime or java.lang.System failed. An alternative path through Java's scripting API was not blocked. A javax.script.ScriptEngineManager instance could load the Nashorn JavaScript engine, and script evaluated there could reach Java APIs and start processes. Because rendered output was returned to the user, command output could be read back in the response.

HubSpot fixed the issue quickly by disabling getClass() on variables, and later told Gujar it had applied for a CVE because other companies also used Jinjava. Jinjava 2.4.6 stopped allowing getClass() calls on 29 August 2018, and 2.4.7 stopped returning Class objects two days later. The write-up notes Jinjava dated from 2014, so the weakness had existed for roughly four years.

### Business Impact

Template rendering ran with the privileges of the application server, so code execution exposed customer data held by the CRM and the surrounding infrastructure. Because Jinjava is open source, every other product embedding an older version inherited the same exposure.

### Developer Fixes and Defense-in-Depth

Treat user-authored templates as untrusted code. Block reflection entry points and, separately, refuse to hand back objects that enable reflection:

```
BLOCKED_PROPERTIES = {"class", "classLoader", "declaringClass", "protectionDomain"}
BLOCKED_TYPES = ("java.lang.Class", "java.lang.ClassLoader")
def resolve_property(obj, name, audit):
    if name in BLOCKED_PROPERTIES or name.startswith("__"):
        audit.append(("blocked_property", name))
        raise PermissionError("Property not allowed in templates")
    value = lookup(obj, name)
    if type_name(value).startswith(BLOCKED_TYPES):
        audit.append(("blocked_result_type", type_name(value)))
        raise PermissionError("Type not allowed in templates")
    return value
```
Go further than a denylist: expose only an allowlisted set of variables and filters, run rendering with restricted JVM permissions, keep template engines patched, and alert when templates touch reflection-related names.

### Key Takeaways

1. **Customer templates are code execution surfaces:** Any feature that evaluates user expressions server-side needs a sandbox, not just syntax checks.
2. **Block the capability, not one spelling:** Closing getClass() helps, but also stop Class objects from being returned and restrict what templates can instantiate.
3. **Open-source engines spread risk:** A flaw in an embedded library affects every downstream product, so track advisories for template engines like any other dependency.

*Source credit: Original disclosure by Aditya Gujar, RCE in Hubspot with EL injection in HubL (Dec 7, 2018); discovered via Awesome-Bugbounty-Writeups. Fix and CVE details from the Jinjava changelog and GitHub advisory GHSA-45r8–3495-x6rm. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Shopify store takeover through a $15,250 email confirmation race condition. Follow @masimshahzad for daily bug bounty breakdowns.
