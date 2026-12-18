# Mutillidae Writeup

- **Source URL:** https://medium.com/@mohammedthoufeeq_25137/mutillidae-writeup-935380a3d746?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126141928/https://medium.com/@mohammedthoufeeq_25137/mutillidae-writeup-935380a3d746
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1941 (id 1941)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mutillidae Writeup

**LAB 6 Static Analysis**

**Question,**

Referring to the user-info page, which PHP file contains the source code vulnerable to SQL injection?

a. MySQLHandler.php

b. user-info.php

c. constants.php

d. index.php

e. smoothmenu.js

Identify Vulnerable Source Code

In this lab, we will identify the vulnerable source code using static analysis.

**Step 1: Inspect user-info.php**

1. Open user-info.php in a text editor.
2. Look for the variable that executes the process. In this case, it is Queryresult.
3. Note that Queryresult gets information from SQLQueryHandler.php.

**Step 2: Inspect SQLQueryHandler.php**

1. Open SQLQueryHandler.php in a text editor.
2. Look for the part of the code that gets the query string and returns it to MySQLHandler.php.
3. Take note of this code as it is the source of the vulnerability.

**Step 3: Inspect MySQLHandler.php for Sanitization Methods**

1. Open MySQLHandler.php in a text editor.
2. Look for any sanitization method in the code. In this case, there is no sanitization method present.
3. Note that the variable $Querystring is not properly sanitized, and it executes what the user types.
4. The code executes the query string by the “doexecutequery” function.

**Step 4: Confirm Vulnerable Source Code**

1. Review the code in MySQLHandler.php for the source of the vulnerability.
2. From the analysis above, we can confirm that the error is in MySQLHandler.php.
3. Therefore, the answer to identifying the vulnerable source code is MySQLHandler.php.

That’s it! You have successfully completed LAB 6 to identify the vulnerable source code using static analysis.
