# How I do Recon on my target.com which gave me walkthrough to the bugbounty

- **Source URL:** https://medium.com/@shakthisv90/how-i-do-recon-on-my-target-com-which-gave-me-walkthrough-to-the-bugbounty-880c07c3f07d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251223195421/https://medium.com/@shakthisv90/how-i-do-recon-on-my-target-com-which-gave-me-walkthrough-to-the-bugbounty-880c07c3f07d
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11865 (id 11865)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I do Recon on my target.com which gave me walkthrough to the bugbounty

Hello Hackers!

I start wide, filter fast, collect juicy endpoints, then dig where it actually matters. This is the command-by-command pipeline I use — readable, repeatable, and honest. Use only on targets you’re authorized to test.

Subfinder → httpx → gau → ffuf → nuclei → nmap → scrape params & JS → analyze big outputs (gemini or similar). Commands below.

#Why this order

Find everything first, prune what’s alive, gather old/hidden URLs, fuzz what looks interesting, run lightweight checks, then dig into params and JS where the good stuff usually hides.

1\) Find subdomains — subfinder

Run this first to build the universe of things you might test:

\`\`\`

`subfinder -d target.com -all -silent -o subdomains.txt`
\`\`\`

Yes, it returns noise. That’s okay — we’ll filter.

---

2\) See what’s actually serving — httpx

Drop those subdomains into httpx to see which ones are worth your time:

\`\`\`

`httpx -l subdomains.txt -silent -threads 100 -status-code -title -tech-detect -o live.txt`
\`\`\`

live.txt becomes the short list.

---

3\) Pull historical & crawler URLs — gau

Old endpoints are gold — forgotten admin panels, old APIs, leftover params.

\`\`\`

`cat live.txt | gau --blacklist png,jpg,gif,svg,woff,css,ico --o gau_urls.txt`
\`\`\`

Skip the images and fonts — we want actionable URLs.

---

4\) Fuzz directories/files — ffuf

Target the interesting hosts (don’t blast everything). Fast and customizable.

\`\`\`

`ffuf -u https://FUZZ.target.com/ -w /usr/share/wordlists/dirb/common.txt -mc 200,204,301,302,307,403 -o ffuf_results.json`
\`\`\`

Tune wordlists and status codes for different targets.

---

5\) Run template checks — nuclei

Quick wins and noise reduction. Prefer safe templates unless scope says otherwise.

`nuclei -l live.txt -t ~/nuclei-templates/ -severity low,medium,high -o nuclei_results.txt`
Sort results by severity and prioritize manually.

---

6\) Port/service scan — nmap

Don’t forget non-web services — they sometimes hide juicy admin tools.

\`\`\`

`nmap -iL live.txt -T4 -Pn -sV -oN nmap_scan.txt`
\`\`\`

Use -Pn for targets that block pings.

---

7\) Grab params & JavaScript

Params and JS are where logic and APIs show up.

\`\`\`

```
grep "=" gau_urls.txt | tee params.txt
grep -E "\.js$" gau_urls.txt | uniq | tee js_files.txt
```
Now you have lists you can fuzz, analyze, or open in an editor.

\`\`\`

---

8\) Analyze big outputs — gemini (or another CLI/LLM helper)

When lists get huge, use tooling to highlight interesting items.

gemini analyze params.txt --summarize "Find interesting parameters or hidden endpoints"

gemini analyze js\_files.txt --task "Identify API endpoints, secrets or sensitive data"

Think of this as triage — it points you where to do manual testing.

---

9\) My simple folder layout

I keep raw outputs separate so I don’t lose context.

```
recon/
├── subdomains.txt
├── live.txt
├── gau_urls.txt
├── ffuf_results.json
├── nuclei_results.txt
├── nmap_scan.txt
├── params.txt
└── js_files.txt
```
Timestamp names if you run this often.

---

10\) Quick automation script

A tiny wrapper to run the pipeline and save results:

\`\`\`

```
#!/bin/bash
domain=$1
outdir="recon_${domain}_$(date +%F_%H%M%S)"
mkdir -p "$outdir"
subfinder -d "$domain" -silent -o "$outdir/subdomains.txt"
httpx -l "$outdir/subdomains.txt" -silent -o "$outdir/live.txt"
cat "$outdir/live.txt" | gau --blacklist png,jpg,gif,svg,woff,css,ico --o "$outdir/gau_urls.txt"
grep "=" "$outdir/gau_urls.txt" > "$outdir/params.txt" || true
grep -E "\.js$" "$outdir/gau_urls.txt" | uniq > "$outdir/js_files.txt" || true
nuclei -l "$outdir/live.txt" -t ~/nuclei-templates/ -o "$outdir/nuclei_results.txt" || true
nmap -iL "$outdir/live.txt" -T4 -Pn -sV -oN "$outdir/nmap_scan.txt" || true
echo "Done — outputs in $outdir"
```
Run it like:

`bash recon.sh target.com`
\`\`\`

---

Real-world tips I actually use

Check scope. Twice. Then check it again.

Don’t be noisy by default — rate-limit and respect the target.

Filter aggressively: remove known CDNs, trackers, and static blobs.

Prioritize dynamic endpoints, APIs, and JS-discovered routes — they yield higher-value bugs.

Keep raw outputs — they help when you write the report or need to reproduce something.

When in doubt, manual eyeballing of a handful of endpoints beats running another noisy tool.

---

Tiny example (anonymized)

gau shows /old-admin/login.php?user=admin

params.txt contains ?id=123&debug=true → candidate for logic abuse

js\_files.txt reveals api/v1/search → probe it; sometimes these return internal IDs or verbose errors

That chain is what I put in a report — not just the finding, but how I found it.
