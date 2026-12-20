# The tool that gave me the first bounty

- **Source URL:** https://medium.com/@mohaned0101/the-tool-that-gave-me-the-first-bounty-9303cac972a3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821233112/https://medium.com/@mohaned0101/the-tool-that-gave-me-the-first-bounty-9303cac972a3
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10322 (id 10322)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The tool that gave me the first bounty

Hello everyone, today I will share my private tool that I talked about [here](/@mohaned0101/here-is-how-i-got-my-first-bounty-78c18da7feeb)

This write-up is about how you can use [VulnSweep](https://github.com/mohaned2210/VulnSweep), including the documentation and tips for automating the tool

# about the VulnSweep:

This tool is designed to automate the scanning of large numbers of URLs with parameters, By scanning URL parameters in chunks to optimize memory usage, this tool delivers faster and more accurate results than many alternatives, at no cost.

# How to use the tool?

First, you need to collect URLs about the target you want to scan. You can use [waymore](https://github.com/xnl-h4ck3r/waymore) or any other tools

to scan for XSS with default payloads

`VulnSweep -u path/to/url_to_scan.txt --xss-simple`
\`-u\` stands for URLs; you need to put the file containing the URL you want to scan

If you want custom payloads


VulnSweep -u path/to/url_to_scan.txt --xss-simple path/to/custom/payloads.txt
To scan for SQL Injection with default payloads

`VulnSweep -u path/to/url_to_scan.txt --sql`
and if you want a custom payload, you need to put the path to the custom payload after \` — sql\`. Note that the payload should be time-based SQL injection and should cause a delay of 17 seconds

To scan for LFI-SSRF with default payloads

`VulnSweep -u path/to/url_to_scan.txt --lfi-ssrf`
# multi scan

You can scan for all attacks or two attacks at once. The tool, when it finishes the first attack, starts the second attack


VulnSweep -u path/to/url_to_scan.txt --xss-simple --sql
# quite mode

You want to only show vulnerable URLs without notice, use quiet mode

`VulnSweep -u path/to/url_to_scan.txt --xss-simple -q`
\`-q\` stands for quiet mode

# Customize the scan

Here option you can use before starting to scan URLs

\`-t\` stands for threads → number of threads you want, the more threads, the faster the scan will be. The default is 50 threads

`VulnSweep -u path/to/url_to_scan.txt --xss-simple -q -t 25`
\`-o\` stands for output → the output file you want to save the result of the scan to, or you can use [anew](https://github.com/tomnomnom/anew)

```
VulnSweep -u path/to/url_to_scan.txt --xss-simple -o results.txt
VulnSweep -u path/to/url_to_scan.txt --xss-simple | anew results.txt
```
\`-H\` stands for header → if you want to add a custom header, it can be used multiple times

`VulnSweep -u path/to/url_to_scan.txt --xss-simple -H "X-BUG-BOUNTY: username"`
\`— timeout\` the timeout set for each URL, default=31 is recommended to keep it as it is

\` — attack-timeout\` Maximum time (in hours) to spend on each attack type, default=3

`VulnSweep -u path/to/url_to_scan.txt --xss-simple --attack-timeout 1`
\`— debug\` shows debug info of the request made

`VulnSweep -u path/to/url_to_scan.txt --xss-simple --debug`
\`-p\` stands for proxy Proxy to use (change your IP on every request)(e.g., [http://127.0.0.1:7080](http://127.0.0.1:7080), socks4://127.0.0.1:1080, socks5://127.0.0.1:1080, or socks5h://127.0.0.1:1080)

`VulnSweep -u path/to/url_to_scan.txt --xss-simple -p socks5h://127.0.0.1:1080`
\`-d\` stands for delay, delay between requests in milliseconds, default=50

`VulnSweep -u path/to/url_to_scan.txt --xss-simple -d 250`
\`— random-agent\` random user agent on every request

`VulnSweep -u path/to/url_to_scan.txt --xss-simple --random-agent`
Or you can custom user agent

`VulnSweep -u path/to/url_to_scan.txt --xss-simple --user-agent "Mozilla/5.0 (h1)"`
slack-token and slack-channel to send a notification when the scan finishes, using [Slack](https://slack.com/)

`VulnSweep -u path/to/url_to_scan.txt --xss-simple --slack-token "xoxb-77..." --slack-channel "#project"`
# automate the scan

nano subdomains.sh

```
#!/bin/bash
# Ensure required tools are installed: subfinder, httpx, anew, notify
while true; do
  subfinder -up; httpx -up; subfinder -silent -dL domain.txt -all | anew subdomains_res.txt | notify -bulk -id subdomain
  cat subdomains_res.txt | httpx -sc -title -cl -wc -nc -threads 15 -rl 80 -fc 400 -fs '301 Moved Permanently' -fs 'Could not load page' -fs 'Error' | anew subdomains_httpx_live.txt
  awk -F"[" '!seen[$2, $3, $4, $5]++ {print $1}' subdomains_httpx_live.txt | anew live_subdomains.txt
  
  sleep 960
  cat live_subdomains.txt | httpx -nc -sc -fhr -threads 15 -rl 80 -mc 200 -title -fs 'Error' | anew live_sub_toDisconrd.txt | notify -bulk -id live_subdomain -delay 2 && echo "httpx done, line numbers subtoDisc: $(wc -l < live_sub_toDisconrd.txt) , liveSub: $(wc -l < live_subdomains.txt) ,and all_sub: $(wc -l < subdomains_res.txt) " | notify -id general
  sleep 21600
done
```
```
chmod +x subdomains.sh
nohup setsid bash -c './subdomains.sh' > /dev/null 2>&1 &
```
nano vulnsweep.sh

```
#!/bin/bash
while true; do
  pip install --upgrade waymore
  
  waymore -i /home/op/track_domains/domain.txt -mode U -fc 503,501,504,400 -r 2 -lr 1450 -ko "=" -oU waymore.txt < /dev/null
  
  strings waymore.txt | urldedupe | urldedupe -s | anew allParameter.txt > forParamInjection.txt  && echo "waymore done, line numbers waymore.txt:$(wc -l < waymore.txt) and forParamInj:$(wc -l < forParamInjection.txt)" | notify -bulk -id general
  cat /home/op/track_domains/domain.txt | gau --subs | grep "=" | urldedupe | urldedupe -s | anew allParameter.txt >> forParamInjection.txt && echo "gau done, line numbers forParamInj:$(wc -l < forParamInjection.txt)" | notify -bulk -id general
  
  awk '{print $1}' ~/track_domains/live_subdomains.txt | sort -u | katana -c 50 -p 50 -d 4 -silent -nc -f qurl -kf all -jc -ef woff,css,svg,woff2,gif,svg,png,jpg,jpeg | urldedupe | urldedupe -s | anew allParameter.txt >> forParamInjection.txt && echo "katana done, anew to forParamInj done, line numbers:$(wc -l < forParamInjection.txt)" | notify -bulk -id general
  
  sed -i '/\.js\($\|?\)/d' forParamInjection.txt && sed -i '/\.css\|\.woff\|\.svg\|\.woff2\|\.woff3\|\.eot\|\.gif\|\.png\|\.jpg\|\.mp3\|\.mp4\|\.jpeg\|\.tiff\|\.ttf/d' forParamInjection.txt
  
  sort -u forParamInjection.txt > tmp.txt && mv tmp.txt forParamInjection.txt
  cat forParamInjection.txt | urldedupe | urldedupe -s | anew tmp.txt && mv tmp.txt forParamInjection.txt
  # VulnSweep
  VulnSweep -u /home/op/vulnSweep/forParamInjection.txt --xss-simple -t 30 --random-agent | anew scanner_result_Full.txt | notify -id automation -delay 2 -bulk && echo "vulnSweep done, line numbers:$(wc -l < scanner_result_Full.txt)" | notify -bulk -id general
  # sleep for 72h
  sleep 259200
done
```
```
chmod +x vulnsweep.sh
nohup setsid bash -c './vulnsweep.sh' > /dev/null 2>&1 &
```
To automate this, you can use DigitalOcean via this link [https://m.do.co/c/5c01cc2eeb9b](https://m.do.co/c/5c01cc2eeb9b), and you will get a free $200

And here all done, thank you for reading.
