# Bug Hunting Methodology

- **Source URL:** https://medium.com/@phirojshah20/bug-hunting-methodology-a-comprehensive-guide-619978852f89?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250103214955/https://medium.com/@phirojshah20/bug-hunting-methodology-a-comprehensive-guide-619978852f89
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8311 (id 8311)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Hunting Methodology: A Comprehensive Guide

Bug hunting is an intricate process that requires persistence, knowledge, and the right tools. This guide outlines a detailed methodology for discovering vulnerabilities, supplemented by useful tools and commands to streamline the process. Let’s dive in!

# 1. Setup and Initialization

## Create and Navigate to a Directory

```
mkdir example
cd example
```
# 2. Subdomain Enumeration

## Using Subfinder

Tool Installation: [Subfinder](https://github.com/projectdiscovery/subfinder)

```
subfinder -d example.com -all -recursive > subdomain1.txt
cat subdomain1.txt | wc -l
```
## Using crt.sh

Tool Installation: [crt.sh](https://github.com/aungsanoo-usa/crt.sh)

```
cd crt.sh
./crt.sh
```
## Using jq with crt.sh

Tool Installation:

`sudo apt install -y jq`
Command:

`curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u > subdomain2.txt`
Combine Results:

`cat subdomain1.txt subdomain2.txt > subdomains.txt`
# 3. Port Scanning

## Using Naabu

Tool Installation: [Naabu](https://github.com/projectdiscovery/naabu)

`naabu -list subdomains.txt -c 50 -nmap-cli 'nmap -sV -sC' -o naabu-full.txt`
# 4. Subdomain Status Check

## Using httpx-toolkit

Tool Installation:

`sudo apt install httpx-toolkit`
Command:

```
cat subdomains.txt | httpx-toolkit -ports 80,443,8080,8000,8888 -threads 200 > subdomains_alive.txt
cat subdomains_alive.txt | wc -l
```
# 5. URL Discovery

## Using Katana

Tool Installation: [Katana](https://github.com/projectdiscovery/katana)

`katana -u subdomains_alive.txt -d 5 -kf -jc -fx -ef woff,pdf,css,png,svg,jpg,woff2,jpeg,gif,svg -o allurls.txt`
## Search for Sensitive Files

`cat allurls.txt | grep -E "\.txt|\.log|\.cache|\.secret|\.db|\.backup|\.yml|\.json|\.gz|\.rar|\.zip|\.config"`
## Identify SQL Injection Points

`cat allurls.txt | grep -E ".php|.asp|.aspx|.jspx|.jsp" | grep '=' | sed 's/=.*$/=/' | sort | uniq > bsqli.txt`
# 6. XSS and Parameter Discovery

## Using Gxss and Kxss

Tool Installation: [Gxss](https://github.com/KathanP19/Gxss) | [Kxss](https://github.com/Emoe/kxss)

`cat allurls.txt | Gxss | kxss | grep -oP '^URL: \K\S+' | sed 's/=.*$/=/' | sort -u > xss.txt`
# 7. Open Redirect and LFI Discovery

## Using gf

Tool Installation: [gf](https://github.com/tomnomnom/gf)

```
cat allurls.txt | gf or | sed 's/=.*$/=/' | sort -u > open_redirect.txt
cat allurls.txt | gf lfi | sed 's/=.*$/=/' | sort -u > lfi_output.txt
```
# 8. Vulnerability Testing

## Using loxs

Tool Installation: [loxs](https://github.com/coffinxp/loxs)

```
cd loxs
python3 loxs.py
```
Select payloads and URLs for testing.

## Find Secrets in JavaScript Files

Tool Installation: [SecretFinder](https://github.com/m4ll0k/SecretFinder)

```
cat allurls.txt | grep -E "\.js$" > js.txt
python3 SecretFinder.py -i js.txt -o secret.txt
```
# 9. Advanced Vulnerability Scanning

## Using Nuclei

Tool Installation: [Nuclei](https://github.com/projectdiscovery/nuclei)

```
cat js.txt | nuclei -t /home/aung/nuclei-templates/http/exposures/
echo www.example.com | katana -ps | grep -E "\.js$" | nuclei -t /home/aung/nuclei-templates/http/exposures/ -c 30
```
# 10. Directory Bruteforcing

## Using dirsearch

Tool Installation:

`sudo apt install dirsearch`
Command:

`dirsearch -u https://www.example.com -e conf,config,bak,backup,swp,old,db,sql,asp,aspx,aspx~,asp~,py,py~,rb,rb~,php,php~,bak,bkp,cache,cgi,conf,csv,html,inc,jar,js,json,jsp,jsp~,lock,log,rar,old,sql,sql.gz,http://sql.zip,sql.tar.gz,sql~,swp,swp~,tar,tar.bz2,tar.gz,txt,wadl,zip,.log,.xml,.js.,.json`
# 11. Subdomain Takeover Detection

## Using Subzy

Tool Installation: [Subzy](https://github.com/PentestPad/subzy)

`subzy run --targets subdomains.txt --verify_ssl`
# 12. CORS Misconfiguration

## Using Corsy

Tool Installation: [Corsy](https://github.com/s0md3v/Corsy)

`python3 corsy.py -i subdomains_alive.txt -t 10 --headers "User-Agent: GoogleBot\nCookie: SESSION=Hacked"`
# 13. Shortened URLs and Payload Delivery

## Using ShortScan

Tool Installation: [ShortScan](https://github.com/bitquark/shortscan)

`shortscan https://example.com/ -F`
# Conclusion

This comprehensive bug-hunting methodology equips you with the tools and techniques needed to uncover vulnerabilities effectively. By following these steps and using the recommended tools, you can conduct thorough penetration tests and improve the security posture of your target systems.

Happy Hunting!
