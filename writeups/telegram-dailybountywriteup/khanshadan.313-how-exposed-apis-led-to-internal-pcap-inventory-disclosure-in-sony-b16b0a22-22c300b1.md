# How Exposed APIs Led to Internal PCAP Inventory Disclosure in sony.

- **Source URL:** https://medium.com/@khanshadan.313/how-exposed-apis-led-to-internal-pcap-inventory-disclosure-in-sony-b16b0a228f04?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126161914/https://medium.com/@khanshadan.313/how-exposed-apis-led-to-internal-pcap-inventory-disclosure-in-sony-b16b0a228f04
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11676 (id 11676)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How Exposed APIs Led to Internal PCAP Inventory Disclosure in sony.

## **Introduction**

**Alhamdulillah**

Hii I am shadan khan, As part of my continuous research into large media-streaming infrastructures, I discovered an **unauthenticated information disclosure vulnerability** affecting a Sony-owned streaming management system.

The issue exposed **internal PCAP file inventory, stream metadata, multicast addresses, and DRM identifiers — all without requiring authentication**.

I responsibly reported the issue through the company’s bug bounty program, and the report was later **validated, triaged, rewarded, and fully resolved**.

This article summarizes the vulnerability, my methodology, and the lessons learned.

## 🕵️ 1. Recon — Finding an Interesting Domain

While performing routine recon, I discovered a domain:

\<redacted>.me.sony.com

It looked like a streaming management system.

So I opened it in the browser.

## 🔐 2. Initial Observation — Only a Login Page, Nothing Else

The domain displayed **only a login panel**.

No dashboard, no exposed routes.

I tested:

- Default credentials
- Common weak passwords
- Admin/admin
- Guest logins

But as expected, **none of these worked**.

## 🧪 3. Attempting Login Bypass (Safe Testing Only)

I lightly tested:

- Basic SQL injection
- Authentication bypass patterns
- Broken redirect attempts
- Admin panels like `/admin`, `/dashboard`, `/config`

But **everything correctly returned the login page**.

So I knew the frontend was locked — meaning the real vulnerabilities would likely exist behind the scenes.

## 📚 4. Wayback Machine — No Archived URLs

I checked historical URLs:

echo \<redacted>.me.sony.com | waybackurls

But surprisingly:

✔ No historical endpoints

✔ No exposed older directories

✔ No snapshots

This meant the attack surface looked very small.

## 🗡 5. Using Katana — The Game Changer

As always, I used **Katana** to crawl for hidden assets:

echo \<redacted>.me.sony.com | katana

Katana revealed a very important asset:

/static/js/main.87f4fa85.chunk.js

This was the **main frontend JavaScript bundle** — and these files often contain internal config, API endpoints, and more.

This was the entry point to the real bug.

## **🧩 6. Analyzing the JS File — Internal API Endpoints Exposed**

Inside this file, I found:

- Internal API base domain
- AWS Cognito configuration
- Endpoints used by operators
- API routes for stream monitoring and PCAP management

This confirmed that the real backend lived at:

[https://rplumber.redactedapi.com](https://rplumber.streammanagerapi.com)

## 🚨 7. Discovering the Vulnerable Endpoint

One API endpoint immediately caught my attention:

/get\_streamManager\_pcapTable

I tested it **without authentication**:

`curl -X GET https://rplumber.streammanagerapi.com/get_streamManager_pcapTable`
To my surprise…

✔ No token

✔ No session

✔ No authentication

Yet…

❗ **It returned full internal streaming metadata!**

The JSON response included:

- PCAP filenames
- File sizes
- Stream metadata
- Service name & virtual channels
- Internal multicast IP:Port
- Codecs, bitrate, TSI values
- DRM Key Identifiers
- Device status

This was **significant exposure of internal infrastructure**.

## 📅 Report Submission — 7 October

## 🔎 Triaged — Same Day

## 🛠 Fixed & Resolved + Swag— 15 October

## 🏁 Conclusion

This vulnerability demonstrated how a minor misconfiguration in access control can lead to significant internal information exposure — especially in media-streaming ecosystems where internal topologies and capture files are sensitive.

I appreciate Sony’s prompt response, validation, and reward.

Responsible disclosure protects users, companies, and the community — and I’m proud to have contributed to securing this system.
