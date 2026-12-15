# Null Byte Injection Attack

- **Source URL:** https://medium.com/@adhamhashem2024/null-byte-injection-attack-a01de121e376?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250425210854/https://medium.com/@adhamhashem2024/null-byte-injection-attack-a01de121e376?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9459 (id 9459)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Null Byte Injection Attack

Null byte injection is an attack technique that exploits applications or systems that improperly handle null bytes (\0 or %00). A null byte is a control character with the ASCII value 0, often used in programming languages like C/C++ to mark the end of a string. Attackers leverage this to manipulate string handling, bypass security checks, or access restricted resources.

# How It Works

In languages like C, a null byte terminates a string. If an application uses a C-based backend but interacts with a frontend or script (e.g., PHP, Perl) that doesn’t treat null bytes as string terminators, an attacker can inject %00 to truncate input. This can lead to unintended behavior, such as:

- **Bypassing file extension checks**: For example, uploading malicious.php%00.jpg might trick a system into treating it as a .jpg file, but the server processes malicious.php.
- **Directory traversal**: Injecting ../../etc/passwd%00 might allow reading sensitive files by truncating the path.
- **SQL injection**: In rare cases, null bytes can disrupt query parsing.

# Example

Suppose a web app checks file uploads for .jpg extensions:

`if (substr($_FILES['file']['name'], -4) === '.jpg') { move_uploaded_file($_FILES['file']['tmp_name'], 'uploads/' . $_FILES['file']['name']); }`

An attacker uploads shell.php%00.jpg. The PHP code sees the .jpg suffix and allows the upload, but the server may interpret shell.php as a PHP script, enabling code execution.

# Vulnerabilities

Null byte injection typically occurs in:

- **File inclusion vulnerabilities**: Local File Inclusion (LFI) or Remote File Inclusion (RFI).
- **Improper input sanitization**: Failing to strip or encode null bytes.
- **Legacy systems**: Older versions of PHP (pre-5.3), C-based apps, or misconfigured servers.

# Mitigation

1. **Sanitize Inputs**: Remove or escape null bytes (\0, %00) from user input.
2. **Use Safe String Handling**: Avoid C-style string functions prone to null byte issues.
3. **File Validation**: Check file types using MIME types, not just extensions.
4. **Update Software**: Modern languages and frameworks (e.g., PHP 5.3+) handle null bytes better.
5. **Web Application Firewalls (WAFs)**: Detect and block %00 in requests.

Null byte injection was more prevalent in older systems, especially PHP apps before 2010. Modern frameworks and stricter input handling have reduced its prevalence, but legacy systems or poorly coded apps remain vulnerable.
