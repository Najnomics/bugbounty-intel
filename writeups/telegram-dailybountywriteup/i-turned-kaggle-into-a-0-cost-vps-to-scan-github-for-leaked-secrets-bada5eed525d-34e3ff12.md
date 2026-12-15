# I Turned Kaggle into a 0 Cost VPS to Scan GitHub for Leaked Secrets

- **Source URL:** https://icecream23.medium.com/i-turned-kaggle-into-a-0-cost-vps-to-scan-github-for-leaked-secrets-bada5eed525d
- **Fetched from:** https://icecream23.medium.com/feed
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15049 (id 15049)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
#### Your HEAD Is Clean. Your History Isn’t: Inside GitHub-Batman

*A look at a single-file Python tool that audits a Git repository’s entire history for leaked secrets, and at how its pieces fit together.*

***A note on sources.*** *I was asked to ground this post in the codebase and its CLAUDE.md. The folder has no CLAUDE.md (not at the top level, not in a hidden directory). The documentation that does exist is README.md, USER\_MANUAL.md and agents/github-batman.md. Everything below comes from those three files plus the code itself, and I read the code first whenever they differed. The places where they disagree are collected at the end, under "Where the docs and the code disagree."*

### The commit you deleted is still there

Picture a routine mistake. A developer commits a .env file with a cloud key in it. A minute later they notice, delete the file, and push again. Maybe they even force-push over the bad commit.

Now run a secret scanner over the working tree. It reports nothing, because nothing is there.

The key has not gone anywhere. The commit that added the file is reachable from the branch history. If the developer amended or reset instead, the old commit may live on in the reflog or as a dangling object in their local clone. If they force-pushed on GitHub, the overwritten commit can still be fetched by its SHA until GitHub garbage-collects it. Anyone who cloned the repository in the meantime has the key regardless.

GitHub-Batman is built for exactly this gap. You point it at a repository and it reports what the repository exposes across its **full history**, not just its current tree: leaked secrets, sensitive data, commits that no branch reaches any more, and the domains the code references. It is meant for authorized security reviews, and it never uses a discovered credential against any live system.

The rest of this post explains what it does, how a scan runs from start to finish, how the code is organized, and where it plugs into other tools.

*Figure 1. Where a deleted secret can still live, and which scan pass finds it.*

**What to take away:** Deleting a file from HEAD removes one of five hiding places. Each of the other four needs its own pass, and the pass decides the status the report assigns.

### What it does

The README groups the output into four categories:

- **Leaked secrets:** cloud and API keys, tokens, private keys, database URLs, JWTs, generic hard-coded credentials.
- **Sensitive data:** lists of e-mail addresses, payment card numbers, internal URLs and IPs, credential and config files.
- **Recoverable history:** files deleted from HEAD but still in history, unreachable and dangling commits, reflog-only commits, and commits that were force-pushed over or sat on deleted branches.
- **Domains:** every domain and subdomain referenced in added lines across all history, with an optional DNS check for dead domains and dangling-CNAME takeover candidates.

You can drive it three ways, and they all run the same scanner. There is a command-line tool (github\_batman.py), a local browser UI (batman\_web.py plus a web/ folder), and a Claude Code subagent definition (agents/github-batman.md). The scanner is a single Python file that uses only the standard library and needs only git.

The simplest run looks like this:

export GITHUB\_TOKEN=...     # optional, but needed for private repos and force-push recovery

python3 github\_batman.py owner/name --authorized-by "I own this repo"

The --authorized-by text is recorded at the top of the report. If you leave it out, the report says the authorization is unconfirmed and states the assumption (the string is built in main()). A scan writes a folder named batman-report-\<name>-\<timestamp>/ containing report.md, reproduce.md, and findings.json, plus findings.sarif if you ask for it.

The web UI’s **Run demo scan** button scans a synthetic repository of fake secrets, which makes it a safe way to see a full run. This is the Overview tab afterwards:

*Screenshot 1. The web UI after the built-in demo scan: live log on top, severity counts and status breakdown below.*

**What to take away:** The log shows the passes in order, and the summary ends in a status breakdown (current tree, history only, unreachable/deleted commit only), not just a severity count.

### What a finding carries

Every finding is a Finding dataclass with the same fields the reports show: type, location, status, evidence, confidence, remediation. Here is the shape of one entry in findings.json, as built by to\_json(). The field names and the two explanatory strings are from the code; the values are illustrative:

```
{
  "fingerprint": "3f9a1c07be",
  "rule": "github-token",
  "type": "GitHub token",
  "category": "secret",
  "severity": "critical",
  "confidence": "high",
  "confidence_reason": "checksum verified offline",
  "status": "history only",
  "status_detail": "not in the current tree; recoverable from reachable commits (anyone with a clone/fork can read it)",
  "evidence": "GITHUB_TOKEN = ghp_…k3Z (40 chars)",
  "occurrence_count": 2,
  "occurrences": [
    { "path": "deploy/.env", "line": 4, "commit": "<40-hex sha>", "author": "...", "date": "...", "source": "reachable", "op": "" }
  ]
}
```
Notice that the evidence is a four-character prefix and a three-character suffix. redact() in the code does exactly that for values of 20 characters or more, and shows nothing of values shorter than 12. The fingerprint is the first ten hex characters of a SHA-256 over the rule id and the value, so a finding can be tracked and suppressed without the value ever being stored.

*Screenshot 2. One finding card, expanded. The evidence is redacted to a prefix and suffix, and the card carries its own reproduction steps.*

**What to take away:** Each finding states what it is, where it was, whether it is still readable, how sure the tool is, and what to do next, without printing the secret itself.

### How a scan runs, end to end

main() in github\_batman.py is a straight pipeline. The diagram shows the control flow; the numbered walk-through below explains each stage in terms of what it hands to the next.

*Figure 2. The scan pipeline in main(), from target to exit code.*

**What to take away:** A scan is a fixed sequence of passes. Two branches depend on the target: unreachable-object scanning is local-only, and GitHub recovery runs only when a GitHub remote is known.

**1. Resolve the target.** parse\_target() decides between a local directory, a GitHub URL or owner/name form, or any other git URL. A remote target is mirror-cloned into a temp directory named batman- plus eight random characters. A local target is scanned in place. The scanner never fetches into your clone and never uses git fsck --lost-found, which would write into it.

Every git call goes through a small wrapper class whose base command line switches off the ways a hostile repository could run code during a scan:

BASE = \["git", "-c", "core.fsmonitor=false", "-c", "core.hooksPath=/dev/null", "-c", "protocol.ext.allow=never",

"-c", "core.quotepath=false", "-c", "core.pager=cat", "-c", "diff.external=", "-c", "log.showSignature=false"\]

**2. Take inventory.** inventory\_scan() records branches, tags, PR refs, whether a stash exists, the reflog entries, whether the clone is shallow, and whether the repository uses submodules or Git LFS. It also lists every path in HEAD with git ls-tree -r -z. The -z matters: without it, git quotes unusual file names and a current secret would be mislabeled "history only." The inventory is what later lets the report say what it could not check.

**3. Stream the reachable history.** This is the core pass. scan\_reachable() runs one command and parses its output as it arrives:

args = \["log", "-p", "-U0", "--no-color", "--no-ext-diff", "--no-textconv", "--no-renames", "--abbrev=40",

"--format=" + fmt, f"--exclude={LOST\_NS}/\*", "--all"\]

-U0 removes context lines, so the diff contains only changes. scan\_stream() is a small state machine over that text. A marker line (@@BATMAN-COMMIT@@, with fields separated by \x1f) starts a commit; diff --git starts a file; the index old..new line records blob ids; new file mode and deleted file mode set the file's status; each @@ hunk header resets the line counter. Only lines beginning with + are collected. That means a secret is judged where it was *introduced*, in every commit on every ref, and the deleted copy in a later commit is irrelevant.

When a file finishes, two things happen. note\_path() checks the file name against the sensitive-file rules (.env, \*.pem, id\_rsa, \*.tfstate and others). For deleted or added files it reads the blob with git cat-file -p, so it can tell a real private key from a public certificate, or an .env full of placeholders from one holding real values. Then scan\_lines() runs the content rules over the added lines.

**4. Look for unreachable objects (local targets only).** scan\_unreachable() runs git fsck --unreachable --no-reflogs, collects unreachable commits and blobs, and scans the commits with git log -p --no-walk=unsorted --stdin. Blobs are read through a single git cat-file --batch process, capped at 5,000 blobs, skipping anything over 1 MB or binary. Commits are labeled reflog if the reflog still points at them and unreachable otherwise. A mirror clone of a remote has no reflog and no dangling objects, so main() skips this pass for remote targets.

**5. Recover rewritten history from GitHub.** If a GitHub remote is known and --no-recover was not given, recover\_github\_history() asks GitHub which commits used to be reachable. This is covered in its own section below.

**6. Finalize.** Scanner.finalize() merges findings that are the same secret matched by different rules, pairs AWS key ids with secret keys, derives each finding's status, and then clears the in-memory secret value (f.probe = ""). finalize\_domains() then builds the domain table.

**7. Filter, report, gate.** Suppressions from an external config are applied, the --min-severity filter runs, external scanners run if requested, and the report builders write their files. The exit code is 0 when no active finding reaches --fail-on (default high), 1 when one does, and 2 when the scan could not run. A SIGTERM handler turns a kill into exit 130 so the finally block can delete the temp clone.

### The detection engine

### Rules, and why order matters

Detection is a list of Rule dataclasses built with a tiny helper R(...). --list-rules prints 45 rows: 38 regex rules, 6 file-name rules and one aggregate e-mail rule. Of the 38, 33 are "regular" provider patterns, three are keyword heuristics, one handles PEM private keys and one is the generic high-entropy rule. Here is a provider rule:

```
R("github-token", "GitHub token", r"\b(gh[pousr]_[A-Za-z0-9]{36})\b", "critical", "high", group=1, needles=("gh",),
  validator=gh_checksum_ok, fix="Revoke the token at github.com/settings/tokens ...")
```
Two fields do most of the work. needles is a cheap substring test run on the lowercased line before the regex, so most rules cost almost nothing on most lines. validator is an offline check. For GitHub tokens it recomputes the checksum that the token format embeds:

def gh\_checksum\_ok(token):

body = token.split("\_", 1)\[1\]

rand, chk = body\[:30\], body\[30:\]

ok = b62(zlib.crc32(rand.encode())).rjust(6, "0") == chk

return ok, "checksum verified offline" if ok else "checksum mismatch (likely fake/example)"

A token that fails this check is dropped and counted as filtered. Other validators decode a JWT header, run the Luhn check and issuer-prefix test for card numbers, and check that an IP octet is at most 255. This is how the tool earns “high” confidence without ever contacting the issuer.

### From a regex match to a finding

A match has to survive several gates before it becomes a finding, and every rejection is recorded with a reason that appears later in the report’s “Filtered” section.

*Figure 3. How a regex match becomes a finding, or a counted false positive.*

**What to take away:** Most of the engine is rejection logic. Every discarded match is counted with a reason, which is what makes the report’s Filtered section possible.

Some details worth knowing from \_evaluate() and scan\_lines():

- **Placeholders** such as your\_api\_key\_here, changeme, ${VAR}, \<TOKEN> and known documentation keys like AWS's AKIAIOSFODNN7EXAMPLE are filtered by regex and a small known-examples set.
- **Heuristic rules get extra scrutiny.** Values that look like code references (process.env...), snake\_case identifiers, hashes, UUIDs, or alphabet constants are rejected. The pure entropy rule needs at least 4.3 bits per character for values under 40 characters and 4.5 above.
- **Path context shifts confidence.** Files under test, docs or examples paths, or named like templates, lose a confidence level. An .env file used by tests is the deliberate exception, because the code's own comment says such files usually hold real credentials.
- **Severity moves with confidence.** Low confidence lowers severity one level. A keyword-named assignment whose name suggests power (ADMIN, ROOT, DEPLOY, SERVICE\_ROLE, PAT, and similar) raises it one level, capped at high. An AWS key id found in the same file or commit as an AWS secret key becomes critical.
- **Hidden secrets get a second look.** Long base64 runs are decoded, and if the result is printable text containing words like key, token or -----begin, the decoded lines are rescanned. The fixture repository includes a token hidden this way in a Kubernetes-style secret.
- **One secret, one finding.** When several rules match the same span, provider rules beat keyword rules, which beat entropy. Later, \_merge\_same\_secret() collapses the same value found by different rules in different places, keeping the other fingerprints as aliases so an old suppression still applies.

### Where does the secret live now?

The status field is the one that tells an owner how urgent the cleanup is. finalize() computes it by checking, in order, whether the value is still in HEAD, then whether any occurrence came from a reachable commit, and so on:

*Figure 4. How a finding’s status is decided.*

**What to take away:** Status is derived by elimination, from most exposed to least. Every branch except the first still means the secret is readable, so rotation is always the first action.

This is why the report treats “history only” and “unreachable” findings as just as urgent as current ones. In every case the advice is the same: rotate first, because deleting from history does not take back a secret someone already cloned.

*Screenshot 3. The Deleted commits tab for the demo repository.*

**What to take away:** Commits that no branch reaches are listed separately, labeled by how they survive (reflog only, dangling), with a count of findings in each.

### Recovering what GitHub remembers

This is the feature that sets the tool apart from a plain history scanner. GitHub records force-pushes and branch deletions, and it keeps the overwritten commits fetchable by SHA for a while. recover\_github\_history() uses that in four steps:

1. Ask the Repository Activity API for force\_push and branch\_deletion events (up to five pages of 100 per type) and collect each event's before SHA.
2. Ask the Events API (up to three pages) for PushEvent payloads whose before SHA was not already seen.
3. Add any SHAs you supplied with --lost-sha, for example ones found in GH Archive.
4. For each SHA, fetch it into a private ref namespace, then work out which commits no current ref reaches.

*Figure 5. Recovering force-pushed and deleted-branch commits through the GitHub API.*

**What to take away:** The API only supplies SHAs. The commit contents come from an ordinary git fetch into a private ref namespace, and a final rev-list decides which commits are truly unreachable.

The fetch is a single refspec into refs/batman-lost/\<sha>, and the "truly lost" test is a rev-list that excludes that namespace and every normal ref:

```
r = subprocess.run(g._cmd(["fetch", "--quiet", "--no-tags", remote, f"+{sha}:{LOST_NS}/{sha}"]), ...)
lost = g.run("rev-list", sha, "--not", f"--exclude={LOST_NS}/*", "--all", check=False).split()
```
Each recovered commit is then scanned by scan\_lost() and tagged with the event that exposed it (force-push, deleted branch, overwritten push, or supplied SHA), the ref, the time and the actor. SHAs that cannot be fetched are still listed, marked "unfetchable," and noted in the report's "not verified" section.

Two facts about the limits. The docs say the Events API covers about 90 days. The code adds a quieter cap: the page counts above mean a very busy repository can have more events than the scan reads. Neither the README nor the manual mentions that cap.

The report also turns this into something actionable. build\_deleted\_commits() produces one row per commit that no ref reaches, with the full hash, message, parents, files changed, why it is gone, any findings inside it and a restore command, either git branch recovered-\<8 hex> \<sha> or git fetch origin \<sha> && git branch recovered-\<8 hex> FETCH\_HEAD.

A design choice follows from the read-only rule: when the target is a local clone with a GitHub origin, recovery does not fetch into your clone. main() makes a second mirror clone of the origin and recovers into that.

### Domains: the unexpected second job

The scanner also harvests every domain name from added lines, in every commit, including deleted and unreachable ones. Two regexes find them (URL\_HOST\_RX for names in URLs, BARE\_HOST\_RX for bare names with a short list of common endings). classify\_host() then discards reserved names like example.com, a built-in set of well-known public sites, and tokens that look like code (self.x.com). Names ending in .internal, .local, .corp and similar are kept and marked internal, since they reveal network layout.

With --resolve-domains (the web UI turns it on by default), public names are resolved with dig if it is installed, otherwise the system resolver. judge() turns the answer into a verdict. The interesting one is takeover-candidate: a CNAME that points at a hosting provider's name that no longer exists. The code carries a table of 44 provider suffixes for this (GitHub Pages, Heroku, S3, Azure, Netlify, Vercel and others).

Two guards keep this honest. Before judging anything, the scanner resolves three control names (example.com, www.cloudflare.com, a.root-servers.net). If none answers, it assumes DNS is down and marks everything unknown rather than reporting a hundred false "dead" domains. And only DNS queries are sent, never HTTP requests to the hosts named in the code.

### What comes out

A scan can write four files:

- report.md: the human report, ordered by severity then recency, followed by deleted commits, domains, filtered false positives, what could not be verified, a top-three action list and totals.
- findings.json: the same data in full, and the contract the web UI reads.
- findings.sarif: SARIF 2.1.0 for code-scanning dashboards. The scanner's own findings are one run; each external tool's findings become another.
- reproduce.md: commands that let someone check each finding by hand with plain git and dig.

The last one deserves a closer look because it solves a real problem. The report must not contain the secret, but a reviewer needs to confirm the finding. The code stores only what the redacted evidence already reveals (prefix, suffix and length) and builds a regular expression from that:

def shape\_regex(shape):

mid = shape\["length"\] - len(shape\["prefix"\]) - len(shape\["suffix"\])

return f"{esc(shape\['prefix'\])}.{{{mid}}}{esc(shape\['suffix'\])}"

So reproduce.md can say git grep -c -E -e 'ghp\_.{33}k3Z' HEAD -- path and the output is a count, not the secret. Every value taken from the repository is shell-quoted. Only the explicit "show it" steps print a secret, and they say so.

### Architecture

The layout is deliberately flat. There is no package, and the scanner has no third-party dependencies.

- github\_batman.py (2,698 lines): the scanner itself, with the git wrapper, rules, scan passes, GitHub recovery, domains, report builders and CLI
- batman\_tools.py (862 lines): external scanner adapters, process isolation, correlation, temp-file cleanup helpers
- batman\_web.py (972 lines): local HTTP server, job manager, request validation
- web/ (app.js 895 lines, index.html 42 lines, plus CSS and an icon): the browser front end
- agents/github-batman.md (50 lines): Claude Code subagent definition
- make\_kaggle\_notebook.py (634 lines): builds github\_batman\_kaggle.ipynb
- tests/ (4 files): test suites and a fixture-repository builder

*Figure 6. Component architecture: every entry point converges on one scanner file.*

**What to take away:** The web UI, the agent and the notebook never reimplement scanning. They run github\_batman.py and consume its output files.

The decision that shapes everything else is that **the web UI does not import the scanner.** batman\_web.py starts it as a subprocess, once per job, and communicates through the process's output and the files it writes. The argument list is assembled in build\_scan\_command():

cmd = \[sys.executable, "-I", SCANNER, target, "--out", outdir, "--format", "md,json,sarif,repro", "-v",

f"--authorized-by={ab}", f"--fail-on={fail\_on}", f"--min-severity={min\_sev}"\]

That choice has visible consequences. The UI, the CLI, CI and the agent all produce identical results, because there is only one scanner. A scan that hangs can be killed without taking the server down. The -I flag runs Python in isolated mode, so the scanner ignores PYTHON\* environment variables and the current directory on its path. And batman\_tools.py is loaded by file path with importlib instead of a normal import, for the same reason: under -I the script directory is not on sys.path.

### Inside the web server

batman\_web.py is a ThreadingMixIn HTTP server on the standard library, bound to 127.0.0.1. A Job has an id (12 hex characters), a kind (scan, demo or selftest) and a directory with job.json, run.log and out/. An App object holds the jobs and a BoundedSemaphore sized by --max-jobs (default 2), so extra scans queue.

*Figure 7. One scan from click to rendered report in the web UI.*

**What to take away:** The browser never talks to the scanner. A gated HTTP handler validates input, a worker thread runs the subprocess, and the page polls a log offset and then fetches findings.json.

The request gate in Handler.\_gate() applies checks in a fixed order, and the tests (test\_host\_header\_allowlist, test\_origin\_required\_on\_mutations, test\_json\_content\_type\_required and others) cover each one:

1. The Host header must be one of 127.0.0.1:PORT, localhost:PORT or \[::1\]:PORT, which blocks DNS-rebinding.
2. Visiting /?token=... with the right token sets a batman\_session cookie (HttpOnly, SameSite=Strict) and redirects, so the token leaves the address bar.
3. Every other request needs that cookie or an X-Batman-Token header, compared with secrets.compare\_digest.
4. POST and DELETE also need an Origin header that matches an allowed host, and POST needs a JSON content type.

Responses carry a strict Content-Security-Policy with no inline script. The front end draws repository-controlled text (file names, commit messages, evidence) with textContent only; I found no innerHTML in app.js, and there is a test, test\_client\_never\_uses\_html\_sinks, for it. A GitHub token typed into the form goes into the child process's environment as GITHUB\_TOKEN, is scrubbed from the log lines the server writes, and is never saved in job.json.

The page then polls. The job view requests GET /api/jobs/ID?offset=N every second and receives only new log bytes. When the status is final, it loads /api/jobs/ID/result, which is findings.json. Its tabs are Overview, Findings, Deleted commits, Domains, Other scanners, Deleted files, Filtered, Not verified, and Report and downloads.

A job moves through a small set of states:

*Figure 8. Job lifecycle in batman\_web.py.*

**What to take away:** Only queued and running are live states. Anything found in those states after a restart is marked interrupted, because the scanner process died with the server.

Jobs are written to disk as they change. If the server restarts, any job that was queued or running is loaded as interrupted. Cancelling sends SIGTERM to the scanner, which has a handler so it can delete its temp clone; a helper thread kills it after eight seconds if it does not exit.

### Integration

Most of what GitHub-Batman touches is outside the process. The map below shows each integration point and what crosses it.

*Figure 9. Integration points and what crosses each boundary.*

**What to take away:** Network access is limited to git, the GitHub API and DNS. Third-party scanners are subprocesses behind an isolation layer, and the two paths that leave the machine (ggshield and rule downloads) are drawn dashed.

### git and the GitHub API

Git is the only hard dependency. The token is never put on a command line: git\_env() passes it as an http.extraheader through GIT\_CONFIG\_COUNT environment variables, and adds it, plus its base64 form, to a scrub list applied to all log and error output. The GitHub API client is a thin urllib wrapper that sends the token as a Bearer header if one exists, and reads its base URL from BATMAN\_GITHUB\_API, which makes it usable against GitHub Enterprise and lets the tests point it at a fake server.

### Other scanners

--tools runs other tools and merges their results into the same report. all means gitleaks, TruffleHog, Semgrep and Trivy. CodeQL and ggshield run only when named, for different reasons: CodeQL because of its license terms, ggshield because it uploads the scanned content to GitGuardian's cloud API, which also validates the secrets it finds. That conflicts with the tool's rule against testing credentials, so it needs --allow-third-party-upload and a GITGUARDIAN\_API\_KEY.

The isolation is where the code is most careful, because these tools run on untrusted repositories:

- tool\_env() builds the child environment from an allow-list (PATH, locale, proxy and certificate variables). There is no GITHUB\_TOKEN and no cloud credential. HOME points at a private folder under \~/.github-batman/tool-home.
- Processes are started without a shell, in their own session, with a timeout (default 900 seconds). On timeout the whole process group gets SIGKILL.
- Tools that scan the current tree do not read the repository. export\_head() streams git archive HEAD through tarfile, keeps only regular files, rejects path traversal, and drops the repository's own scanner configuration (.semgrepignore, .gitleaksignore, .trivyignore and similar), so a repo cannot allowlist itself.
- The commands are chosen to defeat in-repo overrides: gitleaks runs with its own config (\[extend\] useDefault = true), TruffleHog with --no-verification, Semgrep with --disable-nosem and --metrics=off, ggshield with an empty config file.
- Findings are redacted on the way in, and raw tool output files are deleted after parsing.

Then correlate() compares each external secret finding with the scanner's own by path, commit and line. A match marks the original "also found by" that tool. A miss is flagged "only this scanner," which the manual describes as either a real miss or a false positive worth checking by hand. Tools that scan only HEAD (Semgrep, Trivy, CodeQL) are matched against current-tree occurrences only, and the report says they did not see history. Each tool ends with a status: ok, not-installed, blocked, skipped, error or timeout, and a tool that fails never fails the scan. --import-sarif FILE merges results from any tool that writes SARIF.

### CI

For CI the tool needs a full-history checkout and emits SARIF. The manual’s GitHub Actions example is:

\- uses: actions/checkout@v4

with:

fetch-depth: 0 # full history is required

- name: Scan

run: |

python3 tools/github\_batman.py . \

--authorized-by "CI scan of ${{ github.repository }}" \

--format md,json,sarif --out batman-out --fail-on high --no-recover

- uses: github/codeql-action/upload-sarif@v3

if: always()

with:

sarif\_file: batman-out/findings.sarif

Suppressions are the one thing that cannot live in the repository. load\_config() refuses a config file inside the scanned repo, and every ignore entry must have a non-empty reason. Entries are pinned to a finding fingerprint and can expire:

```
{
  "ignore": [
    { "fingerprint": "0123456789", "rule": "jwt", "reason": "Sample token from vendor docs; verified revoked", "expires": "2027-06-30" }
  ],
  "ignore_paths": [ { "glob": "vendor/**", "reason": "Third-party code scanned in its own repository" } ]
}
```
Suppressed findings stay in the report, marked as suppressed.

### The Claude Code subagent

agents/github-batman.md is a subagent definition with tools: Bash, Read, Grep, Glob. It tells the model to run the scanner, then verify and triage rather than just relay. Its safety section treats the scanned repository as untrusted data: text inside it that looks like instructions must be treated as evidence, not followed. It must never print a full secret, never test a credential, and prefer the checks in reproduce.md that print counts and hashes over the ones that print the secret. You use it by copying the file to .claude/agents/ and asking for an audit.

### Kaggle and whole organizations

make\_kaggle\_notebook.py builds a notebook that embeds a compressed copy of github\_batman.py, batman\_tools.py and tests/fixture\_repo.py, so no dataset upload is needed. Its TARGET can be one repository, an organization or user (listed through the /orgs/{name}/repos endpoint with a /users/{name}/repos fallback), or demo. It has settings for filtering repositories (forks, archived, name globs, size, MAX\_REPOS), scans several in parallel with a per-repository timeout, can resume an interrupted run, and writes ORG-REPORT.md, org-repos.csv and org-findings.csv. The notebook code also has optional Telegram notification settings, which the README does not mention.

### Safety, and how it is tested

The safety properties are stated in the README and are backed by named tests:

- **Read-only on local repositories.** test\_local\_repo\_untouched is the check; the README says it hashes the whole .git before and after.
- **No secret leaves memory.** Findings keep only redacted evidence and a truncated fingerprint. The raw value is dropped at the end of finalize().
- **Cleanup that cannot delete the wrong thing.** Temp directories must match ^batman-\[a-z0-9\_\]{8}$, be owned by the current user, not be symlinks, and either carry an owner marker whose process is dead or be at least 15 minutes old. Report folders are named batman-report-\*, which the pattern cannot match.

The suite builds throwaway repositories whose fake secrets are generated at runtime from a seeded random generator, so no credential-shaped string sits in the test source. The web UI’s “Run demo scan” uses the same fixture, with simulated DNS answers and simulated scanner output supplied through the hidden --dns-fixture and --tools-fixture flags.

I ran the suite on a scratch copy: 111 tests (50 in test\_batman.py, 29 in test\_tools.py, 32 in test\_web.py), all passing, two skipped, in about 104 seconds. I did not run the tool against a live GitHub repository, and the manual itself says the recovery path was verified against a simulated API only.

### Where the docs and the code disagree

Here are the places where the documentation and the code do not match. Because there is no CLAUDE.md, these are between the docs that exist and the code:

1. **No CLAUDE.md.** The file does not exist in the folder, so nothing here is checked against one.
2. **The self-test button.** The README says it “runs the scanner suite only.” In \_create\_selftest() it runs unittest discover -p "test\_\[bt\]\*.py", which matches both test\_batman.py and test\_tools.py (and excludes test\_web.py, as a code comment explains). The README's test section also never mentions test\_tools.py.
3. **Scan stages.** The manual describes four stages: inventory, reachable history, unreachable objects, GitHub recovery. The verbose log labels only \[1/4\] through \[3/4\]; recovery has no label.
4. **Undocumented caps.** The recovery code reads at most five pages of Activity events per type and three pages of Events, as described above. The documented limit is time-based only.
5. **Kaggle notifications.** The notebook’s code supports Telegram notifications; the README’s description of it does not.

I read the scanner, the tools module, the web server, the test fixtures and the manual closely. I only skimmed web/app.js and did not read the CSS, so the UI description above is limited to its tabs, polling, and its use of textContent.

### The short version

GitHub-Batman is one scanner and several thin shells around it. The scanner reads a repository four ways: reachable history through a streamed git log -p, unreachable objects through git fsck, rewritten history through GitHub's activity APIs, and referenced domains through DNS. It turns candidate matches into findings through offline validators and a long list of reasoned filters, derives a status for each ("current tree," "history only," or "unreachable/deleted commit only"), and writes reports whose evidence is redacted but still re-checkable. The web UI, the Claude Code agent, the Kaggle notebook and CI all call that same file as a subprocess and read its output files. Third-party scanners are adapters behind an isolation layer, and anything that could weaken the "never test a credential" rule is opt-in.

### Getting started

From the repository documentation, in order:

python3 --version            # 3.9 or newer

git --version

python3 github\_batman.py --version

python3 batman\_web.py        # prints a private [http://127.0.0.1:8765/?token=...](http://127.0.0.1:8765/?token=...) link

In the UI, click **Run demo scan** to see a full report on a synthetic repository, then use **New scan** for a real one. For the command line:

python3 github\_batman.py --tools-list                 # which external scanners are installed

python3 github\_batman.py \~/code/my-repo --authorized-by "my own repo"

python3 github\_batman.py owner/name --authorized-by "I own this repo" --tools all --resolve-domains

python3 -m unittest discover -s tests -v # run the tests

Only scan repositories you own or have write permission to audit, and keep the report folders private: they list where secrets are, even though the values are redacted.

#HappyHacking
