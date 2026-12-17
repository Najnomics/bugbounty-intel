# 📝 New blog on SecurityCipher

- **Source URL:** https://securitycipher.com/2026/12/10/correlating-sast-dast-sca-production-risk-cicd-2026?utm_source=telegram&amp;utm_medium=social&amp;utm_campaign=website_blogs_digest
- **Fetched from:** https://securitycipher.com/2026/12/10/correlating-sast-dast-sca-production-risk-cicd-2026/?amp;utm_medium=social&amp;utm_campaign=website_blogs_digest&utm_source=telegram
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 15045)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Most engineering teams do not fail AppSec because they lack scanners. They fail because Semgrep, Trivy, and Nuclei each dump hundreds of unlinked alerts into separate dashboards, causing developers to ignore all of them. When a `HIGH` CVE sits in an unreachable image-processing dependency while a `MEDIUM` SQL injection or weak JWT handler is actively exposed on `/api/v1/users`, raw CVSS scores actively mislead triage.

In this 2026 playbook, we build a working CI/CD correlation pipeline that fuses **SAST (Semgrep SARIF)**, **SCA (Trivy)**, **DAST (Nuclei)**, and live **FIRST EPSS** exploitability data against actual runtime route exposure-automatically promoting confirmed exploitable paths to `P0` and demoting dead-code or unreachable findings.

*SecurityCipher's interactive [CI/CD Security Checklist](https://securitycipher.com/cicd-security-checklist/) covers runner hardening, secret scanning, and artifact signing alongside SAST, DAST, and SCA gates.*

## Why Uncorrelated Scanners Break CI/CD Velocity

If you have already reviewed the fundamentals in [Exploring Application Security with SAST, DAST, SCA, and IAST](https://securitycipher.com/2024/01/03/sca-sast-dast-and-iast-differences/) and our broader [DevSecOps From Laptop to Production](https://securitycipher.com/2026/08/27/devsecops-laptop-to-production/) guide, you know each layer sees only one slice of the truth:

| Scanner Layer | Visibility | Common Blind Spot | Primary Noise Source | 
|---|---|---|---|
| **SAST** ([Semgrep](https://semgrep.dev/docs/), CodeQL) | Source code AST & taint flow | Does not know if route is auth-gated or deployed | Findings in `scripts/`, tests, or dead branches | 
| **SCA** (Trivy, Grype) | Third-party packages & CVEs | Does not know if vulnerable function is imported or called | `HIGH`/`CRITICAL` CVEs in unused transitive libs | 
| **DAST** (Nuclei, ZAP) | Live HTTP responses on staging | Does not know which file, line, or package caused the bug | Misses unlinked endpoints or internal workers | 

Correlation solves this by joining all three layers on **route + reachable symbol + runtime verification**, then enriching CVEs with [FIRST EPSS](https://www.first.org/epss/) probability scores and the [CISA Known Exploited Vulnerabilities (KEV)](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) catalog.

*Data flow for deterministic CI/CD risk correlation: joining static AST/package findings with live DAST verification and EPSS threat intelligence before gating a pull request.*

*End-to-end 4-stage pipeline: scanning source and CycloneDX SBOMs, enriching with AST import reachability, FIRST EPSS, and CISA KEV, and gating PRs on confirmed P0 risk.*

## Real End-to-End Lab: SBOM Reachability + EPSS + CISA KEV + DAST

Instead of buying an expensive ASPM platform just to test the logic, you can run a lightweight correlation engine directly inside GitHub Actions or GitLab CI. Below is a complete, reproducible scenario using a vulnerable Flask service (`app.py` + `requirements.txt`) where `pyjwt==1.7.1` is actively imported on `/api/v1/auth` while `pillow==9.0.0` (which carries 50+ HIGH/CRITICAL CVEs) is declared in `requirements.txt` but **never imported**:

```
# app.py - minimal vulnerable service for testing SAST + SBOM + DAST correlation
import sqlite3
import jwt
from flask import Flask, request, jsonify
app = Flask(__name__)
SECRET = "dev-secret"
@app.route("/api/v1/users")
def get_user():
    uid = request.args.get("id", "1")
    conn = sqlite3.connect(":memory:")
    conn.execute("CREATE TABLE users (id INT, name TEXT)")
    conn.execute("INSERT INTO users VALUES (1, 'alice')")
    # Unsanitized SQL sink (SAST + DAST will confirm)
    rows = conn.execute(f"SELECT id, name FROM users WHERE id = {uid}").fetchall()
    return jsonify(rows)
@app.route("/api/v1/auth")
def auth():
    token = jwt.encode({"user": "alice", "role": "user"}, SECRET, algorithm="HS256")
    return jsonify({"token": token.decode() if isinstance(token, bytes) else token})
```
Generate a **CycloneDX SBOM** (`sbom.cdx.json`) and scan the SBOM directly with Trivy:

```
trivy fs --quiet --format cyclonedx --output sbom.cdx.json .
trivy sbom --quiet --format json --output trivy-sca.json sbom.cdx.json
jq -r '.components[] | "\(.name)@\(.version) (\(.purl))"' sbom.cdx.json
```
Now save `correlate_sarif.py`, which parses `sbom.cdx.json` (PURLs), inspects Python AST imports to map packages to routes, reads `sast.sarif`, `trivy-sca.json`, and `dast.jsonl`, and enriches every CVE against **live FIRST EPSS** and the **live CISA KEV catalog**:

```
#!/usr/bin/env python3
"""
Correlate SAST (SARIF), SCA + CycloneDX SBOM (Trivy), DAST (Nuclei/HTTP),
FIRST EPSS scores, and CISA KEV catalog against actual code reachability.
"""
import ast
import json
import sys
import urllib.request
from pathlib import Path
ROOT = Path(__file__).resolve().parent
def parse_sbom_purls(sbom_path: Path) -> dict[str, str]:
    sbom = json.loads(sbom_path.read_text())
    return {
        (c.get("name") or "").lower(): c.get("purl") or ""
        for c in sbom.get("components", [])
        if c.get("name")
    }
def map_import_reachability(py_files: list[Path]) -> dict[str, list[str]]:
    pkg_aliases = {"jwt": "pyjwt", "pil": "pillow", "flask": "flask"}
    reach: dict[str, list[str]] = {}
    for f in py_files:
        tree = ast.parse(f.read_text(), filename=str(f))
        imports, routes = set(), []
        for node in ast.walk(tree):
            if isinstance(node, ast.Import):
                for alias in node.names:
                    root_pkg = alias.name.split(".")[0].lower()
                    imports.add(pkg_aliases.get(root_pkg, root_pkg))
            elif isinstance(node, ast.ImportFrom) and node.module:
                root_pkg = node.module.split(".")[0].lower()
                imports.add(pkg_aliases.get(root_pkg, root_pkg))
            elif isinstance(node, ast.FunctionDef):
                for dec in node.decorator_list:
                    if isinstance(dec, ast.Call) and getattr(dec.func, "attr", "") == "route":
                        if dec.args and isinstance(dec.args[0], ast.Constant):
                            routes.append(str(dec.args[0].value))
        for pkg in imports:
            reach.setdefault(pkg, []).extend(routes)
    return reach
def fetch_epss(cves: list[str]) -> dict[str, dict]:
    out = {}
    for i in range(0, len(cves), 30):
        chunk = ",".join(cves[i:i+30])
        url = f"https://api.first.org/data/v1/epss?cve={chunk}"
        req = urllib.request.Request(url, headers={"User-Agent": "securitycipher-correlator/1.0"})
        with urllib.request.urlopen(req, timeout=15) as resp:
            data = json.loads(resp.read().decode())
        for row in data.get("data", []):
            out[row["cve"]] = {
                "epss": round(float(row["epss"]), 4),
                "percentile": round(float(row["percentile"]), 4),
            }
    return out
def fetch_kev_set() -> set[str]:
    url = "https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json"
    req = urllib.request.Request(url, headers={"User-Agent": "securitycipher-correlator/1.0"})
    with urllib.request.urlopen(req, timeout=20) as resp:
        data = json.loads(resp.read().decode())
    return {v["cveID"] for v in data.get("vulnerabilities", [])}
def main():
    purls = parse_sbom_purls(ROOT / "sbom.cdx.json")
    reachability = map_import_reachability([ROOT / "app.py"])
    trivy = json.loads((ROOT / "trivy-sca.json").read_text())
    sarif = json.loads((ROOT / "sast.sarif").read_text())
    dast_hits = [json.loads(line) for line in (ROOT / "dast.jsonl").read_text().splitlines() if line.strip()]
    dast_routes = {d["route"]: d for d in dast_hits if d.get("verified")}
    sca_vulns = [v for res in trivy.get("Results", []) for v in (res.get("Vulnerabilities") or [])]
    all_cves = sorted({v["VulnerabilityID"] for v in sca_vulns if v.get("VulnerabilityID", "").startswith("CVE-")})
    epss_map = fetch_epss(all_cves)
    kev_set = fetch_kev_set()
    correlated = []
    for run in sarif.get("runs", []):
        for r in run.get("results", []):
            route = r.get("properties", {}).get("route")
            live = dast_routes.get(route)
            correlated.append({
                "layer": "SAST+DAST",
                "id": r["ruleId"],
                "route": route,
                "dast_verified": bool(live),
                "risk": "CRITICAL (P0 - Exploitable in Runtime)" if live else "MEDIUM (Unverified Route)",
            })
    for v in sca_vulns:
        pkg = (v.get("PkgName") or "").lower()
        ver, cve, sev = v.get("InstalledVersion") or "", v.get("VulnerabilityID") or "", v.get("Severity") or "UNKNOWN"
        routes = reachability.get(pkg, [])
        reachable = len(routes) > 0
        live = any(rt in dast_routes for rt in routes)
        epss_info = epss_map.get(cve, {"epss": 0.0, "percentile": 0.0})
        in_kev = cve in kev_set
        if reachable and (live or in_kev or epss_info["epss"] >= 0.05):
            risk = "CRITICAL (P0 - Reachable + Runtime/KEV/EPSS)"
        elif reachable:
            risk = "HIGH (P1 - Reachable Package)"
        elif in_kev:
            risk = "MEDIUM (P2 - KEV Listed, Unreachable in App)"
        else:
            risk = "LOW (P3 - Unreachable in SBOM/Imports)"
        correlated.append({
            "layer": "SCA+SBOM+EPSS+KEV",
            "id": f"{pkg}@{ver} ({cve})",
            "purl": purls.get(pkg, ""),
            "trivy_severity": sev,
            "epss": epss_info["epss"],
            "cisa_kev": in_kev,
            "reachable_routes": routes,
            "risk": risk,
        })
    print(json.dumps(correlated, indent=2))
    if any("P0" in item["risk"] for item in correlated):
        sys.exit(1)
if __name__ == "__main__":
    main()
```
Running `trivy sbom` + `python3 correlate_sarif.py` against the test Flask app immediately separates real runtime risk from SBOM noise:

*Live execution output: 11 confirmed `CRITICAL (P0)` findings block the merge (`exit=1`), 1 unreachable CISA KEV finding in `pillow@9.0.0` is triaged as `MEDIUM (P2)`, and 51 unreachable `pillow` CVEs are demoted to `LOW (P3)`.*

## Enriching SCA Findings with Live FIRST EPSS Scores

Static CVSS scores measure theoretical severity, not real-world exploitation probability. You can query the public [FIRST EPSS API](https://www.first.org/epss/) directly from CI/CD without an API key to check exploitation percentiles before failing a build:

`curl -s "https://api.first.org/data/v1/epss?cve=CVE-2022-29217,CVE-2023-44271" | jq .`
Live API response:

```
{
  "status": "OK",
  "status-code": 200,
  "version": "1.0",
  "access": "public",
  "total": 2,
  "offset": 0,
  "limit": 100,
  "data": [
    {
      "cve": "CVE-2023-44271",
      "epss": "0.014740000",
      "percentile": "0.741270000",
      "date": "2026-11-30"
    },
    {
      "cve": "CVE-2022-29217",
      "epss": "0.013650000",
      "percentile": "0.720060000",
      "date": "2026-11-30"
    }
  ]
}
```
Both CVEs sit around the 72nd-74th EPSS percentile (\~1.4% 30-day exploitation probability), which reinforces why **reachability + runtime confirmation** (`pyjwt` on `/api/v1/auth` vs. unexposed `pillow`) should decide whether a pull request is blocked immediately or scheduled for routine patching.

## Wiring Semgrep, Trivy & Nuclei in GitHub Actions

To run this in a real repository, emit SARIF from Semgrep and Trivy, upload SARIF natively to GitHub Code Scanning, run Nuclei against your ephemeral preview environment, and fail the build **only** when a correlated `CRITICAL (P0)` path is detected:

```
name: Correlated AppSec Gate
on:
  pull_request:
    branches: [ main ]
permissions:
  contents: read
  security-events: write
jobs:
  appsec-correlate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Semgrep (SAST -> SARIF)
        run: |
          pip install semgrep
          semgrep scan --config auto --sarif --output semgrep.sarif .
      - name: Upload Semgrep SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: semgrep.sarif
          category: semgrep
      - name: Generate CycloneDX SBOM & Scan (Trivy)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: 'fs'
          format: 'cyclonedx'
          output: 'sbom.cdx.json'
      - name: Scan SBOM for CVEs (Trivy SCA)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: 'sbom'
          input: 'sbom.cdx.json'
          format: 'json'
          output: 'trivy-sca.json'
      - name: Run Nuclei (DAST against staging preview)
        run: |
          nuclei -u "${{ secrets.STAGING_PREVIEW_URL }}" \
            -severity critical,high,medium \
            -rl 25 -jsonl -o nuclei-dast.jsonl
      - name: Correlate & Enforce P0 Gate
        run: |
          python3 correlate_sarif.py > correlated-risk.json
          cat correlated-risk.json
          if grep -q '"CRITICAL (P0' correlated-risk.json; then
            echo "Blocking merge: runtime-exploitable P0 vulnerability confirmed."
            exit 1
          fi
```
## Extracting Real Routes & Reachability with `jq`

In production repositories, mapping SAST file paths to HTTP routes does not require guesswork. Extract OpenAPI paths or Flask/FastAPI route decorators and join them with `jq` against Trivy's dependency graph:

```
# Extract all high/critical CVEs from Trivy JSON
jq -r '.Results[]?.Vulnerabilities[]? | select(.Severity=="CRITICAL" or .Severity=="HIGH") | "\(.PkgName)@\(.InstalledVersion) \(.VulnerabilityID)"' trivy-sca.json
# Extract verified route hits from Nuclei JSONL
jq -r '."matched-at"' nuclei-dast.jsonl | awk -F/ '{print "/"$4"/"$5"/"$6}' | sort -u
```
Cross-check whether the vulnerable Python or Node package is actually imported in your runtime entrypoint (`app.py`, `server.ts`, or `routes/`):

`rg -n "import jwt|from jwt import|require\(['\"]jsonwebtoken" src/ api/`
If a dependency never appears in the runtime call graph or container entrypoint, route it to a scheduled maintenance ticket rather than blocking an urgent release.

## Advanced Considerations: Edge Cases & Trade-Offs

- **Path-to-Route Mapping Drift:** Reverse proxies, API gateways, and regex path rewrites can cause SAST route strings (`/users/<id>`) to differ from DAST URLs (`/api/v1/users/1`). Normalize routes using your framework's generated `openapi.json` schema rather than raw string matching.
- **Authenticated DAST in CI:** Unauthenticated Nuclei scans only verify public routes. Inject a short-lived staging test token via `-H "Authorization: Bearer $STAGING_JWT"` (scoped strictly to an isolated ephemeral test tenant) so DAST can verify SAST sinks behind authentication.
- **False-Positive Governance:** Manage exceptions through version-controlled `.semgrepignore`, `.trivyignore`, or VEX (Vulnerability Exploitability eXchange) documents with expiration dates so suppressed findings are automatically re-evaluated.

## Troubleshooting Common CI/CD Pipeline Errors

- **`Resource not accessible by integration` on SARIF upload:** Ensure your workflow explicitly grants `security-events: write` under `permissions:` and that GitHub Code Scanning is enabled for the repository.
- **Nuclei triggers staging WAF or rate limits:** Lower concurrency and cap requests per second (`-rl 25 -c 10`), and exclude destructive templates (`-exclude-tags dos,fuzz`).
- **Trivy JSON lacks `.Vulnerabilities` on clean repos:** Wrap `jq` filters with optional object/array operators (`.Results[]?.Vulnerabilities[]?`) so clean scans do not crash the correlation script with `Cannot iterate over null`.

## Defensive Countermeasures & Pipeline Hardening

Correlating findings only helps if the CI/CD pipeline itself cannot be tampered with:

1. **Pin Action SHAs & Use OIDC:** Never reference mutable tags like `@v4` or `@main` on third-party security actions; pin full 40-character commit SHAs and authenticate to cloud environments via short-lived OIDC tokens (see our [CI/CD Pipeline Security and GitHub Actions Hardening](https://securitycipher.com/docs/security/cloud-container-security-devsecops/ci-cd-pipeline-security-and-github-actions-hardening/) guide).
2. **Enforce Separate Gate & Triage Channels:** Block PRs only on `CRITICAL (P0)` correlated findings, CISA KEV matches, or newly introduced secrets; route `LOW` unreachable CVEs-and lockfile-level checks via [OSV-Scanner](https://securitycipher.com/2023/01/30/osv-scanner/)-to weekly dependency PRs (Dependabot/Renovate).
3. **Turn Post-Mortems into Custom SAST Rules:** Every time a bug bounty report or incident hits production, write a regression Semgrep rule so that exact sink-source pattern never ships again.
4. **Verify Runtime Image SBOMs:** Generate CycloneDX SBOMs (`trivy image --format cyclonedx`) at build time and attest them with Cosign so production risk correlation matches the exact container digest running in Kubernetes.

## Curated Research & Writeup References

- [One Agent, Five Zero Days: Turning Past CVEs into SAST Rules](https://infosecwriteups.com/one-agent-five-zero-days-turning-past-cves-into-sast-rules-650c32b20032) - Converting real vulnerability root causes into repeatable static analysis rules.
- [CI/CD Pipeline Exploitation: 10 Vulnerabilities Every Pentester Should Check](https://medium.com/@verylazytech/ci-cd-pipeline-exploitation-10-vulnerabilities-every-pentester-should-check-with-real-examples-38f9d9359dbd) - Practical examples of runner poisoning, secret leakage, and workflow injection.
- [SecurityCipher CI/CD Security Checklist](https://securitycipher.com/cicd-security-checklist/) - Interactive verification list for pipeline and supply-chain controls.

## FAQ

## Why not block every PR on any HIGH or CRITICAL SCA finding?

Blocking PRs on raw CVSS scores creates alert fatigue because 60-80% of container and package CVEs sit in build-time tools, test dependencies, or uncalled functions. Correlating reachability, EPSS, and DAST confirmation keeps the build gate focused on genuinely exploitable risk.

## Can we run Nuclei DAST safely on every pull request?

Yes, provided you run Nuclei against an isolated ephemeral staging or preview container with non-destructive templates (`-tags cve,misconfig,exposure -exclude-tags dos,fuzz`) and strict rate limiting (`-rl 25`).

## How do we map SAST file paths to DAST URL routes automatically?

Export your framework's OpenAPI/Swagger schema (`openapi.json`) during build, or parse route decorators (`@app.route`, `@Get()`, Express `router.*`) with a lightweight AST step to build a `file -> route` lookup table before running `correlate_sarif.py`.

## What is the difference between SARIF correlation and an ASPM platform?

SARIF correlation uses the open OASIS JSON schema directly inside CI/CD scripts to join scanner outputs, whereas commercial ASPM (Application Security Posture Management) platforms add long-term asset inventory, ticketing workflows, and executive dashboards on top of the same correlation primitives.

## Should EPSS replace CVSS in CI/CD security gates?

No-pair them together. CVSS measures technical impact if exploited, while EPSS measures 30-day exploitation probability in the wild. Combining reachability + CISA KEV + EPSS + CVSS produces the most accurate gating signal.

## How do we handle SAST findings in internal worker scripts that have no HTTP route?

Classify them separately from web-exposed routes: queue/cron workers still warrant remediation if they process untrusted user data (such as uploaded files or webhook payloads), but they should not be conflated with unauthenticated internet-facing `P0` endpoints.

## What if a DAST scan misses a real SAST vulnerability due to authentication?

Never suppress a high-confidence SAST finding just because an unauthenticated DAST scan missed it. Supply a dedicated test-tenant auth header to DAST, or treat unverified high-confidence SAST findings on authenticated routes as `MEDIUM/HIGH` manual review items rather than `LOW`.
