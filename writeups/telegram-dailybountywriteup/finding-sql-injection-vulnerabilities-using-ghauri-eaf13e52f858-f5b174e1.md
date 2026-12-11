# Finding SQL injection vulnerabilities using Ghauri

- **Source URL:** https://secblogs.medium.com/finding-sql-injection-vulnerabilities-using-ghauri-eaf13e52f858?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250312174631/https://secblogs.medium.com/finding-sql-injection-vulnerabilities-using-ghauri-eaf13e52f858
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/687 (id 687)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
If you are familiar with sqlmap then you might want to give this tool a try. Ghauri is an advanced SQL injection tool used to automate the process of detecting and exploiting SQL injection bugs.

## How to install

Run the following commands in the terminal:

\>git clone [https://github.com/r0oth3x49/ghauri.git](https://github.com/r0oth3x49/ghauri.git)

\>cd ghauri/

\>python3 -m pip install — upgrade -r requirements.txt

\>python3 setup.py install


## Usage

ghauri — help

ghauri [http://www.site.com/vuln.php?id=1](http://www.site.com/vuln.php?id=1) — dbs
