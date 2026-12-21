# Weaponizing Bookmarklets for Passive Recon

- **Source URL:** https://medium.com/@jai.lani9001/weaponizing-bookmarklets-for-passive-recon-wayback-machine-virustotal-alienvault-9f4a736a1c8f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261107020919/https://medium.com/@jai.lani9001/weaponizing-bookmarklets-for-passive-recon-wayback-machine-virustotal-alienvault-9f4a736a1c8f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9905 (id 9905)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Weaponizing Bookmarklets for Passive Recon: Wayback Machine, VirusTotal & AlienVault

Reconnaissance is the foundation of every solid red team engagement, bug bounty hunt, or OSINT investigation.

While tools like *amass*, *subfinder*, and *httpx* dominate the terminal, sometimes the fastest, stealthiest insights come from right inside your browser.

In this article, I’ll show you how to weaponize browser bookmarks — called bookmarklets — to perform passive recon with just one click. No CLI. No setup. Just results.

Inspired by —

@GodfatherOrwa

[New methods of recon with OrwaGodfather](https://www.youtube.com/watch?v=5RyODeBjar4)

@renniepak

[Bug Bounty Reconnaissance Techniques: Discover hidden Endpoints — YesWeHack](https://www.yeswehack.com/learn-bug-bounty/discover-map-hidden-endpoints-parameters)

## What We’ll Do

I’ll show you how to create bookmarklets that extract recon data from:

- Wayback Machine — historical endpoint discovery

- VirusTotal — passive link and DNS intelligence

- AlienVault OTX — threat intel sightings

## What’s a Bookmarklet?

A bookmarklet is a browser bookmark that runs JavaScript when clicked. It executes in the context of the page you’re on — which means you can extract recon data about the current domain instantly.

How to use:

1. Copy the JavaScript code

2. Create a new bookmark in your browser

3. Paste the code into the URL field

4. Click it while browsing any domain

### Wayback Machine — Historical URLs

The Internet Archive’s Wayback Machine stores snapshots of websites over time. This makes it a great source for discovering:

- Deprecated endpoints

- Forgotten admin panels

- Unlinked legacy pages

- Old parameters and file paths

## Get e0x1337’s stories in your inbox

Join Medium for free to get updates from this writer.

Here’s a bookmarklet that fetches archived URLs, removes duplicates, sorts them, and opens the results in a new tab:

``javascript:(function(){const domain=window.location.hostname;const rawUrl=`https://web.archive.org/cdx/search/cdx?url=${domain}/*&fl=original&output=txt`;const proxiedUrl=`https://corsproxy.io/?${encodeURIComponent(rawUrl)}`;const win=window.open('about:blank');if(!win){alert('Please enable popups!');return;}win.document.write(`<p>Loading archived URLs for <b>${domain}</b>...</p>`);fetch(proxiedUrl).then(r=>r.text()).then(text=>{let urls=text.trim().split('\n');urls=Array.from(new Set(urls)).sort();win.document.body.innerHTML=`<h2>${urls.length} unique URLs found</h2><pre>${urls.join('\n')}</pre>`;}).catch(err=>{win.document.body.innerHTML=`<p style="color:red">Error: ${err.message}</p>`;});})();``
### VirusTotal — Passive URL and DNS Intel

VirusTotal’s domain API reveals links to files, DNS records, and suspicious or observed URLs from passive crawling and malware sandboxes.

Here’s a bookmarklet that uses a CORS proxy to fetch and extract all HTTP/HTTPS links from VirusTotal’s domain report:

``javascript:(function(){const domain=window.location.hostname;const apikey='xxxxxxxxxx';const url=`https://corsproxy.io/?https://www.virustotal.com/vtapi/v2/domain/report?apikey=${apikey}&domain=${domain}`;const win=window.open('about:blank');if(!win){alert("Popup blocked! Please allow popups for this site.");return;}win.document.write(`<p>Fetching VirusTotal report for <b>${domain}</b>...</p>`);fetch(url).then(r=>r.text()).then(text=>{const matches=text.match(/https?:\/\/[^\s"')]+/g)||[];win.document.body.innerHTML=`<pre>${matches.join('\n')}</pre>`;}).catch(err=>{win.document.body.innerHTML=`<p>Error fetching data:<br>${err.message}</p>`;});})();``
Replace ‘YOUR\_API\_KEY\_HERE’ with your actual VirusTotal API key.

### AlienVault OTX — Threat Intel Lookups

AlienVault’s Open Threat Exchange (OTX) exposes public intelligence related to domains and IPs, including associated malicious URLs and campaigns.

Here’s a bookmarklet that fetches the first 500 URLs reported for the current domain:

``javascript:(function(){let domain=window.location.hostname;let newWin=window.open('','_blank');if(!newWin){alert('Enable popups!');return;}newWin.document.write(`<p>Loading URLs from AlienVault for <b>${domain}</b>...</p>`);fetch(`https://otx.alienvault.com/api/v1/indicators/hostname/${domain}/url_list?limit=500`).then(res=>res.json()).then(data=>{if(data.url_list&&data.url_list.length>0){let urls=data.url_list.map(item=>item.url).join('\n');newWin.document.body.innerHTML=`<pre>${urls}</pre>`;}else{newWin.document.body.innerHTML='<p>No URLs found for this domain.</p>';}}).catch(err=>newWin.document.body.innerHTML='<p>Error fetching data: '+err+'</p>');})();``
## Compile it all — say no more :)

Meet Waymore on Steroids — one click and this bad boy rips through Wayback, VirusTotal, and AlienVault like it’s doing recon with a caffeine addiction.

So instead of digging through scattered intel, you’re handed a clean, de-duped, ordered list of all historical and malicious URLs tied to a domain — all in one click, in one tab. Fast, tidy, and lethal for recon.

``javascript:(function(){  const domain = window.location.hostname;  const vtKey = 'xxxxx';  const win = window.open('about:blank');  if (!win) { alert("Popup blocked – allow popups for this site."); return; }  win.document.write(`<p style="font-family:monospace;">Recon started for <b>${domain}</b>...<br>Fetching URLs from Wayback, VirusTotal, and AlienVault.</p>`);  const urls = new Set();  const fetchWayback = () =>    fetch(`https://corsproxy.io/?${encodeURIComponent(`https://web.archive.org/cdx/search/cdx?url=${domain}/*&fl=original&output=txt`)}`)      .then(r => r.text())      .then(t => t.split(%27\n%27).forEach(u => u && urls.add(u.trim())))      .catch(() => {});  const fetchVirusTotal = () =>    fetch(`https://corsproxy.io/?https://www.virustotal.com/vtapi/v2/domain/report?apikey=${vtKey}&domain=${domain}`)      .then(r => r.text())      .then(t => {        const matches = t.match(/https?:\/\/[^\s"%27<>\\)]+/g);        if (matches) matches.forEach(u => urls.add(u.trim()));      })      .catch(() => {});  const fetchAlienVault = () =>    fetch(`https://otx.alienvault.com/api/v1/indicators/hostname/${domain}/url_list?limit=500`)      .then(r => r.json())      .then(j => {        if (j.url_list) j.url_list.forEach(entry => urls.add(entry.url.trim()));      })      .catch(() => {});  Promise.all([fetchWayback(), fetchVirusTotal(), fetchAlienVault()]).then(() => {    const all = Array.from(urls).filter(Boolean).sort();    const escaped = all.map(u => u.replace(/</g, "<").replace(/>/g, ">")).join(%27\n%27);    win.document.body.innerHTML = `<h2 style="font-family:sans-serif;">${all.length} unique URLs found</h2><pre style="white-space:pre-wrap; font-family:monospace;">${escaped}</pre>`;  });})();``
Happy recon. Reach me at [e0X1337](https://github.com/e0X1337)
