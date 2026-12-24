# Yahoo Root SQL Injection

- **Source URL:** https://masimshahzad.medium.com/yahoo-root-sql-injection-double-url-decoding-flaw-726fc581cdb2
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15058 (id 15058)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How stripping single quotes between two URL-decoding passes handed a legacy Yahoo stock endpoint over to root@localhost SQLi.

A Yahoo root SQL injection disclosed in 2015 showed why character filtering breaks the moment two layers decode the same parameter. Researcher Brett Buerhaus (ziot) tested a legacy Taiwan Yahoo stock endpoint returning JSON for a numeric ID. Because the server stripped single quotes after one URL-decoding pass and decoded the value a second time, a double-encoded quote slipped straight into a SQL query running as root@localhost.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Double URL decoding filter bypass leading to root-privileged SQL injection
- **CWE (analytical mapping, not source-reported):** CWE-89 (SQL Injection), CWE-174 (Double Decoding of the Same Data)
- **CVE / CVSS / Bounty:** Not reported in source

### How the Yahoo Root SQL Injection Worked

The target endpoint, tw.stock.yahoo.com/q/getjson.php, accepted a stock identifier in the s query parameter and returned JSON containing the stock ID, type, and related records. Rather than casting s to an integer or binding it as a typed parameter, the server interpolated it as string input.

Probing with a plain single quote produced no SQL syntax error, indicating that a filter was stripping quotes before query execution. Buerhaus tested a classic parser mismatch by sending %2527, the double-URL-encoded single quote. On the first decode, %2527 became %27, which contained no literal quote and passed the filter unchanged. A second URL decode then turned %27 into a literal single quote right before SQL concatenation.

Breaking out of the string literal with a UNION SELECT calling user() and schema() returned root@localhost inside the JSON response. To avoid touching sensitive data, Buerhaus stopped without enumerating other databases. He reported the bug on June 15, 2014, and verified Yahoo's fix four days later on June 19, 2014.

### Business Impact

Connecting a public web endpoint as MySQL root@localhost turns one legacy SQL injection into full database compromise, exposing password hashes across schemas and raising host-level risk depending on server configuration.

### Developer Fixes and Defense-in-Depth

Validate strict types after a single framework decode, use parameterized queries, and connect with a least-privilege read-only database role:

import re

def fetch\_stock\_quote(cursor, raw\_id: str):

if not isinstance(raw\_id, str) or not re.fullmatch(r"\[0-9\]{1,10}", raw\_id):

raise ValueError("Invalid numeric stock ID")

cursor.execute(

"SELECT id, type, relation FROM stock\_quotes WHERE id = %s",

(int(raw\_id),),

)

return cursor.fetchall()

Audit legacy endpoints for redundant urldecode() calls, remove brittle quote-stripping filters, and never run application queries as root.

### Key Takeaways

1. **Never decode twice:** Calling urldecode() on framework-decoded parameters routinely bypasses sanitizers and WAFs.
2. **Parameterized queries beat denylists:** Bound parameters and strict type validation eliminate SQL injection at the root.
3. **Eliminate root DB accounts:** Least-privilege roles contain the blast radius when legacy endpoints break.

*Source credit: Original disclosure by Brett Buerhaus (ziot), Yahoo — Root Access SQL Injection — tw.yahoo.com (Jan 15, 2015); discovered via Awesome-Bugbounty-Writeups. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: another real bug bounty case study. Follow @masimshahzad for daily bug bounty breakdowns.
