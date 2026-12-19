# I Found the Admin Panel. Then I Owned Everything.

- **Source URL:** https://medium.com/@youssefawad1357/i-found-the-admin-panel-then-i-owned-everything-95f6d367060a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251010173142/https://medium.com/@youssefawad1357/i-found-the-admin-panel-then-i-owned-everything-95f6d367060a
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11225 (id 11225)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I Found the Admin Panel. Then I Owned Everything.

Hello Everyone, my name is youssef, a part-time bug bounty hunter.

Recently, Recently, I set my sights on **Ricoh USA, Inc.,** one of the world’s largest manufacturers of printers, cameras, and scanners, as a target, which was a wide scope and very juicy.

## **Summary**

So in this write-up, I will talk about a critical misconfiguration that led me to access all the products and users' data with the capability of doing all the CRUD (Create, Read, Update, Delete) operations on them.

## **Story**

After I have collected the subdomains through this command

`subfinder -all -recursive -d ricoh.com > sundomains.txt`
And after some filtration, I got *11k subdomains, then I started to get the alive subs from them using httpx until I got like 2k subdomains.*

But I didn’t stop the enumeration here because  has a large scope, and at the same time, here’s where it got frustrating: **most responses were 403 Forbidden or 404 Not Found**.

So I started to get more subdomains from [securitytrails.com](https://securitytrails.com) using this curl command


```
curl --request GET \
  --url https://api.securitytrails.com/v1/history/ricoh.com/dns/a \
  --header 'APIKEY: api.key.here' \
  --header 'Accept: application/json'
```
**until I got more different subdomains but still they give me 403 and 401**👎

**Game Changer:**

So I decided to probe all the possible ports on all these targets to get the open ports, hoping it would give me different responses using **rustscan**


 `rustscan -a domains.txt -r 1-65535`
After that, I got an interesting IP (**internal admin interface**) working on **port 9000** with a simple, old, and likely forgotten.

After that, my hands rode me as usual to try **admin: admin**


**I had full administrative access to Complete User Database and Product Management System and Full CRUD Capabilities.**


## **Impact:**

1- Complete exposure of user and customer data.

2- Attackers gain full administrative privileges, enabling them to manipulate or delete users and perform unauthorized actions.

3- Potential for complete platform takeover.

Keep Hunting 🫵
