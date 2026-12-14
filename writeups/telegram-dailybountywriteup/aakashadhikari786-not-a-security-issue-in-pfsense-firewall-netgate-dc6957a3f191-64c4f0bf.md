# “Not a Security Issue” in PFSense Firewall(Netgate)

- **Source URL:** https://medium.com/@aakashadhikari786/not-a-security-issue-in-pfsense-firewall-netgate-dc6957a3f191?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260324013700/https://medium.com/@aakashadhikari786/not-a-security-issue-in-pfsense-firewall-netgate-dc6957a3f191
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13054 (id 13054)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# “Not a Security Issue” in PFSense Firewall(Netgate)

**Source Code**

[pfsense/pfsense: Main repository for pfSense](https://github.com/pfsense/pfsense)

**Authenticated Stored XSS (Diagnostics Tables Comments)**

**Description**

The page \`diag\_tables.php\` allows administrators to view any \`pf\` tables (such as Alias lists). For URL Table aliases, the page reads local cache files (usually text files stored in \`/var/db/aliastables/\`) to display descriptive comments or rules that start with \`#\`.

Because data is output using the \`print\_info\_box\` Layout helper without passing through output encoder formatting loops like \`htmlspecialchars()\`, an attacker can include JavaScript code inside comments which will execute in the administrators dashboard.

— -

**Vulnerability Mechanics**

1\. **Reading File**:

In \`src/usr/local/www/diag\_tables.php\`, the script extracts lines beginning with \`#\` from the table backing file:

199: $res = exec(‘/usr/bin/grep -i -m 10 -E “^#” ‘ . $table\_file, $comment\_lines);


2\. **String Concat**:

The result lines are concatenated directly without sanitization:

php

201: foreach ($comment\_lines as $comment\_line) {

202: $table\_comments .= “$comment\_line” . “\<br />”;

203: }


3\. **Raw Render**:

The string is passed into \`print\_info\_box\`:

php

207: ‘\<span style=”display:none” class=”infoblock”>’ . ‘ ‘ . gettext(“Hide table comments.”) . ‘\<br />’ . $table\_comments . ‘\</span>’


The helper output is not structurally escaped, meaning full malicious Script payloads will render directly back to front-end layout nodes.

— -

**Proof of Concept (Live Demonstration)**

1\. **Preparation\*\***: Create a table node with a malicious script asset comment:

bash

/sbin/pfctl -t evil\_table -T add 1.1.1.1

echo ‘# \<script>alert(“diag\_tables Stored XSS Works!”)\</script>’ > /var/db/aliastables/evil\_table.txt


2\. **Access Page**:

Navigate directly to the layout trigger:

http://\[PFsense\_IP\]/diag\_tables.php?type=evil\_table


3\. **Trigger Execution**:

Click on “**Show table comments**”. The script executes immediately in the browser viewport.

— -

**Impact**

**Administrative Access Abuse**: Execution in the authenticated Administration workspace can give leverage to session tokens replay or redirect administrative flow chains towards phishing endpoints.

**Poison Source vectors**: An external site serving malicious Alias list loads can target multiple administrators reviewing table caches concurrent loads.

— -

**Response from Netgate Security Team**

They responded with Issue was fixed but when asked for a security advisory (with lowest exploitability rate) they refused everything by saying its not a vulnerability.

So if anyone in here is able to escalate this situation into further cases please feel free to not exploit the issue globally :3

Until next IR-Responsible disclosure!
