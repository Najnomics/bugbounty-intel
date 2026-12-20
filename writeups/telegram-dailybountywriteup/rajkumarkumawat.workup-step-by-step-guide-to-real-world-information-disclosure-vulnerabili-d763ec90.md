# Step-by-Step Guide to Real-World Information Disclosure Vulnerabilities

- **Source URL:** https://medium.com/@rajkumarkumawat.workup/step-by-step-guide-to-real-world-information-disclosure-vulnerabilities-4da3377d780f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250722051717/https://medium.com/@rajkumarkumawat.workup/step-by-step-guide-to-real-world-information-disclosure-vulnerabilities-4da3377d780f
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10276 (id 10276)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Step-by-Step Guide to Real-World Information Disclosure Vulnerabilities

# 📁 1. Backup and Hidden File Disclosure

# 🎯 Goal:

Discover backup, old config, or temporary files containing sensitive data.

# 🛠 Tools Needed:

- `feroxbuster` or `ffuf`
- `SecLists` wordlist (e.g., `common.txt`, `raft-large-directories.txt`)

# 🔍 Step-by-Step:

## ✅ Step 1: Download a wordlist

`git clone https://github.com/danielmiessler/SecLists.git`
## ✅ Step 2: Run Feroxbuster

`feroxbuster -u https://target.com -w SecLists/Discovery/Web-Content/common.txt -x .php,.bak,.zip,.tar.gz,.old,.txt`
## ✅ Step 3: Observe Results

```
200      GET        21l       45w     800c https://target.com/index.php.bak  
200      GET        14l       38w     620c https://target.com/.env
```
## 🎯 Exploitation:

`curl https://target.com/index.php.bak`
## 📌 What You Might Find:

- PHP source code
- DB credentials
- API keys
- Business logic

# 🧪 2. Exposed `.git/` Directory

# 🎯 Goal:

Dump the source code using the exposed `.git/` repo.

# 🛠 Tools Needed:

- `wget` or `git-dumper`
- `GitTools` repo

# 🔍 Step-by-Step:

## ✅ Step 1: Check Access

`curl -I https://target.com/.git/`
Look for:

`HTTP/1.1 200 OK`
## ✅ Step 2: Clone the Repo

```
git clone https://github.com/internetwache/GitTools.git
cd GitTools/Dumper
./gitdumper.sh https://target.com/.git/ /tmp/target-code
```
## ✅ Step 3: Check out the Code

```
cd /tmp/target-code
git checkout .
```
## 📌 What You Might Find:

- `.env` or `config.php` secrets
- Hardcoded passwords
- Private keys or commit history

# ⚠️ 3. Verbose Error Messages

# 🎯 Goal:

Trigger errors to extract file paths, SQL syntax, and app logic.

# 🛠 Tools Needed:

- Burp Suite
- curl or browser

# 🔍 Step-by-Step:

## ✅ Step 1: Find a vulnerable input field

Example URL:

`https://target.com/product?id=10`
## ✅ Step 2: Inject a single quote

`https://target.com/product?id='`
## ✅ Step 3: Look for output like:

```
Warning: mysqli_fetch_array() expects parameter 1 to be mysqli_result...  
In /var/www/html/product.php on line 34
```
## 📌 What You Might Learn:

- Full file paths
- Tech stack (PHP, ASP.NET, etc.)
- SQL injection clues

# 🤖 4. Misconfigured `robots.txt`

# 🎯 Goal:

Discover restricted or hidden directories.

# 🔍 Step-by-Step:

## ✅ Step 1: Access robots.txt

`curl https://target.com/robots.txt`
## ✅ Example Output:

```
User-agent: *
Disallow: /admin/
Disallow: /backup/
```
## ✅ Step 2: Manually Visit URLs

```
https://target.com/admin/  
https://target.com/backup/
```
## 📌 What You Might Find:

- Admin panels
- ZIP or TAR backups
- Dev folders

# 🧵 5. HTTP Headers Leak

# 🎯 Goal:

Identify server software, versions, and misconfigurations.

# 🔍 Step-by-Step:

## ✅ Step 1: Send a HEAD request

`curl -I https://target.com`
## ✅ Output Sample:

```
Server: Apache/2.4.49 (Ubuntu)  
X-Powered-By: PHP/7.4.3
```
## ✅ Step 2: Check for CVEs

Use:

- [https://cve.mitre.org](https://cve.mitre.org/)
- [https://nvd.nist.gov](https://nvd.nist.gov/)
- CLI: `searchsploit apache 2.4.49`

## 📌 What You Might Find:

- Known vulnerabilities
- Missing security headers (CSP, X-Frame-Options)

# 🧬 6. Source Code Disclosure via MIME Misconfiguration

# 🎯 Goal:

Access source code via misconfigured MIME types.

# 🔍 Step-by-Step:

## ✅ Try accessing:

```
https://target.com/index.php.bak  
https://target.com/test.old
```
## ✅ Or view with curl:

`curl https://target.com/index.php.bak`
## ✅ If vulnerable, you’ll see:

```
<?php
$db_pass = 'admin123';
define('API_SECRET', 'abcdxyz123');
?>
```
## 📌 What You Might Find:

- Credentials in plain text
- API keys
- The entire application logic

# ☁️ 7. Open S3 Buckets / Cloud Storage

# 🎯 Goal:

Locate and dump publicly accessible cloud buckets.

# 🛠 Tools:

- `s3scanner`, `AWSBucketDump`, `s3recon`
- Bucket name lists (`buckets.txt`)

# 🔍 Step-by-Step:

## ✅ Step 1: Generate names

```
company.com  
company-dev  
company-backup
```
## ✅ Step 2: Use `s3scanner`

`s3scanner buckets.txt`
## ✅ Step 3: If open, list contents

`aws s3 ls s3://company-public-bucket/ --no-sign-request`
## 📌 What You Might Find:

- Customer data
- Logs and keys
- Backups

# 🧬 8. `.env` File Disclosure

# 🎯 Goal:

Download exposed `.env` configuration files.

# 🔍 Step-by-Step:

## ✅ Step 1: Try direct access

`curl https://target.com/.env`
## ✅ Sample Output:

```
DB_USER=root  
DB_PASSWORD=supersecret  
MAIL_KEY=sendgrid-abc123
```
## 📌 Exploitation Path:

Use these in login pages, DB tools, or for privilege escalation.

# 🕳 9. IDOR (Insecure Direct Object Reference)

# 🎯 Goal:

Access unauthorized resources via predictable object IDs.

# 🔍 Step-by-Step:

## ✅ Step 1: Log in as User A

`https://target.com/profile?id=1001`
## ✅ Step 2: Change the ID

`https://target.com/profile?id=1002`
## ✅ Step 3: Check Result

If vulnerable, you’ll see another user’s data.

## 🛠 Pro Tip:

Use Burp Suite Repeater for rapid ID fuzzing.

# ⚙️ 10. Exposed Swagger / Debug / Dev Endpoints

# 🎯 Goal:

Access internal APIs, dev tools, or debugging environments.

# 🔍 Step-by-Step:

## ✅ Step 1: Try common paths:

```
/swagger/  
/swagger-ui/  
/debug/  
/phpinfo.php  
/staging/
```
## ✅ Step 2: Use Google Dorks

```
inurl:/swagger-ui  
intitle:"phpinfo()" site:target.com
```
## ✅ Step 3: Replay or Modify API Requests

- Replay endpoints with Burp
- Extract API schema
- Inject test tokens

🔐 Stay secure. Hack ethically.

🧠 *Follow for more in-depth guides on real-world security threats and how to defend against them.*
