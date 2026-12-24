# GitHub Desktop RCE

- **Source URL:** https://masimshahzad.medium.com/github-desktop-rce-custom-uri-scheme-on-macos-6ba475c5b6d2
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15058 (id 15058)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a repository deep link and Electron’s shell.openExternal() turned a cloned macOS app bundle into remote code execution.

A GitHub Desktop RCE disclosed in 2018 showed how quickly a desktop convenience feature can cross into code execution. While testing GitHub targets around the H1–702 live-hacking event, researcher 0xacb audited the x-github-client:// custom URI scheme on macOS. Chaining an unvalidated filepath parameter with Electron's shell.openExternal() let a crafted link launch a macOS application bundle straight out of a cloned repository without triggering a Gatekeeper warning.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Custom URI scheme path traversal and unsafe external file launch leading to RCE
- **CWE (analytical mapping, not source-reported):** CWE-22 (Path Traversal), CWE-78 (OS Command Injection)
- **CVE / CVSS:** Not reported in source
- **Bounty:** Awarded (amount not publicly disclosed; HackerOne #397045; plus H1–702 bonus coupon)

### How the GitHub Desktop RCE Worked

GitHub Desktop registers x-github-client:// so browsers can trigger actions like openRepo, which clones or opens a repository and reveals a file specified by filepath. Testing traversal sequences in filepath showed that the client failed to confine the resolved path inside the repository root, allowing links to reach arbitrary macOS applications such as Calculator.

The root cause sat in Electron’s main process. When the resolved target was a directory, GitHub Desktop called openDirectorySafe(), which on macOS converted the path into a file:/// URL and passed it to shell.openExternal(). Because a macOS .app bundle is a directory, passing it to shell.openExternal() instructs macOS to execute the application rather than browse a folder.

Files cloned through Git also lack the browser Gatekeeper quarantine flag. If a victim had already cloned an attacker’s repository containing a malicious .app bundle and trusted GitHub Desktop links, one click executed code immediately. Otherwise, approving the clone prompt launched the payload right after cloning.

0xacb reported the flaw on August 19, 2018. GitHub triaged it the next day and shipped a fix in GitHub Desktop v1.3.4 on August 25, 2018.

### Business Impact

Developer machines hold SSH keys, cloud credentials, and private source code. One-click code execution from a README or web page compromises the victim’s macOS session and downstream production access.

### Developer Fixes and Defense-in-Depth

Never pass user-controlled paths to shell.openExternal(). Canonicalize paths inside the repository root, block bundle extensions, and reveal files in Finder instead of executing them:

import os

from pathlib import Path

BLOCKED = {".app", ".command", ".workflow", ".action", ".pkg"}

def safe\_reveal\_path(repo\_root: str, rel\_path: str) -> Path:

root = Path(os.path.realpath(repo\_root))

target = Path(os.path.realpath(root / rel\_path))

if target != root and root not in target.parents:

raise ValueError("Path escapes repository root")

for part in \[target, \*target.relative\_to(root).parents\]:

if part.suffix.lower() in BLOCKED:

raise ValueError("Executable bundle paths are blocked")

return target

Restrict shell.openExternal() to an explicit https: allowlist, prompt before acting on external deep links, and treat cloned repositories as untrusted input.

### Key Takeaways

1. **Directories can be executables on macOS:** Treating stats.isDirectory() as safe ignores .app bundles that launch via file://.
2. **Git skips browser quarantine flags:** Cloned files do not inherit Gatekeeper download warnings.
3. **Lock down shell.openExternal():** Allow only https:// URLs and use non-executing reveal APIs for local paths.

*Source credit: Original disclosure by 0xacb, GitHub Desktop RCE (OSX) (Dec 4, 2018; HackerOne #397045); discovered via Awesome-Bugbounty-Writeups. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Facebook OAuth CSRF in the IoT device login flow. Follow @masimshahzad for daily bug bounty breakdowns.
