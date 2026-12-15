# “Analyzing Browser Artifacts During an Incident”

- **Source URL:** https://medium.com/@paritoshblogs/analyzing-browser-artifacts-during-an-incident-cache-history-and-login-data-in-chrome-edge-47ee1a7ce2a3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502132536/https://medium.com/@paritoshblogs/analyzing-browser-artifacts-during-an-incident-cache-history-and-login-data-in-chrome-edge-47ee1a7ce2a3?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9375 (id 9375)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# “Analyzing Browser Artifacts During an Incident” : Cache, history, and login data in Chrome, Edge, Firefox

3 min readApr 16, 2025

# 🔍 Scenario

An employee is suspected of accessing a phishing site and possibly entering their login credentials. As an incident responder, your goal is to:

1. **Identify the websites visited**.
2. **Check if any credentials were saved**.
3. **Check cache data** to understand what was loaded (possibly to identify the phishing site or download).

# 🧰 Tools You’ll Need

- **SQLite browser** (like DB Browser for SQLite)
- **Nirsoft utilities**:
- ChromeHistoryView, ChromeCacheView, WebBrowserPassView
- **Python** (optional, for custom parsing)
- Access to browser profile folders (from disk image or local machine)

# 🔎 Step-by-Step: Chrome Example

# 📂 Step 1: Locate Chrome Artifacts

**Path on Windows**:

`C:\Users\<username>\AppData\Local\Google\Chrome\User Data\Default\`
Key files:

- `History` → browsing history (SQLite DB)
- `Login Data` → saved credentials…
