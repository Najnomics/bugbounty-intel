# My Recon methodology for Bug bounty Hunting

- **Source URL:** https://medium.com/@curiouskhanna/my-recon-methodology-for-bug-bounty-hunting-0cfbd603cfac?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821234434/https://medium.com/@curiouskhanna/my-recon-methodology-for-bug-bounty-hunting-0cfbd603cfac
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10378 (id 10378)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My Recon methodology for Bug bounty Hunting

Hey guys, today I want to share my recon step which I do whenever I perform any bug hunting on new target.

# # Step 1: Discover subdomains

subfinder -d example.com -o subs.txt

# # Step 2: Use amass to gather more subdomains

amass enum -d example.com -o amass\_subs.txt

# # Step 3: Combine and deduplicate subdomains

cat subs.txt amass\_subs.txt | sort -u > all\_subs.txt

# # Step 4: Use httpx-toolkit to check live URLs

cat all\_subs.txt | httpx-toolkit -o url.txt

# # Step 5: Use waybackurls to find archived URLs

cat url.txt | waybackurls > wayback\_urls.txt

# # Step 6: Use Katana to find endpoints

cat url.txt | katana -o katana\_urls.txt

# # Step 7: Use gauplus to gather more URLs

cat url.txt | gauplus > gauplus\_urls.txt

# # Step 8: Combine all gathered URLs

cat wayback\_urls.txt katana\_urls.txt gauplus\_urls.txt | sort -u > combined\_urls.txt

# # Step 9: Filter the combined URLs

cat combined\_urls.txt | uro | urless > allurls.txt

# # Step 10:save the js endpoints

cat allurls.txt | grep ‘\.js’ > jsurls.txt

# # Step 11: add someother sensitive endpoints

cat allurls.txt | grep -Eo ‘https?://\[^ \]+\.(env|yaml|yml|json|xml|log|sql|ini|bak|conf|config|db|dbf|tar|gz|backup|swp|old|key|pem|crt|pfx|pdf|xlsx|xls|ppt|pptx)’

# # Step 12: Find jwt tokens and decode in jwt.io for finding token based IDOR

cat allurls.txt | grep ‘eyJ’

# # Step 13:Other Tokens and Sessions

cat allurls.txt | grep ‘code=’ 

cat allurls.txt | grep ‘secret=’ 

cat allurls.txt | grep ‘token=’ 

cat allurls.txt | grep ‘apikey=’ 

cat allurls.txt | grep ‘sessionid=’

# # Step 14:XSS

?month={payload} 

?view={payload} 

?begindate={payload} 

?id={payload} 

?login={payload} 

?name={payload} 

?image={payload} 

?categoryid={payload} 

?terms={payload} 

?list\_type={payload} 

?type={payload} 

?email={payload} 

?keywords={payload} 

?enddate={payload} 

?query={payload} 

?lang={payload} 

?p={payload} 

?search={payload} 

?year={payload} 

?key={payload} 

?q={payload} 

?url={payload} 

?keyword={payload} 

?s={payload} 

?page={payload}

# # Step 15:SSRF ENDPOINTS

?host={target} 

?uri={target} 

?return={target} 

?view={target} 

?validate={target} 

?next={target} 

?port={target} 

?callback={target} 

?page={target} 

?window={target} 

?to={target} 

?dest={target} 

?data={target} 

?feed={target} 

?site={target} 

?path={target} 

?dir={target} 

?html={target} 

?reference={target} 

?continue={target} 

?val={target} 

?redirect={target} 

?url={target} 

?out={target} 

?domain={target}

# STEP 16: Open redirect

?redir={payload} 

?checkout\_url={payload} 

?view={payload} 

/redirect/{payload} 

?target={payload} 

/checkout\_url?{payload} 

?destination={payload} 

?returnTo={payload} 

?url={payload} 

?redirect\_uri={payload} 

?return\_to={payload} 

?return={payload} 

/ out?{payload} 

?redirect={payload} 

?dest={payload} 

?continue={payload} 

?next={payload} 

?go={payload} 

/ login?to={payload} 

?return\_path={payload} 

?image\_url={payload} 

/ cgi-bin/redirect.cgi?{payload} 

?redirect\_url={payload} 

/ out/{payload} 

?rurl={payload}

These all are sometimes manually used but for most part I have written custom automation bash script to get the potential entry points for vulnerabilty in the target and script to confirm XSS or other vulnerabilty in target.

if you want to get more detail on automation so please follow me.
