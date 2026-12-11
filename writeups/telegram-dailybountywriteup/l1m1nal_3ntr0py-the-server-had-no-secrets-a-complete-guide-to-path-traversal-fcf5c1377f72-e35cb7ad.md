# The Server Had No Secrets — A Complete Guide to Path Traversal

- **Source URL:** https://medium.com/@l1m1nal_3ntr0py/the-server-had-no-secrets-a-complete-guide-to-path-traversal-fcf5c1377f72?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@l1m1nal_3ntr0py
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 14757)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*By // l1m1nal\_3ntr0py*

Imagine you walk into a library and ask the librarian for book number 218. They disappear into the back room, come out with your book, and hand it over. Simple enough.

Now imagine you ask for “the book three shelves up from where book 218 lives.” The librarian — following instructions mechanically — walks past the restricted section, climbs three shelves, and hands you the manager’s private financial records.

That’s path traversal. The librarian never questioned the request. The system just… complied.

### What Is Path Traversal?

Path traversal — also called directory traversal — is a vulnerability that lets an attacker read arbitrary files on a web server. Not just the files the application intended to share. Any file. System files. Configuration files. Credentials. Source code.

In some cases, an attacker can also **write** to files — modifying application behavior or taking full control of the server.

The vulnerability exists because web applications often construct file paths using user-supplied input — without properly validating what that input actually contains.

### The Shopping App That Showed Too Much

Here’s a real-world scenario. A shopping application displays product images like this:

\<img src="/loadImage?filename=218.png">

The server takes that filename, appends it to a base directory, and returns the file:

/var/www/images/218.png

Simple. Predictable. And completely broken.

Because an attacker doesn’t have to ask for 218.png. They can ask for this instead:

https://insecure-website.com/loadImage?filename=../../../etc/passw

NOTE - you have to gave (passwd) - not (passw). medium blocking the orignel payload

so on upcoming payloads i gave \[/passwd\] as \[/passw\]. so pls keep that in mind for upcomming payloads

“Ironically”, Medium’s own content security filter is blocking ‘**/passwd**’ the exact filename that attack targets.

\- a real world example of input filtering in action!

The server dutifully constructs the path:

/var/www/images/../../../etc/passw

Each ../ steps one level up in the directory structure:

- ../ from /var/www/images/ → /var/www/
- ../ → /var/
- ../ → / (filesystem root)

And then it reads /etc/passwd — a file containing every user account registered on the server.

The application never asked “should I be reading this?” It just read it.

On Windows the same attack uses backslashes:

filename=..\..\..\windows\win.ini

### Bypassing the Defences

Developers eventually learned about path traversal. They added filters. They stripped ../ sequences from user input. Problem solved — or so they thought.

Attackers adapted. Here’s how.

### Bypass 1 — Absolute Path

Some applications strip traversal sequences but forget that absolute paths exist:

filename=/etc/passwd

No ../ needed. Direct reference. Works when the application doesn't validate that the path starts within the expected base directory.

### Bypass 2 — Nested Traversal Sequences

When a filter strips ../ from input, it removes the sequence once — then moves on. It doesn't check what's left behind:

You send:     ....//....//....//etc/passw

Filter strips ../ from each ....//

Result: ../../../etc/passw ✅

The filter removed what it was looking for — and accidentally reconstructed exactly what the attacker needed.

....//  →  filter removes ../  →  ../  remains

Every ....// survives the filter and becomes a valid traversal sequence. Three of them step up three directories — same as the original attack.

### Bypass 3 — URL Encoding

Web servers decode URL-encoded characters before processing. Filters that operate on the raw input see encoded characters — not the actual sequences they’re looking for:

../   →   %2e%2e%2f     (URL encoded)

../ → %252e%252e%2f (double URL encoded)

../ → ..%c0%af (non-standard encoding)

../ → ..%ef%bc%8f (Unicode encoding)

The filter sees %2e%2e%2f and thinks "no traversal sequence here." The server decodes it to ../ and traverses the directory anyway.

Burp Suite’s Intruder has a built-in payload list — **Fuzzing — path traversal** — that contains all of these encoded variants ready to fire.

### Bypass 4 — Required Base Folder

Some applications check that the filename starts with an expected base directory:

"Does this path start with /var/www/images? ✅ Proceed."

The fix? Start with the required base folder, then traverse out of it:

filename=/var/www/images/../../../etc/passw

Validation passes. Traversal succeeds. The filter checked the beginning of the string and never looked at what came after.

### Bypass 5 — Null Byte Injection

Some applications require filenames to end with a specific extension like .png. The null byte %00 is a special character that means "end of string" at the operating system level. Anything after it is ignored:

filename=../../../etc/passw%00.png

The application checks — “does it end in .png? Yes! ✅ Allowed."

But the operating system reads the file path up to the null byte:

../../../etc/passw   ← this is what gets opened

.png ← this is ignored entirely

The filter was satisfied. The server read /etc/passwd.

### What Can an Attacker Actually Read?

Once path traversal is confirmed — the attack surface is everything on the filesystem the web server process has permission to read:

/etc/passwd          → All user accounts

/etc/shadow → Hashed passwords

/etc/hosts → Internal hostnames

\~/.ssh/id\_rsa → Private SSH keys

/var/www/html/config → Database credentials

/proc/self/environ → Secrets and API keys

web.config / .env → Application secrets

One file read can escalate into full server compromise — if the right file contains credentials or private keys.

### How to Actually Find It

In Burp Suite — look for any parameter that references a filename or file path:

filename=image.png

file=report.pdf

path=templates/home

page=about

Test each one with a basic traversal payload:

../../../etc/passw

If the response contains the contents of /etc/passwd — confirmed. If not — try the bypass techniques in order:

1\. /etc/passw                           (absolute path)

2. ....//....//....//etc/passw (nested sequences)

3. %2e%2e%2f%2e%2e%2f%2e%2e%2fetc/passw (URL encoded)

4. /var/www/images/../../../etc/passw (base folder bypass)

5. ../../../etc/passw%00.png (null byte)

### Prevention — Two Layers of Defence

The most secure solution is to avoid passing user-supplied input to filesystem APIs entirely. If the application doesn’t need users to specify filenames — don’t let them.

When that’s not possible — two layers:

**Layer 1 — Input validation:** Whitelist permitted values. If only filenames like 218.png should be accepted — validate against a strict pattern. Alphanumeric characters and a single file extension only.

Reject anything that contains

*→ ../ or ..\*

*→ / at the start*

*→ % (encoded characters)*

*→ null bytes (%00)*

../, ..\\, /, %, or null bytes.

**Layer 2 — Path canonicalization:** After validation, append the input to the base directory and canonicalize the resulting path using the platform’s filesystem API. Then verify the canonicalized path still starts with the expected base directory.

In Java:

File file = new File(BASE\_DIRECTORY, userInput);

if (!file.getCanonicalPath().startsWith(BASE\_DIRECTORY)) {

throw new SecurityException("Path traversal detected");

}

Canonicalization resolves all ../ sequences, symbolic links, and encoding tricks — producing the actual absolute path the operating system would use. If that path escapes the base directory — reject it.

Both layers together make path traversal practically impossible. Either alone is bypassable.

### Final Thought

Path traversal is one of the most elegant attacks in web security — not because it’s complex, but because it’s so simple. The application is doing exactly what it was programmed to do. Nobody forgot to write the file reading code. They just forgot to question the input.

The server had no secrets. It just never thought anyone would ask the wrong question.

*Written by // l1m1nal\_3ntr0py — documenting my cybersecurity journey from scratch*

*Follow my journey:*

- *🐦 Twitter:* [*@l1m1nal\_3ntr0py*](https://x.com/l1m1nal_3ntr0py)
- *🐙 GitHub:* [*l1m1nal-3ntr0py*](https://github.com/l1m1nal-3ntr0py)
- *🔓 HackerOne:* [*nithig*](https://hackerone.com/nithig)
