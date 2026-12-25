# Finding more subdomains

- **Source URL:** https://medium.com/@sangamahesh650/finding-more-subdomains-1f5221e79310?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240819174345/https://medium.com/@sangamahesh650/finding-more-subdomains-1f5221e79310
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6863 (id 6863)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Finding more subdomains

finding subdomains from crt.sh

**curl -s “https://crt.sh/?q=%25.target.com&output=json" | jq -r ‘\[\].name\_value| sed ‘s/\\\*\.//g’ | sort -u**

**curl -s https://crt.sh/\?q\=\amazon.com\&output\=json | jq -r ‘.\[\].name\_value’ | grep -Po ‘(\w+\.\w+\.\w+)$’ | anew crt-amzon.com**

from certspotter

**curl -s “https://api.certspotter.com/v1/issuances?domain=target.com&include\_subdomains=true&expand=dns\_names" | jq .\[\].dns\_names | grep -Po “((\[\w.-\]\*)\.(\[\w\]\*)\.(\[A-z\]))\w+” | sort -u**

from archive

**curl -s “http://web.archive.org/cdx/search/cdx?url=\*.target.com/\*&output=text&fl=original&collapse=urlkey" | sed -e ‘s\_https\*://\_\_’ -e “s/\/.\*//” | sort -u**

from jldc

**curl -s “https://jldc.me/anubis/subdomains/target.com" | grep -Po “((http|https):\/\/)?((\[\w.-\]\*)\.(\[\w\]\*)\.(\[A-z\]))\w+” | sort -u**

**curl -s “**

[**https://jldc.me/anubis/subdomains/indrive.com**](https://jldc.me/anubis/subdomains/indrive.com)

**" | jq -r ‘.’ | grep -o “\w.\*indrive.com”**

from hackertarget

**curl -s “https://api.hackertarget.com/hostsearch/?q=indrive.com"**

from alienvault

**curl -s “https://otx.alienvault.com/api/v1/indicators/domain/tesla.com/url\_list?limit=100&page=1" | grep -o ‘“hostname”: \*”\[^”\]\*’ | sed ‘s/”hostname”: “//’ | sort -u**

from subdomaincenter

**curl “https://api.subdomain.center/?domain=target.com" | jq -r ‘.\[\]’ | sort -u**

from rapiddns

**rapiddns(){ curl -s “**

[**https://rapiddns.io/subdomain/$1?full=1**](https://rapiddns.io/subdomain/$1?full=1)

**" \
 | grep -oE “\[\.a-zA-Z0–9-\]+\.$1” \
 | sort -u
}
rapiddns tesla.com**

**Note**: **use manual way to find subdomains from virustotal**

[https://www.virustotal.com/gui/home/search](https://www.virustotal.com/gui/home/search)

copy that subdomains and paste those on your subs file**\[use only manual way to find subs from virustotal\]**

## lets see how we can find more subdomains from github

**manual:**

go to this below given link replace freshworks which domain you want

you can see the results like this

open all the repositories one by one to find subdomains

**automation:**

use this tool to automate this process to find subdomains from github and gitlab

thankyou..

JAISHREERAM
