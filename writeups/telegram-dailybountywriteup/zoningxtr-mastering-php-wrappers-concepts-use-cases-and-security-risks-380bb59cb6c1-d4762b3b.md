# Mastering PHP Wrappers

- **Source URL:** https://medium.com/@zoningxtr/mastering-php-wrappers-concepts-use-cases-and-security-risks-380bb59cb6c1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251125225607/https://medium.com/@zoningxtr/mastering-php-wrappers-concepts-use-cases-and-security-risks-380bb59cb6c1
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9765 (id 9765)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🧵 Mastering PHP Wrappers: Concepts, Use Cases, and Security Risks

By

D*isclaimer: This content is for educational purposes only. The author is not responsible for any use or misuse of the information provided. You are solely responsible for your actions. Always act ethically and ensure you have proper authorization.*

## 🔍 What are PHP Wrappers?

### ✅ PHP Wrappers

These are **stream wrappers** that allow you to use different protocols and resources like files, HTTP, FTP, and more with PHP functions such as `fopen()`, `file_get_contents()`, etc, In other way these are used for allowing the PHP Functions to deal with Data Streams.

### Common PHP wrappers include:

- `file://` — Access local filesystem.
- `http://` — Fetch content over HTTP.
- `https://` — Same over HTTPS.
- `ftp://` — FTP resources.
- `php://` — Access to I/O streams (`php://input`, `php://memory`, etc).
- `data://` — Base64-encoded data stream.
- `zip://` — Access contents inside zip files.
- `phar://` — PHP Archive files (can be abused if not secured).
- `glob://` — Pattern matching with file paths (limited usage).
- `expect://` — Execute system commands (highly dangerous; often disabled).

💥 **Security risk**: These wrappers are **heavily used in SSRF, LFI, RFI, and file upload vulnerabilities**.

## 📋 Common PHP Wrappers, Use Cases, & Examples

## 1. `file://` – Local File Access

- **Default** wrapper (often implicit).
- Reads files from the server’s local filesystem.

`php``$content = file_get_contents("file:///etc/passwd");`
**Use Case:** Reading internal config files, templates.

**Risk:** Can be used in **LFI (Local File Inclusion)** or **SSRF** attacks.

## 2. `http://` & `https://` – Remote URL Access

- Makes HTTP requests to external/remote resources.

`php``$html = file_get_contents("http://example.com/data.json");`
**Use Case:** APIs, remote file reads.

**Risk:** Used in **SSRF**, **RFI**, or insecure remote includes.

## 3. `ftp://` – FTP File Access

- Reads/writes data to/from FTP servers.

`php``$ftp = fopen("ftp://username:password@ftp.example.com/file.txt", "r");`
**Use Case:** Auto-fetching files from external FTP.

**Risk:** Credentials exposure, injection.

## 4. `php://` – I/O Streams

Includes many internal PHP stream sources:

`php``$input = file_get_contents("php://input");`
**Risk: Remote Code Execution (RCE)** if used with `include()`.

## 5. `data://` – Base64 Encoded Input

`php``$data = file_get_contents("data://text/plain;base64,SGVsbG8gd29ybGQ=");`
**Use Case:** Embedding base64-encoded resources in code.

**Risk:** Not common, but can aid evasion or stealthy payloads.

## 6. `zip://` – Zip Archive Stream

`php``$content = file_get_contents("zip://archive.zip#file.txt");`
**Use Case:** Reading specific files inside a ZIP archive.

## 7. `phar://` – PHP Archive Access

`php``$code = file_get_contents("phar://malicious.phar/index.php");`
**Use Case:** Packaging libraries or apps.

**Risk: RCE via deserialization** — attackers can inject objects in PHAR metadata.

## 8. `glob://` – Pattern Matching

`php````
foreach (glob("glob://*.txt") as $file) {
    echo file_get_contents($file);
}
```
**Use Case:** Iterating over matched files.

## 9. `expect://` – System Command Execution

`php``file_get_contents("expect://ls");`
**Use Case:** Rare, very dangerous.

**Risk: Code execution**, often disabled by default.

## 💥 Security Implications

PHP wrappers can be powerful, but **also dangerous** when used with **user-controlled input**.

## Common Attacks:

## 🔧 Real-World Exploit Example

## 🧪 Example: SSRF with Wrappers

`php``file_get_contents("http://localhost:8080/");  // SSRF via http:// wrapper`
## 📂 Local File Disclosure:

`php``file_get_contents("file:///etc/passwd");`
## 🎩 Exploit with `php://input`

`php``include("php://input"); // Dangerous if attacker can POST PHP code`
## 🛡️ How to Mitigate Wrapper-Based Attacks

## ✅ Best Practices:

- **Never pass user input** directly to wrapper functions.
- Use **whitelisting** for allowed URLs/paths.

Disable unused wrappers:

```
allow_url_fopen = Off 
allow_url_include = Off
```
- Validate protocols: `parse_url($url)['scheme']`
- Disable dangerous wrappers (`expect://`) if not needed.

## 📌 Advantages of PHP Wrappers

## ✅ Use Case Example: Safe File Fetcher

`php````
function safe_get_contents($url) {
    $allowed_schemes = ['http', 'https'];
    $parsed = parse_url($url);
    
    if (!in_array($parsed['scheme'], $allowed_schemes)) {
        throw new Exception("Invalid URL scheme.");
    }
    
    return file_get_contents($url);
}
```
## 📚 Tools for Static Testing of Wrapper Misuse

**Semgrep**

`semgrep --config p/php-security ./myapp/`
## 🧪 Tools for Dynamic Testing

- **Burp Suite** (manual SSRF/LFI testing)
- **OWASP ZAP**
- **custom SSRF payloads** in request parameters to test wrapper behavior.

## 🎯 Conclusion

**PHP Wrappers** are like portals in the filesystem and network space — powerful, flexible, but potentially **very dangerous** if unguarded.

Mastering them means you gain:

- Cleaner code
- Better performance
- Stronger security posture

But misuse them, and you might unintentionally expose your server’s internals to the world.
