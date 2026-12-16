# Local Privilege Escalation in CyberGhost VPN for macOS

- **Source URL:** https://medium.com/@diego.caridei/local-privilege-escalation-in-cyberghost-vpn-for-macos-d11f8e2e3743
- **Fetched from:** https://medium.com/feed/@diego.caridei
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15050 (id 15050)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Background: privileged helpers and the authentication problem

Lots of macOS apps need to do a handful of things as root — install a driver, change a network route, write to a system path. The sanctioned design is a **privileged helper tool**: a small root daemon, installed with SMJobBless (or the newer SMAppService), that exposes a narrow XPC interface. The GUI app runs unprivileged and sends requests; the helper does the privileged work.

That design is only as strong as one thing: **how the helper decides whether to trust the process on the other end of the connection.**Because any local process can look up a helper’s Mach service and open a connection to it, the helper *must* authenticate its callers. Get that wrong and you have handed every local user a root button.

Apple’s guidance (Technical Note **TN3127**, *“Inside Code Signing: Requirements”*, and the XPC security docs) is explicit about the right and wrong way to do this:

- ✅ **Right:** validate the caller’s **audit token**(xpc\_connection\_get\_audit\_token →SecCodeCopyGuestWithAttributes with kSecGuestAttributeAudit), or set a code-signing requirement on the connection (-\[NSXPCConnection setCodeSigningRequirement:\], macOS 12+). The audit token is a kernel-maintained, un-forgeable description of the peer **for the lifetime of that connection**.
- ❌ **Wrong:** validate by **process ID**(-\[NSXPCConnection processIdentifier\], or kSecGuestAttributePid). A PID is just a number. It is **not**bound to the connection, and it can be **reused** — which is the entire bug below.

### The vulnerable check

CGHelper is a SMJobBless helper signed by Team ID JHBA9UTELB (CyberGhost S.R.L. / Kape Technologies). When a connection arrives, it tries to confirm the caller is the real CyberGhost app before exposing its protocol. Reconstructed, the check does roughly this:

// NSXPCListenerDelegate

- (BOOL)listener:(NSXPCListener \*)l shouldAcceptNewConnection:(NSXPCConnection \*)c {

pid\_t pid = c.processIdentifier; // \<-- PID, not audit token

SecCodeRef code = NULL;

NSDictionary \*attrs = @{ (id)kSecGuestAttributePid : @(pid) }; // \<-- PID lookup

SecCodeCopyGuestWithAttributes(NULL, (\_\_bridge CFDictionaryRef)attrs, 0, &code);

// ... copy signing info, memcmp the leaf cert / team id against the expected one ...

if (/\* cert matches JHBA9UTELB \*/) {

c.exportedInterface = \[NSXPCInterface interfaceWithProtocol:@protocol(CGHelperProtocol)\];

c.exportedObject = self;

\[c resume\];

return YES;

}

return NO;

}

Every ingredient is here for the anti-pattern:

1. The identity comes from processIdentifier / kSecGuestAttributePid.
2. There is **no** audit\_token, and **no**setCodeSigningRequirement:.
3. The validation happens **once**, at connection-accept time, against whatever process currently owns that PID.

Point 3 is the crack. The check asks “what is running as PID *N right now*?” — not “what process actually opened this connection?” Those are the same thing only if you never let the PID’s image change. We are about to change it.

### The exploit: PID reuse via execve

The primitive is older than XPC itself, and it survives into the Mach world because of one detail: **execve() replaces a process's image but keeps its Mach ports and most of its kernel state.** The connection you opened *before* the exec is still open *after* it — but the executable backing your PID is now a different, attacker-chosen binary.

So an unprivileged attacker does:

1. **Connect** to com.cyberghostsrl.cyberghostmac.CGHelper and get the remote object proxy. (The helper hasn't validated anything meaningful yet.)
2. **Fire** a privileged request on that connection (e.g. startVpnWith: / startMTUTest). The message is now queued on the kernel side.
3. **execve()** a *legitimately signed* CyberGhost binary onto the current process image — same PID, new (valid) code identity.
4. When the helper runs shouldAcceptNewConnection: (or re-checks on the message) and resolves the caller's PID, SecCodeCopyGuestWithAttributes now describes the **real, correctly-signed CyberGhost binary**. The team-IDmemcmp passes. The request is executed as **root**.

In pseudo-C, the attacker’s core is just:

// 1-2) open XPC connection to CGHelper, send the privileged selector...

// (NSXPCConnection in the real PoC)

// 3) become a signed CyberGhost process, in place, same PID:

char \*av\[\] = { "/Applications/CyberGhost VPN.app/Contents/MacOS/CyberGhost VPN",

NULL };

execv(av\[0\], av); // Mach ports + the in-flight XPC request survive this

There is a race — you are betting the helper resolves the PID *after*your exec lands — but it is a **winnable** race: you control the timing of both the send and the exec, and you can retry freely because a failed attempt just gets rejected, not punished. (Contrast this with a helper whose daemon is "warm" and validates synchronously *before*returning from accept — those are far harder to beat. CyberGhost's is not one of those.)

### Proof it actually fires

The clean way to prove a PID-race worked is to compare a **control**run against the **race** run and count the root children the helper spawned on our behalf.

- **Control** — a plain unprivileged client that connects and callsstartVpnWith: *without* the exec trick: **0** root processes spawned. The helper rejects us. Good — the check isn't trivially broken.
- **Race** — same call, with the execve-onto-a-signed-binary step:**9** root route processes, each with **ppid = CGHelper**.

That parentage is the whole story: route(8) running as **uid 0**, parented by the root helper, launched on behalf of a **uid 502** process that owns nothing privileged. The authentication boundary is gone.

### What you get: the CGHelperProtocol surface

Once the helper trusts you, it exposes CGHelperProtocol. The methods drive NSTask invocations of hardcoded system tools, as root:

MethodRoot actionstartVpnWith:configures the tunnel — wireguard-go, ifconfig, route, networksetupstartMTUTestruns route / ping-style probes as rootstopVpntears down the tunnelkillAllVpnConnectionskills processes / resets state

**Demonstrated impact (High):** an unprivileged local user can drive**root-level network reconfiguration** — add/replace routes, change DNS and network settings, bring interfaces up/down. On an endpoint that is a serious integrity and traffic-interception primitive (reroute or MITM all host traffic, tamper with DNS) and a reliable foothold for further escalation.

**Not (yet) demonstrated — stated honestly:** turning startVpnWith: into *arbitrary* command execution as root. The method shells out to a fixed set of binaries with argument construction in between; whether its parameters can be coerced into arbitrary-argv or arbitrary-binary execution needs more work. I am not claiming a root shell — I am claiming root-privileged, attacker-triggered network reconfiguration, which already clears the LPE bar.

### Root cause and the fix

The root cause is a single design decision: **authenticating an XPC peer by its PID.** A PID answers “which process has this number *at this instant*”, and an attacker controls both the instant and the process.

The fix is the standard one:

1. **Use the audit token, not the PID.** Readxpc\_connection\_get\_audit\_token() and pass it askSecGuestAttributeAudit to SecCodeCopyGuestWithAttributes. The audit token is bound to the connection by the kernel and cannot be swapped out by an execve.
2. **Or set a code-signing requirement on the connection** with-\[NSXPCConnection setCodeSigningRequirement:\](macOS 12+) — e.g.anchor apple generic and certificate leaf\[subject.OU\] = "JHBA9UTELB". Foundation then enforces it for the life of the connection.
3. **Never** make a trust decision from processIdentifier /kSecGuestAttributePid. If you see either in a security check, you have this bug.

A one-line audit for defenders: disassemble your helper and grep forprocessIdentifier and kSecGuestAttributePid. Their presence in a shouldAcceptNewConnection: is the smell; the presence of xpc\_connection\_get\_audit\_token / kSecGuestAttributeAudit /setCodeSigningRequirement is the remedy.

### Severity

- **Class:** Local Privilege Escalation (unprivileged user → root actions)
- **Weaknesses:** CWE-287 (Improper Authentication), CWE-367 (TOCTOU race), per Apple **TN3127**
- **Demonstrated:** root-privileged network reconfiguration, reproducible
- **Prerequisite:** the helper must be installed (the app registers it after account login; in the lab it was installed manually for testing)

### Takeaways

- A privileged helper is an **authentication** component first and a functionality component second. If the auth is wrong, the feature set is just a menu of things attackers can do as root.
- **PID-based caller validation is always wrong** on macOS. execve keeps your Mach ports; your PID can wear someone else's signature. Use the audit token.
- “It validates the code signature” is not the same as “it validates the *caller*.” CyberGhost checks a real CyberGhost signature — just not on the process that actually opened the socket.
