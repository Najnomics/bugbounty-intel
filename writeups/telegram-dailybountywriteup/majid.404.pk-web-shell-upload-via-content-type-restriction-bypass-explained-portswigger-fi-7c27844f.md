# Web Shell Upload via Content-Type Restriction Bypass Explained

- **Source URL:** https://medium.com/@majid.404.pk/web-shell-upload-via-content-type-restriction-bypass-explained-portswigger-file-upload-lab-4e4a88b955ae
- **Fetched from:** https://medium.com/feed/@majid.404.pk
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15044 (id 15044)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Web Shell Upload via Content-Type Restriction Bypass Explained: PortSwigger File Upload Lab Walkthrough

**Platform:** PortSwigger Web Security Academy **Category:** File Upload **Difficulty:** Apprentice **Status:** ✅ Solved

### Background

In a multipart upload, every file part carries a Content-Type header that the *client* supplies - it is a claim, not a measurement. An application that decides "is this an image?" by reading that header is asking the uploader to grade their own homework. The fix-free version of the check looks convincing from the UI (real rejections happen), but anyone with a proxy can keep the malicious file and simply rewrite its declared type to an allowed one. The server, meanwhile, still stores and executes the file according to its .php extension.

### Lab Objective

The image upload function tries to block unexpected file types, but its check relies on user-controllable input. Upload a basic PHP web shell, read /home/carlos/secret with it, and submit the secret via the lab banner.

**Provided resources:** your account wiener:peter.

### Walkthrough

### Step 1: Log In and Try the Shell Directly

Log in and open the avatar upload on your account page. Prepare the same one-line PHP shell that reads the target file, and first try uploading it as-is: the application rejects it, stating that only PNG or JPG images are allowed. So a check exists — the question is what it actually inspects.

### Step 2: Inspect the Upload Request in Burp

Repeat the upload with Burp intercepting. The multipart request shows the file part’s metadata: the filename ends in .php and the part declares its own Content-Type. The rejection keys off that declared type - a value *you* control in the request.

### Step 3: Lie About the Content-Type

While the request is intercepted, change nothing about the file itself — same .php filename, same PHP code - but rewrite the part's declared type to an allowed image type:

Content-Disposition: form-data; name="avatar"; filename="shell.php"

Content-Type: image/png

Forward the request. This time the upload is accepted: the check believed the header. And because the stored file keeps its .php name in the web-accessible avatars directory, requesting its URL executes it - the response prints the contents of /home/carlos/secret. Submit the secret via the lab banner. The lab is solved.

### Key Takeaways

- A Content-Type header in an upload is attacker-controlled metadata. Any security decision based on it alone is decorative.
- Compare what rejected the request with what the server later trusts: here the *check* used the header, but *execution* used the file extension — the mismatch is the vulnerability.
- Intercepting one failed upload tells you exactly which field the validator reads; that is always the first diagnostic step when an upload is refused.

### Remediation

Determine file type from the file’s actual bytes (magic-byte/content inspection) on the server, enforce an extension allowlist, and store uploads with generated names outside executable locations. Client-supplied headers and filenames should never influence either the validation outcome or how the stored file is later handled.

*Originally published at https://github.com.*
