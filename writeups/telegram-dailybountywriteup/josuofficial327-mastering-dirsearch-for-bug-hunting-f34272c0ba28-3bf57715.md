# Mastering Dirsearch for Bug Hunting

- **Source URL:** https://medium.com/@josuofficial327/mastering-dirsearch-for-bug-hunting-f34272c0ba28?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241101165837/https://medium.com/@josuofficial327/mastering-dirsearch-for-bug-hunting-f34272c0ba28
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6899 (id 6899)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mastering Dirsearch for Bug Hunting

INTRODUCTION

In bug bounty hunting, uncovering hidden directories and files is crucial. Dirsearch, a powerful command-line tool, helps brute-force directories and files on web servers, revealing hidden paths that may contain vulnerabilities.

INSTALLATION

**Install Dirsearch with the following commands in Linux:**

*git clone https://github.com/maurosoria/dirsearch.git*

*cd dirsearch*

*pip install -r requirements.txt*

BASIC USAGE

**A basic Dirsearch command:**

*python3 dirsearch.py -u http://target.com -e php,html,js*

# Advanced Commands

CUSTOM WORDLIST

Use a tailored wordlist:

*python3 dirsearch.py -u http://target.com -w /path/to/wordlist.txt*

RECURSIVE BRUTEFORCING

Explore discovered directories recursively:

*python3 dirsearch.py -u http://target.com -r*

INCLUDING AND EXCLUDING STATUS CODE

Including specific status codes, like 403:

*python3 dirsearch.py -u http://taget.com -i 403*

Excluding specific status code like 4033:

*python3 dirsearch.py -u http://target.com -x 403*

DELAY BETWEEN REQUEST

Set a delay to avoid rate limiting:

*python3 dirsearch.py -u http://target.com – delay=2*

RANDOM USER-AGENT

Evade detection with random user-agent strings:

*python3 dirsearch.py -u http://target.com – random-agent*

SAVING OUTPUT

Save your results for later analysis:

*python3 dirsearch.py -u http://target.com -o output.txt*

Dirsearch is essential for discovering hidden web paths. By using its advanced features, you can uncover vulnerabilities more effectively. Always use Dirsearch responsibly and within the scope of your engagement policy. Happy hunting!

Thanks for reading…..

Check out my LinkedIn: https://www.linkedin.com/in/josekutty-kunnelthazhe-binu-9b484429b/

#dirsearch

#bughunting

#ethicalhacking

#securityresearcher

#bugbountyhunting

#directorybruteforcing

#hacktheworld
