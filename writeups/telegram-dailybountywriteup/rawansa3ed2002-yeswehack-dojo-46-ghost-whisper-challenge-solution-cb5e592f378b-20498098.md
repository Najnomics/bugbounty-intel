# YesWeHack Dojo 46

- **Source URL:** https://medium.com/@rawansa3ed2002/yeswehack-dojo-46-ghost-whisper-challenge-solution-cb5e592f378b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251231104204/https://medium.com/@rawansa3ed2002/yeswehack-dojo-46-ghost-whisper-challenge-solution-cb5e592f378b
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12200 (id 12200)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# YesWeHack Dojo 46: Ghost Whisper Challenge Solution

3 min read3 days ago

## Description

The application executes user supplied text within a shell pipeline in an unsafe manner. Input normalization and sanitization are performed in an incorrect order, allowing certain Unicode characters to bypass the filter and be interpreted by the shell. This enables an attacker to terminate the intended command and inject arbitrary shell commands.

## Observation

- found an unsafe use of a shell pipeline that allows command injection. The code builds a shell command using whisperMsg and runs it with os.popen

`with os.popen(f"echo -n '{whisperMsg}' | hexdump") as stream:`
- The application attempts to sanitize single quotes with this line

`whisperMsg = unicodedata.normalize("NFKC", whisperMsg.replace("'", "_"))`
- The code first replaces `'` with `_` and then normalizes Unicode width and compatibility (NFKC).
- which may convert full-width characters to ASCII equivalents ***(for example: ａｌｅｒｔ(1) → alert(1))***.
- Because Unicode normalization happens after a replacement step, certain Unicode characters (including some quote-like glyphs), may bypass the intended replacement and end up interpreted by the shell.

## Exploitation

- By injecting `＇`in input string get syntax error: a visually similar quote character (a homoglyph), NOT the ASCII single-quote U+0027. Use a homoglyph generator to produce such characters`＇`these look like `'` but have different Unicode code points.
- the previous input bypasses the `replace("'", "_")` step. Because `.replace()` only matches the ASCII single-quote (U+0027), the homoglyph remains unchanged after this call.
- The code then calls `unicodedata.normalize("NFKC", ...)`. This normalization step map the homoglyph to the canonical ASCII single-quote (U+0027).
- After normalization, the resulting string contains an ASCII single-quote that was not removed by the earlier replacement. At this point `whisperMsg` contains a quote that will be interpolated into the shell command.

- Adding `#` for comment the residue of command, it runs correctly:

- Terminate the original command with a `;` then append and execute arbitrary commands.

- know from setting that flag in environment:

## POC

- Use command `env` that revealing environment variables.
- Inject the payload `＇; env #`

- Wow! Getting Flag :`FLAG{Gh0s7_S4y_BOOO000oooo}`

## Risk

- Remote code execution : Successful exploitation allows arbitrary command execution in the application context.

## Remediation

- If user input must be passed to a shell, ensure a strict canonicalization policy and escape or validate input against an explicit allowlist of safe characters after normalization. Perform normalization first, then validate or escape.
