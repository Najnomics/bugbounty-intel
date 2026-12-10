# File Upload Bypass to Remote Code Execution (RCE) DREADPACKET

- **Source URL:** https://medium.com/@dreadpacket/file-upload-bypass-to-remote-code-execution-rce-dreadpacket-d8f7d3c8c3b6
- **Fetched from:** https://medium.com/feed/@dreadpacket
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Introduction

Hello everyone,

I’m **DREADPACKET**. I’m a cybersecurity specialist with a focus on web application penetration testing. My work involves identifying vulnerabilities, improving security, and staying ahead of emerging cyber threats.

In this write-up, I present the discovery of a critical Remote Code Execution (RCE) vulnerability in a file upload functionality. The issue was caused by insufficient validation of uploaded files, allowing manipulation of filenames and paths. By combining a double extension technique with path traversal, it was possible to bypass restrictions and upload a malicious file to an unintended location, ultimately leading to full system compromise.

### Discovery Process

The assessment began by registering a normal user account. At first glance, the application appeared to function as expected, with no obvious vulnerabilities.

While exploring the features, attention was drawn to the profile section, where users were allowed to upload a profile picture. This functionality became the primary target for testing.

As an initial step, a standard image file was uploaded using:

filename="11.png"

The upload succeeded without restrictions. Afterward, the file path was identified, confirming that uploaded files were stored and accessible within the same domain. This indicated that user-controlled files could potentially be accessed directly via the web.

### Initial Testing

To evaluate the robustness of the upload validation, the filename was modified to:

filename="11.php"

Although the file upload was accepted, it did not execute as PHP code. This suggested that some level of filtering or handling was in place, but not comprehensive enough.

Multiple bypass attempts were performed, including variations in extensions and encoding techniques however, these attempts did not initially succeed.

### Bypassing File Upload Restrictions

Further testing focused on manipulating both the filename and the request headers.

In the final attempt, the upload request was modified as follows:

Changed the Content-Type to:

application/x-php

Modified the filename to:

../11.png.php

This payload combined two important techniques:

- **Double Extension** (.png.php) to bypass extension filtering
- **Directory Traversal** (../) to move one level back from the intended upload directory

The upload was successful, confirming that the validation mechanism could be bypassed and that files could be written outside the designated directory.

### Conclusion

This vulnerability demonstrates the risks associated with improper file upload validation. Relying solely on client-controlled attributes such as filename or content type is insufficient and can be easily bypassed.

To mitigate such issues, developers should:

- Enforce strict server-side validation and file type whitelisting
- Sanitize and normalize filenames
- Store uploaded files outside the web root
- Rename files to prevent user-controlled naming
- Disable execution permissions in upload directories

Implementing these controls is essential to prevent exploitation and ensure the security of web applications.

### Contact

If you’d like to connect or learn more about my work, you can reach me at:
