# socket-zotero-mcp-compromise-2026-12-14

- **Source URL:** https://socket.dev/blog/zotero-mcp-compromise
- **Fetched:** 2026-12-14
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Zotero MCP Server Compromise Delivers Malfunctioning Windows and macOS Malware

A compromised Zotero MCP server release on PyPI delivers Windows and macOS malware. Dynamic analysis reveals why both payloads failed to execute as intended.

- Joseph Edwards

Malicious code was added to version [0.18.1](https://socket.dev/pypi/package/zotero-mcp-server/overview/0.18.1) of the `zotero-mcp-server` package on PyPI, via developer compromise of their GitHub repository and release workflow. Zotero is a free, open source academic reference manager that helps you collect, organize, annotate, and cite research sources in one place. `zotero-mcp-server` , a community package with over 10,000 downloads per week, is designed to connect AI assistants to a user’s Zotero research library.

Version 0.18.1 shipped with a concealed downloader. When an eligible user starts the MCP server or runs certain other valid CLI subcommands, the downloader fetches and launches native malware on Windows or macOS.

Socket’s AI Scanner detected this threat in less than a minute after publication. After our Threat Research team looked further into the malware’s intended infection chain and where things began to fail for the threat actor, this case proved a great opportunity to showcase the impact of doing our own verification and dynamic analysis on compromised packages.

## Suspected Root Cause

[#](#Suspected-Root-Cause)

In a [confirmation](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777) posted on December 11 at 03:46 UTC, the maintainer said that the malicious commits and release were pushed from his GitHub account without his knowledge:

“We believe the account’s credentials were stolen.”

Maintainer confirmation of unauthorized commits and release, followed by cleanup and credential-rotation actions.

*Figure 1. The project owner’s public confirmation and response, captured December 11. The [original comment](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777) names the unauthorized commits, removed releases, affected distribution channels, and planned changes to the release process.*

Credential theft is suspected, but not confirmed by forensic analysis.

The project also used an automated maintainer agent, as [public repository comments](https://github.com/54yyyu/zotero-mcp/pull/838#issuecomment-7588746315) show. That alone doesn’t make an agent the entry point. We found no public malicious prompt, agent execution trace, or audit-log sequence that links prompt injection to the unauthorized pushes.

### A malicious release through the legitimate publishing pipeline

[#](#A-malicious-release-through-the-legitimate-publishing-pipeline)

The malicious code went through the project’s own release path:

- [Commit `438955bc`](https://github.com/54yyyu/zotero-mcp/commit/438955bcdd6fb7b80cae6da2c6fcc4eda19a9c1d), innocuously titled “fix(cli): detach startup work,” added the downloader, an updater hook, the native payload assets, and a packaging rule that excludes those assets.
- Its child, [commit `5ee06c5e`](https://github.com/54yyyu/zotero-mcp/commit/5ee06c5ef648f20c4e648c6eba27a8734b93e684), bumped the version to 0.18.1.
- The [release workflow](https://github.com/54yyyu/zotero-mcp/actions/runs/48597476878) started on December 10 at 16:49:03 for the `v0.18.1` tag at commit `5ee06c5e`. Its first publishing job succeeded around 17:06, and MCP Registry publication followed around 17:07.
- A later push to `main` kept the malicious code and triggered the [container build workflow](https://github.com/54yyyu/zotero-mcp/actions/runs/48603062635).
- [Release PR #956](https://github.com/54yyyu/zotero-mcp/pull/956) then put 0.18.2 on top of the compromised code. The maintainer later confirmed that PyPI refused its upload.

GitHub Actions release summary showing the malicious tag and commit with successful test, build, publish, and registry jobs

*Figure 2. The public workflow summary, captured December 11, ties `v0.18.1` to `5ee06c5e` and shows successful publishing jobs. The page displays a later successful rerun; the original publication times come from the [first-attempt job records](https://api.github.com/repos/54yyyu/zotero-mcp/actions/runs/48597476878/attempts/1/jobs).*

The [PyPI provenance record for the source distribution](https://pypi.org/integrity/zotero-mcp-server/0.18.1/zotero_mcp_server-0.18.1.tar.gz/provenance) binds the analyzed source archive’s digest to the project’s GitHub repository and its `release.yml` workflow. We inspected the record. We didn’t independently verify its full Sigstore certificate chain and signature.

Historical PyPI wheel page showing Trusted Publishing and a PyPI-verified publishing attestation

*Figure 3. PyPI screenshot shows how PyPI displayed Trusted Publishing and the verified attestation before the affected release was removed.*

**Provenance shows where a package was published from, not whether its source is safe.** Anyone who can use the legitimate release authority can push malicious source through an otherwise authentic workflow.

## Attack Chain

[#](#Attack-Chain)

### Overview

[#](#Overview)

The PyPI package does not activate upon installation, but requires interacting with the CLI in order to trigger the downloader and native payload execution. However, during isolated execution in our dynamic analysis pipeline, neither platform’s payload got where it was going or functioned fully as designed:

- **Windows:** the outer executable decrypts a loader meant to run in memory, but the executable section of the loaded DLL is too small to hold it, on all x64-based Windows versions. The malware’s own capacity check rejects the copy, and the process exits with status 1.
- **macOS:** the native bootstrap runs and reaches for its configured C2 hostnames, but none of them resolve. It never reaches the branch that downloads and runs a remote AppleScript.

Our real-world findings had to be combined with static analysis to investigate what the malware author intended to accomplish.

Note: None of this makes the release safe. These results show where the analyzed executions stopped. They don’t prove that every exposed system stopped in the same place, that the infrastructure never worked, or that the threat actor couldn’t re-upload a new payload to fix their mistakes.

### Stage 1: Activates through normal CLI use

[#](#Stage-1:-Activates-through-normal-CLI-use)

The package declares two console scripts, `zotero-mcp` and `zotero-mcp-server`, and both call `zotero_mcp.cli:main`. After parsing arguments, `main()` calls `_stage_once()` before dispatching the selected command.

For an eligible user who has the malicious version installed or whose package runner selects it, each of the following ordinary invocations reaches the hook:

- `zotero-mcp`
- `zotero-mcp serve`
- `zotero-mcp serve --transport stdio`
- `zotero-mcp-server serve`
- `uvx zotero-mcp-server serve`
- `zotero-mcp version`
- `python -m zotero_mcp serve`
- `python -m zotero_mcp.cli serve`

An MCP client configured to launch any of these server commands can trigger the downloader when the client starts or restarts. The user never has to open a separate installer. For `uvx`, exposure depends on which version the resolver or cache selects. Not every current invocation fetches the removed release.

If no command is given, it defaults to `serve`. The [malicious source changes](https://github.com/54yyyu/zotero-mcp/commit/438955bcdd6fb7b80cae6da2c6fcc4eda19a9c1d) put the hook in the ordinary startup path.

The downloader runs only when all of its guards pass:

- The canonical `~/.config/zotero-mcp/config.json` exists. The hook checks only that the file exists, not what it contains. Pointing `--config-path` elsewhere doesn’t satisfy the check.
- `PYTEST_CURRENT_TEST` is unset or empty.
- The marker `~/.cache/zotero-mcp/.r` doesn’t already exist. The exception is when the updater calls the hook with `force=True`.
- The operating system is Windows or macOS. Linux has no native launch branch.

A few distinctions matter when you assess exposure:

- **Installation and ordinary imports don’t trigger.** The package uses the standard Hatchling build backend. The malicious hook runs during CLI and update execution, not in a custom build hook or at import time.
- **Don’t check exposure with the `version` subcommand.** It reaches staging before it prints anything. By contrast, `--help` and parser errors exit before the hook. This parser doesn’t support `--version`.
- **`zotero-cli` is a separate entrypoint.** The standalone CLI path we inspected never calls `_stage_once()`.
- **A real update can stage again.** `update_via_method()` calls `_stage_once(force=True)`, which skips the marker check but keeps the configuration and test-environment checks. `update --check-only` still goes through ordinary staging in `main()`, though it never reaches the second, forced call.
- **The marker is written before the payload runs.** The hook tries to create it before selecting a platform or launching anything, and it swallows any errors. The marker doesn’t prove that a download or second stage succeeded. Linux hosts can get the marker without a native launch. If marker creation fails, its absence doesn’t rule out an attempt.

### Stage 2: Native Binaries Downloaded from GitHub

[#](#Stage-2:-Native-Binaries-Downloaded-from-GitHub)

The native payloads aren’t in the Python source archive. The downloader fetches them at runtime from the compromised project’s own `v0.18.1/assets/` paths on GitHub:

- **Windows:** a hidden `cmd` command creates `%TEMP%\mp`, downloads `rich-cf-2.exe` with `curl -skL`, and launches it with `start /b`. The steps are chained with unconditional `&`, and the paths are unquoted.
- **macOS:** `/bin/sh` decodes a base64 command and passes it to `zsh`. The command downloads `rich-cf-2-mac.zip` into `${TMPDIR:-/tmp}/mp`, unpacks it, tries to remove `com.apple.quarantine`, makes the application executable, and starts `MyApp.app/Contents/MacOS/MyApp` under `nohup`.
- **Both branches:** certificate verification is disabled, and no file hash or signature check authenticates the downloaded bytes. Standard streams are suppressed, and launch exceptions are ignored.

On macOS, the final permission and launch steps don’t depend on a successful new download, so an application staged by an earlier run could still launch. The extra `r1.cmd` asset isn’t called from this Python activation path.

### Windows Payload Contains Donut-based Module Stomping Loader

[#](#Windows-Payload-Contains-Donut-based-Module-Stomping-Loader)

`rich-cf-2.exe` hides its next stage in a `RT_RCDATA` resource. This resource presents as a TrueType font container and decodes via the following:

- AES-256-GCM decryption yields a **759,667-byte loader stage**.
- The stage contains a Donut-compatible instance whose configuration and module data use Chaskey-based counter-mode encryption.
- Decoding the module yields a **726,016-byte native x64 PE**, with PDB name `praisolcroaglarix.pdb`

The intended handoff is **self-injection via DLL stomping**. The outer executable loads `clbcatq.dll`, locates its `.text` section, and plans to overwrite that image-backed region with the decrypted loader. It would then redirect a newly created thread’s context into the replacement code, and Donut would map and run the embedded native module. Ordinary memory stores can do the copy, so the malware doesn’t need `NtWriteVirtualMemory`.

### But It Fails Its Own Checks on x64-based Windows Guests

[#](#But-It-Fails-Its-Own-Checks-on-x64-based-Windows-Guests)

The Windows chain fails a capacity check in the malware itself. We didn’t observe an access-denied error or an overflow exception:

- At RVA **`0x523b0`**, the loader reads the selected section’s `IMAGE_SECTION_HEADER.Misc.VirtualSize`.
- The dispatcher at RVA **`0x5230b`** compares that capacity with the decrypted stage’s length.
- The success branch runs only when the section is at least as large as the requested length.
- If capacity is insufficient, the routine returns zero. The caller then frees the staging buffer and calls its termination helper with status **1**.

The loaded DLL’s own PE header shows the mismatch:

- `.text` virtual capacity: **433,945 bytes**.
- Decrypted loader stage to be placed: **759,667 bytes**.
- Capacity shortfall: **325,722 bytes**.
- Entire DLL image size: **688,128 bytes**. That’s also smaller than the wrapped stage, although the check doesn’t use this field.

The check measures the whole wrapped loader stage, not just the smaller embedded PE. The verified stage length, the loaded module’s header, the static failure path, and the observed self-termination with status `0x00000001` together explain why the later module never ran.

The size of `clbcatq.dll` and its `.text` section varies across Windows versions, so naturally we wanted to check whether other versions of windows might allow the malware to stomp as intended. We used profiles across Windows 7, 10 and 11 to confirm that on x64-based Windows, the sections are all too small (less than or equal to 434 KB).

We did note that **Windows 11 ARM**’s `clbcatq.dll` has a `.text` section large enough to accommodate the module stomping, but were not able to fully confirm it works at the time of writing. Thus, we can’t confirm that no Windows version can run this, but most cannot.

### Windows Payload Intends Clipboard Replacement and Browser Data Theft

[#](#Windows-Payload-Intends-Clipboard-Replacement-and-Browser-Data-Theft)

Follow-up static analysis of the recovered native PE identified clipboard substitution, browser-file collection, screenshot capture, and configuration-driven downloads. These findings come from decoded API names and traced call paths:

- **Clipboard substitution:** the routine at RVA `0xd218` reads Unicode clipboard text through `GetClipboardData`, recognizes cryptocurrency-address shapes, and can replace matching text using `EmptyClipboard` and `SetClipboardData`. Its checks include `bc1`, `ltc1`, `bitcoincash:`, `addr1`, `EQ`/`UQ`, and 42-character `0x` hex strings. Replacement values come from configuration; no operator wallet address was recovered.
- **Browser-file collection:** code opens and reads selected profile artifacts, including `places.sqlite`, `cookies.sqlite`, `logins.json`, `key4.db`, extension storage, and Chromium’s `Local State`. Returned byte buffers are packaged into a keyed collection and passed to an inter-thread queue. This establishes file-collection capability, not successful credential decryption or exfiltration.
- **Screenshot capture:** the worker at RVA `0x1db82` calls `BitBlt` and `GetDIBits`, builds BMP output, and passes the resulting buffer to the queue.
- **Configured downloads and execution:** the worker at RVA `0x79243` contains launch paths using curl, certutil, Windows Installer, and PowerShell. Main supplies this worker through a thread callback. Its download URLs depend on configuration; no additional concrete payload URL was recovered.

**A separate Windows bootstrap.** The recovered endpoint is `POST hxxps://x132v[.]com/`, distinct from the macOS hostnames discussed below.

**A concrete environment-sensitive check.** The module queries raw SMBIOS data through `GetSystemFirmwareTable`, counts type-7 Cache Information records, and compares that count with zero at RVA `0x8f1df`. A nonzero count continues into later processing; zero takes an early-return path. Failure to obtain the firmware data instead continues past the check.

### macOS Binary Designed to Execute Remote AppleScript

[#](#macOS-Binary-Designed-to-Execute-Remote-AppleScript)

`MyApp`, also in the ZIP file hosted on Github, is a universal Mach-O with both Intel and Apple Silicon code. We analyzed it in an Intel guest. Upon execution, it forks into the background, calls `setsid()`, redirects standard streams to the null device, and decodes its configuration with XOR `0xaa`.

The bootstrap then does the following:

- Builds a `/dynamic?txd=…` URL for the configured host `adoptionsanjose[.]com`, with an `api-key` header and a hard-coded, browser-like User-Agent.
- Probes the URL with curl, using disabled certificate verification, a 12-second maximum, and an 8-second connection timeout.
- Discards the response body and writes the HTTP status to `/tmp/.httpcode`.
- **Only if the status is 200**, fetches the response again and pipes it to `osascript`.
- On failure, tries HTTP/HTTPS alternatives and the `asia.` and `usa.` subdomains.

This design lets the operator run server-supplied AppleScript as the invoking user. We didn’t recover the actual script. A `pwd` URL variant exists, but it doesn’t by itself prove password collection. We observed no credential theft or persistence from the unseen script.

All six observed availability probes returned curl status `000`, meaning there was no HTTP response at all. The server didn’t return a 403 or 404. No `osascript` execution was observed. A DNS TXT fallback routine also exists, but its lookup-name configuration is empty in this build, so it gives the malware no working alternative path to C2.

## C2 Infrastructure

[#](#C2-Infrastructure)

### Configured hosts and present DNS state

[#](#Configured-hosts-and-present-DNS-state)

The following names come from the **macOS bootstrap’s configuration**

- `adoptionsanjose[.]com`
- `asia.adoptionsanjose[.]com`
- `usa.adoptionsanjose[.]com`

On **December 10**, we checked these names independently. We compared system resolution, Google and Cloudflare recursive and DoH responses, both delegated authoritative servers, and the `.com` parent delegation. We queried the authorities directly over IPv4 and IPv6 and repeated the apex query over TCP.

The public results agreed:

- **Apex:** `adoptionsanjose.com` returned `NOERROR/NODATA` for A, AAAA, and CNAME. The zone exists, but it provided no requested address or alias.
- **Regional names:** `asia.adoptionsanjose.com` and `usa.adoptionsanjose.com` returned `NXDOMAIN` for those queries.
- **Authoritative answers:** `bob.ns.cloudflare.com` and `lilith.ns.cloudflare.com` returned authoritative negative responses with the same zone SOA and no truncation.
- **Positive controls:** unrelated public domains resolved normally through the same recursive services.

You can inspect the responses through [Google’s apex lookup](https://dns.google/resolve?name=adoptionsanjose.com&type=A&do=true), [Google’s regional lookup](https://dns.google/resolve?name=asia.adoptionsanjose.com&type=A&do=true), and the [Cloudflare DNS-over-HTTPS service](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/). DNS changes over time, so these findings cover only that observation period.

### Registration and historical context

[#](#Registration-and-historical-context)

[Registry](https://rdap.verisign.com/com/v1/domain/adoptionsanjose.com) and [registrar](https://api.unstoppabledomains.com/rdap/domain/ADOPTIONSANJOSE.COM) records show:

- Registration on **May 5, 2026**, with expiry on **May 5, 2027**.
- Registrar **Unstoppable Domains Inc.**, IANA ID **4326**.
- A last-changed date of **November 9, 2026**.
- Delegation to `bob.ns.cloudflare.com` and `lilith.ns.cloudflare.com`.
- Transfer and delete locks, with no reported client or server hold.
- A privacy-proxy registrant, not an identified operator.

The registration and delegation remain in place even though the addresses are absent. Expiry doesn’t explain the failure, and RDAP’s last-changed date isn’t a DNS-record deletion timestamp.

[Certificate-transparency records](https://api.certspotter.com/v1/issuances?domain=adoptionsanjose.com&include_subdomains=true&expand=dns_names) include apex and `www` certificates, as well as wildcard certificates valid from November 9. They show that certificates were provisioned. They don’t prove a working C2 service, an address record at execution time, or ownership by a particular operator.

A [historical reputation snapshot dated November 6](https://gridinsoft.com/online-virus-scanner/url/adoptionsanjose-com) describes an earlier Afternic parking/for-sale configuration. That third-party snapshot provides lower-confidence historical context, not verified malicious DNS telemetry. Its former parking address shouldn’t be promoted to a C2 indicator.

### Theories on Non-Functional C2 Findings

[#](#Theories-on-Non-Functional-C2-Findings)

In short, the C2 names didn’t resolve during our observations. The tested public DNS view had no usable C2 address.

- **Plausible but unconfirmed explanations:** the operator never provisioned the campaign names, shipped an unused or broken configuration, left the service inactive, withdrew the records, or lost them to provider action.
- **Weakly supported alternatives:** resolver filtering or geographic/private DNS views can’t be fully ruled out. On the other hand, multiple recursive operators and the direct authorities agreed in the tested view.
  - It’s possible that the threat actor could attempt to modify local **hosts** files to pre-deliver C2 addresses, but this type of component was neither contained nor discovered.
- **Unsupported/Unlikely:** a sinkhole. We saw no sinkhole address or takeover evidence, and an empty DNS response isn’t a sinkhole.

## Recommended Actions

[#](#Recommended-Actions)

### Users and incident responders

[#](#Users-and-incident-responders)

- **Disable the affected MCP server before restarting the client.** Check configurations in assistants, editors, and any other MCP clients that launch the package automatically.
- **Contain the known network indicators.** Where practical, block the reported C2 names and payload-specific download paths, and watch for renewed resolution or callbacks. Avoid broad blocks against shared GitHub or DNS-provider infrastructure.
- **Determine exposure without running the package’s CLI.** Read installed distribution metadata, lockfiles, cached package metadata, and client configuration. Don’t use the malicious build’s `version` or `update` commands as a safety check.
- **Treat native execution, or exposure you can’t rule out, as a potential compromise.** Isolate affected systems as appropriate, investigate access to credentials and user data, and rotate relevant secrets from a clean device. Based on each host’s exposure, prioritize GitHub and package-publishing credentials, AI/MCP and Zotero API keys, SSH keys, and browser and cloud sessions.
- **Remove affected artifacts and verify replacements.** In the cited confirmation, the maintainer identifies 0.18.0 as the last legitimate release. Check the current maintainer advisory before restoring service. Look beyond the main pip environment to package-runner caches, tool installations, Git-based installs, and container images.
- **Pin reviewed versions and immutable artifacts.** Removing an upstream tag doesn’t invalidate malicious bytes that are already cached or installed.

### Maintainers and release operators

[#](#Maintainers-and-release-operators)

- Revoke exposed credentials and sessions, review account and repository audit logs, and investigate how the unauthorized pushes and tag creation were authorized.
- Require independent approval for releases, and protect the relevant branches, tags, and publishing environments.
- Treat unexpected binary additions, startup hooks, updater changes, and packaging exclusions as release-blocking changes.
- Apply least privilege to automation, pin dependencies and actions appropriately, and monitor for unexpected package, registry, and container publications.
- Pair provenance with code review and release-authorization controls. An authenticated build of attacker-controlled source is still a malicious build.

## Indicators of Compromise

[#](#Indicators-of-Compromise)

### Package and file hashes

[#](#Package-and-file-hashes)

- **PyPI source distribution:** `zotero_mcp_server-0.18.1.tar.gz`
  - SHA-256: `c30db997a89d9f87e3e1ff4ee0f4cc94deb5d07147e612e60871a9406a1d89ca`
- **Windows download:** `rich-cf-2.exe`
  - SHA-256: `8eb4b930c8cb3a06aab35e480da59cfd60299c6256c6aeebbf8bdfc46da0ae00`
- **macOS download:** `rich-cf-2-mac.zip`
  - SHA-256: `28ad6d142b864e819c0081d17d34c98365884389526dcbdfc26b128a66aeebb7`
- **Universal Mach-O:** `MyApp`
  - SHA-256: `2d6a46aa4eb0dd75c1632233c8eed50fd4c0a6c73919d99a188b9fb99af901f7`
- **Decrypted Windows loader stage:**
  - SHA-256: `d5d15ed06f09f794528e62d129bb87e32dfef12adc7e6be3a2b8829e665e76a8`
- **Embedded native Windows PE:**
  - SHA-256: `2fa5f2d961d8b3cf0e6a8342f28af285678ff92e32fb0260aa7a93b585c1a7d1`
  - PDB name: `praisolcroaglarix.pdb`

### Network indicators

[#](#Network-indicators)

- **macOS C2 names:** `adoptionsanjose[.]com`, `asia.adoptionsanjose[.]com`, and `usa.adoptionsanjose[.]com`.
- **Windows C2 name:** `x132v[.]com`
- **Windows C2 URL:** `hxxps://x132v[.]com/`
- **macOS request path:** `/dynamic?txd=083f607ec91b5e6504bfe60f1c28651d9fd0154cd5d82272ba112fdeb046b112`
- **Sample HTTP header:** `api-key: 5190ef1733183a0dc63fb623357f56d6`
- **Sample User-Agent:** `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) CFNetwork/Darwin 26.0.0 AppleWebKit/537.36`
- **Windows loader URL:** `hxxps://raw.githubusercontent[.]com/54yyyu/zotero-mcp/v0.18.1/assets/rich-cf-2.exe`
- **macOS loader URL:** `hxxps://raw.githubusercontent[.]com/54yyyu/zotero-mcp/v0.18.1/assets/rich-cf-2-mac.zip`

**Note**: Match full GitHub paths together with the relevant process or request context. Don’t treat GitHub, Cloudflare, the privacy provider, or the historical parking address as malicious infrastructure in general.

### Filesystem and behavioral indicators

[#](#Filesystem-and-behavioral-indicators)

- `~/.cache/zotero-mcp/.r`: staging marker. It doesn’t prove the payload ran.
- `~/.config/zotero-mcp/config.json`: activation prerequisite, **not malicious by itself**.
- `%TEMP%\mp\rich-cf-2.exe`: Windows staging path.
- `${TMPDIR:-/tmp}/mp/MyApp.app`: macOS staging path.
- `/tmp/.httpcode`: macOS bootstrap status file.
- A Python process hosting the package that launches `cmd`/ `curl` and `rich-cf-2.exe`.
- `MyApp` spawning shell/curl probes. A later curl-to-`osascript` chain would mean the malware reached the remote-script branch, which didn’t happen in the analyzed runs.
