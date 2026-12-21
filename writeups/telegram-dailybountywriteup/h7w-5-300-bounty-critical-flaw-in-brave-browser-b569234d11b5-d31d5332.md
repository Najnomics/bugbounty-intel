# $5,300 Bounty

- **Source URL:** https://medium.com/h7w/5-300-bounty-critical-flaw-in-brave-browser-b569234d11b5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905082856/https://medium.com/h7w/5-300-bounty-critical-flaw-in-brave-browser-b569234d11b5
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10011 (id 10011)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $5,300 Bounty: Critical Flaw in Brave Browser

## Subtitle: How a JavaScript Exploit Compromised Browser Security in 2016

**Introduction**


In December 2016, security researcher Masato Kinugawa uncovered a severe vulnerability in Brave Browser (version 0.12.11) that allowed attackers to send arbitrary Inter-Process Communication (IPC) messages. By exploiting this flaw, attackers could manipulate browser settings, perform Universal Cross-Site Scripting (UXSS), and even spoof the address bar. This article delves into the technical details of the vulnerability, its implications, and the lessons it offers for browser security.

**The Vulnerability: Overriding Function.prototype.apply**


The vulnerability stemmed from Brave Browser’s JavaScript environment, which permitted user-controlled scripts to overwrite internal JavaScript code. Specifically, attackers could override the Function.prototype.apply method, a core JavaScript function, to hijack IPC communications between the browser’s renderer and main processes.

Here’s how it worked:

- Core Issue: In Brave’s ipc\_utils.js, the ipcRenderer.emit function used EventEmitter.prototype.emit.apply(ipcRenderer, arguments) to emit events. This implementation exposed the apply method to manipulation.
