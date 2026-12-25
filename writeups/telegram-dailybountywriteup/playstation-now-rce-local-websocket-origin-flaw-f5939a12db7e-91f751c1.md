# PlayStation Now RCE

- **Source URL:** https://masimshahzad.medium.com/playstation-now-rce-local-websocket-origin-flaw-f5939a12db7e
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15059 (id 15059)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a local WebSocket server that skipped Origin checks let any website run code on a PC running PlayStation Now.

A PlayStation Now RCE disclosed in 2020 showed why localhost services must treat browsers as hostile. Researcher parsiya found that PlayStation Now for PC, version 11.0.2, ran a local WebSocket server that accepted connections from any web origin. Any website open in a browser on that machine could send it commands, steer an embedded Electron window to an attacker-controlled page, and execute code on the user’s computer. PlayStation paid a $15,000 bounty.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Missing origin validation on a local WebSocket server, chained with unrestricted navigation and Node.js integration in Electron, leading to remote code execution
- **CWE (analytical mapping, not source-reported):** CWE-1385 (Missing Origin Validation in WebSockets), CWE-94 (Code Injection)
- **CVE:** None (HackerOne lists CVE ID as None); CVSS: Critical (9.6)
- **Bounty:** $15,000

### How the PlayStation Now RCE Worked

PlayStation Now was Sony’s PC app for streaming PlayStation games. Its Qt5 launcher started a WebSocket server on localhost port 1235 and launched an Electron app called AGL, which loaded the PlayStation Now web app and sent JSON commands over that socket.

Three design choices combined into code execution. First, the WebSocket server did not check the Origin header. Browsers do not apply the same-origin policy to WebSockets, so the server must decide which pages may connect. Without it, any website could open the socket while PlayStation Now ran.

Second, AGL accepted a command that set the URL it loaded, with no restriction on that URL. A socket message could point the window anywhere.

Third, AGL ran with Electron’s nodeIntegration enabled. JavaScript on any page loaded inside AGL could call Node.js APIs and start new processes, so ordinary web content gained desktop privileges.

The historical attack logic was short. A user running PlayStation Now visited a malicious website in a normal browser. That site connected to the local socket and sent the navigation command naming an attacker-hosted page. AGL loaded it, and the page’s script ran code on the machine. Closing the window only minimized it to the tray, so the socket often stayed up. The server also listened on all network interfaces, and another command handed URLs, including local file paths, to the operating system.

parsiya reported the issue on May 13, 2020. PlayStation triaged it the same day, awarded the bounty on May 21, 2020, and the report was disclosed on December 4, 2020.

### Business Impact

Drive-by code execution on a gamer’s PC exposes personal files, saved credentials, and signed-in accounts. For Sony, a flaw reachable from any website also carries trust costs.

### Developer Fixes and Defense-in-Depth

Local servers must authenticate their callers. Check the Origin header against an exact allowlist, bind only to loopback, and restrict what commands can make the app load:

from urllib.parse import urlsplit

ALLOWED\_ORIGINS = {"https://psnow.example.com"}

LOOPBACK = {"127.0.0.1", "::1"}

NAV\_HOSTS = {"psnow.example.com"}

def accept\_ws\_client(origin, remote\_ip):

if remote\_ip not in LOOPBACK:

return False

return origin in ALLOWED\_ORIGINS

def navigation\_allowed(url):

u = urlsplit(url)

return u.scheme == "https" and u.hostname in NAV\_HOSTS and u.username is None

Origin checks alone are not enough. Disable nodeIntegration, enable context isolation and sandboxing, block navigation away from trusted origins, and never pass unvalidated URLs or file: paths to shell.openExternal().

### Key Takeaways

1. **WebSockets ignore the same-origin policy:** A localhost WebSocket server must validate Origin itself, or every website becomes a client.
2. **Local does not mean trusted:** Loopback services are reachable from the user’s browser, and from the network if bound to all interfaces.
3. **Electron defaults matter:** nodeIntegration turns any loaded remote page into native code execution.

*Source credit: Original disclosure by parsiya, HackerOne report #873614 (reported May 13, 2020; disclosed Dec 4, 2020). This case is not listed in Awesome-Bugbounty-Writeups; it was found through independent research of public HackerOne disclosures. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: GitLab privilege escalation through custom project templates. Follow @masimshahzad for daily bug bounty breakdowns.
