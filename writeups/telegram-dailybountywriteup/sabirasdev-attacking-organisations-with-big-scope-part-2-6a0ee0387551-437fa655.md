# Attacking organisations with big scope

- **Source URL:** https://medium.com/@sabirasdev/attacking-organisations-with-big-scope-part-2-6a0ee0387551?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501115557/https://medium.com/@sabirasdev/attacking-organisations-with-big-scope-part-2-6a0ee0387551
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7574 (id 7574)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Attacking organisations with big scope: Part 2

2 min readOct 15, 2024

Dorking/Google hack would be a lot more interesting & creative when using your own creative dorks . So, dorking and web fuzzing were the last two topics left from my last article, “[Attacking Organisations with big scope:part 1](/@sabirasdev/attacking-organisation-with-big-scope-part-1-631fdc00e973)”.

## WEB FUZZING:

- Create custom wordlist for the application
- gather all urls you can find of the target using katana, [gau(getallurls)](https://github.com/lc/gau) and others. Save all into one file(nba or any\_name) and sort uniq
- Now, run LinkFinder on all of the URLs : https://github.com/Gerbenjavado/LinkFinder
- Finally, sort uniq URLs + Endpoints found LinkFinder and crawling and create the wordlist.
- Fuzzing all subdomains/IPs of the org with this wordlist.

`cat nba output | tr "/" "\n" | sort -u | more`
- Keep adding new paths/file names found.

Brute force using FFUF , crawl using katana, use archives such as waybackmachine & use URL shortners


## Dorking/Google Hack:

- Be creative when using dorks
- Use multiple search engines ( Google, Duck, Bing etc)
- Create your own dorks

Some powerful yet less known dorks:

1. site:\*\<example>\* ( The dork will match any domain or subdomain that contains the word “example”.)
2. site:example>\* (powerful less known dorks)
3. site:\*\<example.\*>\*
4. site:\*\<\*example\*>\*
5. site:\*example.\* (The dork will match any subdomain and any top-level domain associated with Example.)

“site:” This operator restricts the search result to a specific site or domain.

Here, “example” would be your target domain name such as “nba.com” ,“nba”, ”nba2k” etc.
