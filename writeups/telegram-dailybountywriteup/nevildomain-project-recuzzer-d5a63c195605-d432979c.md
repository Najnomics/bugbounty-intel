# Project

- **Source URL:** https://medium.com/@nevildomain/project-recuzzer-d5a63c195605?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502150428/https://medium.com/@nevildomain/project-recuzzer-d5a63c195605
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8903 (id 8903)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Project : Recuzzer

Recuzzer is a python based project that is useful for penetration testers, bug hunters and CTF players. This tool is used for sub-directory fuzzing purposes but with a twist. While most of the normal fuzzers just identifies a single sub-directory of a target recuzzer can fuzz for sub-directories of the sub directories in a single run of the tool. 

*Example :* 

Target : redacted.com

Normal Fuzzers Single Run Output :

redacted.com/admin

Recuzzer Single Run Output :

redacted.com/admin

redacted.com/admin/login.html

redacted.com/admin/robots.txt/sitemap

**Get the tool from** *Github*

## Usage :

1\] Install the tool from github using provided commands

Flags Used :

-u : For URL

-w : For wordlist

-r : For the status code for recursively fuzzing. Only domains with this status code are fuzzed recursively.

-c : Depth for recursively fuzzing, i.e. up to what number of subdirectories does the tool have to fuzz

-o : Output path.

2\] We can run the tool on a target URL

We can also run the tool for a list of target

Give it a try…
