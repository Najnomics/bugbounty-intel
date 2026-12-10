# Remote Code Execution via Web Shell Upload Explained

- **Source URL:** https://medium.com/@majid.404.pk/remote-code-execution-via-web-shell-upload-explained-portswigger-file-upload-lab-walkthrough-2181ecbfa848
- **Fetched from:** https://medium.com/feed/@majid.404.pk
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15043 (id 15043)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Platform:** PortSwigger Web Security Academy **Category:** File Upload **Difficulty:** Apprentice **Status:** ✅ Solved

### Background

A file upload feature becomes remote code execution when three conditions coincide: the application accepts executable file types, stores the upload somewhere web-accessible, and the server *executes* files from that location instead of just serving them. Then an “avatar image” that is actually a PHP script is not stored as data — it is installed as a program, and visiting its URL runs it with the web server’s privileges. This lab is the pure form of the bug: the upload performs no validation at all.

### Lab Objective

The site’s image upload function stores files on the server without validating them. Upload a basic PHP web shell, use it to read the file /home/carlos/secret, and submit the secret via the lab banner.

**Provided resources:** your account wiener:peter.

### Walkthrough

#### Step 1: Log In and Find the Upload

Log in and open your account page. It offers an avatar upload — the vulnerable function.

#### Step 2: Write a One-Line Web Shell

Create a small PHP file whose entire job is to print the target file’s contents:

`<?php echo file_get_contents('/home/carlos/secret'); ?>`
Save it with a .php extension. No disguise is needed here - nothing will check what the file claims to be.

#### Step 3: Upload the Shell and Trigger It

Upload the PHP file through the avatar form. It is accepted without complaint. Uploaded avatars are stored under a predictable, web-accessible path, so request the file’s URL (the upload request and the file’s location are visible in Burp’s history): the server executes the PHP instead of downloading it, and the response body is the contents of /home/carlos/secret - the secret itself, printed by your shell.

#### Step 4: Submit the Secret

Copy the secret from the response and submit it using the button in the lab banner. The lab is solved.

### Key Takeaways

- Unrestricted upload + web-accessible storage + server-side execution of that directory equals RCE; removing any one of the three breaks the chain.
- The shell needed no cleverness — a single line reading one file — because there was no control to bypass. Severity here is set by the *absence* of defenses, not by payload sophistication.
- Uploaded files must be treated as hostile content from the moment they arrive, even when the feature (“just an avatar”) sounds harmless.

### Remediation

Validate uploads on the server against an allowlist of genuinely needed types, verifying the file’s actual content rather than its name or declared type; rename stored files to server-generated names; and, most importantly, store uploads outside the web root (or in a location where script execution is disabled) so that even a successful malicious upload can never be executed.

*Originally published at https://github.com.*
