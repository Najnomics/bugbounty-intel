# Bug Bounty Google Dorks

- **Source URL:** https://medium.com/@shamzen96/bug-bounty-google-dorks-3af9c763de61?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250416174436/https://medium.com/@shamzen96/bug-bounty-google-dorks-3af9c763de61
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9380 (id 9380)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Google Dorks

**General Dorks (Recon & Asset Discovery)**

➢ site:target.com

➢ site:\*.target.com

— Use with tools like gau, waybackurls after.

**Sensitive Files and Configs**

➢ site:target.com ext:env | ext:json | ext:yaml | ext:xml “api\_key” | “password”

➢ site:target.com inurl:wp-content/uploads intitle:index.of

➢ site:target.com ext:log | ext:bak | ext:old

➢ site:target.com inurl:config

**Open Admin Panels / Dashboards**

➢ site:target.com intitle:”admin panel”

➢ site:target.com inurl:admin | inurl:dashboard

➢ site:target.com intitle:”login” inurl:admin

**Testing Endpoints / Dev Leftovers**

➢ site:target.com inurl:/test | inurl:/staging | inurl:/dev

➢ site:target.com inurl:.git

➢ site:target.com ext:swp | ext:swo | ext:bak

**Open Directories / File Listings**

➢ site:target.com intitle:”index of /”

➢ site:target.com intitle:”index of” + “parent directory”

**Exposed Credentials & Keys**

➢ site:target.com “Authorization: Bearer”

➢ site:target.com “API\_KEY=”

➢ site:target.com “aws\_access\_key\_id”

**Subdomain Enum via Google**

➢ site:\*.target.com -www.target.com

**Backup Files & Source Code**

➢ site:target.com ext:sql | ext:db

➢ site:target.com ext:zip | ext:tar | ext:gz

➢ site:target.com ext:php\~ | ext:php.bak | ext:php.save

**BONUS: Exploit-specific Dorks (For known CVEs)**

- Wanna get spicy with bounty programs using old software?

➢ inurl:”/wp-content/plugins/revslider” “Slider Revolution”

➢ inurl:”/phpmyadmin” “phpMyAdmin”

➢ inurl:”/vendor/phpunit/” “PHPUnit” ext:php

- Match these up with CVEs you’re hunting for. Stack it with Shodan or Censys and you’re a recon god.
- **Tips:-**

• Always check scope of the program first — respect boundaries.

- Combine dorks with waybackurls, gau, Subfinder, Nuclei, dirsearch, etc.

• Use site:\*. smartly to spider org-wide infra.

- Think like a dev. Hunt like a wolf
