# HyperScanner [HxScanner] v1.4

- **Source URL:** https://neerajsah.medium.com/hyperscanner-hxscanner-v1-4-a-fast-beautiful-http-cors-scanner-for-modern-hackers-749b36e2d947?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821182527/https://neerajsah.medium.com/hyperscanner-hxscanner-v1-4-a-fast-beautiful-http-cors-scanner-for-modern-hackers-749b36e2d947
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9590 (id 9590)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# HyperScanner \[HxScanner\] v1.4: A Fast, Beautiful HTTP & CORS Scanner for Modern Hackers

# 🔥 HyperScanner v1.4 — A Fast, Beautiful HTTP & CORS Scanner for Modern Hackers

“When tools are built by hackers who live and breathe the terminal — the result isn’t just fast, it’s powerful, clear, and elegant.”


# 👨💻 Why I Built HyperScanner

As a **Good Security Researcher** , I spend countless hours analyzing IPs, scanning URLs, and diving deep into the behavior of HTTP responses across servers. But most tools I came across were either cluttered, slow, or just dumped raw results without clarity.

I didn’t just want speed — I wanted **structure**. I wanted to open a folder and know **exactly which IPs responded with what**, without parsing messy output logs every time.

That’s how **HyperScanner** was born.

# ⚡ What Is HyperScanner?

**HyperScanner v1.4** is a **lightning-fast, beautifully organized HTTP status scanner**. It takes in a list of IPs or URLs, pings them, categorizes their HTTP responses, and saves everything into clean, structured files.

It also **detects CORS headers** (like `Access-Control-Allow-Origin`) to highlight potential security misconfigurations.

With HyperScanner, you don’t just scan — you **visualize and classify** results automatically.

# ✨ Key Features

## 🔍 Scan IPs & URLs

Feed in a list of IPs or URLs, and HyperScanner will quickly fetch HTTP status codes.

## 🗂️ Auto-Categorized Output

Each status code (200, 404, 301, etc.) gets saved into its own `.txt` file, inside folders based on status type (1xx–5xx). Neat and professional.

## 📁 Real File Storage

Saves real results you can open later:

- `2xx/200.txt` → for OK responses
- `4xx/404.txt` → for missing pages
- and so on.

## 🌐 CORS Integration (NEW in v1.4!)

It now detects CORS headers and logs domains where `Access-Control-Allow-Origin` is exposed.

## 🧾 Detailed Logs

You get:

- `ip_exist.txt` — valid & reachable IPs
- `ip_invalid.txt` — invalid or unreachable targets
- `log.txt` — full detailed log
- `cors_detected.txt` — IPs/URLs with CORS headers

## 🎨 Color-coded Terminal Output

CLI is beautiful. Colored status codes make it easier to spot what matters. (Icons & more coming soon!)

## 💻 Cross-Platform

Runs smoothly on:

- 🪟 Windows
- 🐧 Linux
- 🍎 macOS

All you need is Go 1.19+ installed.

# 🛠️ Installation

Install with a single command (if you have Go installed):

`go install github.com/hx-corp/hxscanner@latest`
# ▶️ Usage

Prepare a file (e.g., `ips.txt`) with targets (one per line), like:

```
http://example.com
http://192.168.0.1
https://subdomain.site.com
```
Run the scan:

`hxscanner -i ips.txt`
Want to customize output location?

`hxscanner -i ips.txt -o my_results`
# ⚙️ CLI Options

OptionDescription`-i <file>`Input file (IPs/URLs) — required`-f <file>`Alias for `-i-w <num>`Number of workers (default: CPU cores)`-t <dur>`Timeout per request (default: 5s)`-q`Quiet mode`--cors`Enable CORS check`-h`Show help

# 📁 Output Folder Structure

```
output/
├── 1xx/
│   └── 100.txt
├── 2xx/
│   ├── 200.txt
├── 3xx/
│   └── 301.txt
├── 4xx/
│   └── 404.txt
├── 5xx/
│   └── 500.txt
├── ip_exist.txt
├── ip_invalid.txt
├── log.txt
└── cors_detected.txt
```
Clean. Simple. Hacker-grade.

# 🧪 Real-World Use Cases

- 🛡️ **Bug bounty hunting** — Quickly see which endpoints return 200s, 403s, 401s, etc.
- 📊 **Recon automation** — Pipe HyperScanner into larger scanning pipelines.
- 🌍 **Security audits** — Find accidental CORS leaks.
- 🧑💻 **Dev testing** — Check status and misconfigurations on staging/test servers.

# 💡 Why Go?

I chose Go because it’s blazing fast, easy to parallelize, and portable across OSes.

With native concurrency, HyperScanner can scan **thousands of targets in seconds**.

# 🖼️ GUI Coming Soon

We’re building a **lightweight Wails-based GUI** for those who love visuals.

Same engine, same power — but now with clicks.

# 🧠 Contribute & Support

This is just v1.4 — we’re going bigger!

*👇 Fork, contribute, and grow with us:* 

***GitHub****:* [*https://github.com/nxneeraj/hxscanner*](https://github.com/nxneeraj/hxscanner)

# 💬 Contact

🧠 Built by: Neeraj (Gold Hat Hacker, Systems Architect)

📧 Email: neerajsahnx@gmail.com

👾 Project by: Team HyperGod-X

# 🔮 Roadmap

- CORS support
- Add CLI icons
- GUI release
- Proxy + thread tuning
- More status code intelligence
- Plugin support (custom parsers, webhook integrations)

# 🧨 Final Thoughts

HyperScanner is more than a tool — it’s how hackers **should** interact with their scan data.

Built with 💥 by devs who live on terminals and love elegance.

*🚀 Try HyperScanner today. Build faster. Test smarter. Hack ethically.*


**🔗 GitHub**: [github.com/nxneeraj/hxscanner](https://github.com/nxneeraj/hxscanner)

**📌 Star it if you love it. Fork it if you want to make it better.**

💜 *With passion & precision, — Neeraj Sah (for HyperGod-X & Team)*
